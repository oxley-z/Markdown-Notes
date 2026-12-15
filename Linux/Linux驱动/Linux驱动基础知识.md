# 内核态C语言与底层编程铁律

内核态没有C库支持、没有内存保护（触发空指针会直接导致内核崩溃）、内核栈空间极小（通常只有8KB~16KB，可以在编译内核时指定`THREAD_SIZE_ORDER`）
## 严格的数据宽度、符号与字节序控制
### 禁用模糊的基础类型（int、long）定义硬件结构
- `long` 在 32 位系统上占 4 字节，在 64 位 Linux（LP64 模型）上占 8 字节。直接用 `unsigned long` 映射硬件寄存器或 DMA 描述符，跨平台编译会直接导致结构体偏移错乱；
  
- **铁律**：一律使用内核显式宽度类型（`u8`、`u16`、`u32`、`u64` 及对应的有符号类型 `s8`~`s64`）；涉及地址总线宽度时使用 `phys_addr_t` 和 `dma_addr_t`；涉及内存大小与偏移时使用 `size_t` 和 `loff_t`。
### 明确符号性防止移位未定义行为
- 对有符号整型执行右移（`>>`）在 C 标准中是**实现定义行为**（算术右移会补符号位 1），左移溢出则属于未定义行为。
  
- **铁律**：所有用于位掩码、寄存器解析和协议拆包的变量，**必须声明为无符号类型（`u32` / `u64`）**。
### 显示处理大小端
- CPU 可能是小端（x86、常规 ARM64）或大端（部分网络处理器），而外设寄存器与总线协议通常固定为小端（如 PCIe 配置空间/BAR）或大端（网络字节序）。
  
- **铁律**：绝不直接跨字节序强转读取，必须使用内核转换宏（自带稀疏静态检查属性 `__le32` / `__be32`）：
	
```c
u32 val = le32_to_cpu(desc->status);   // 从小端硬件描述符读取到 CPU
desc->cmd = cpu_to_le32(CTRL_START);   // 从 CPU 写入小端硬件描述符
```

![](image/Pasted%20image%2020261202103002.png)

## 精确的位操作与硬件修改铁律

硬件寄存器往往将多个控制位、状态位打包在同一个 32 位字中，且不同位域拥有截然不同的硬件读写属性（RW、RO、W1C、RC）：
### 使用内核标准位域宏替代手写魔数
- 手写 `(1 << 31)` 在 32 位有符号常量上会触发符号位溢出警告；手写 `0x000FF000` 极易数错位数。
	
- **铁律**：优先使用 `<linux/bits.h>` 和 `<linux/bitfield.h>` 中的标准宏：
```c
#define DMA_CTRL_EN         BIT(0)             // 生成 1UL << 0
#define DMA_BURST_MASK      GENMASK(7, 4)      // 生成 bit[7:4] 掩码 0xF0

u32 reg = ioread32(base + CTRL_OFFSET);
u32 burst = FIELD_GET(DMA_BURST_MASK, reg); // 提取 bit[7:4] 并自动右移对齐
reg &= ~DMA_BURST_MASK;
reg |= FIELD_PREP(DMA_BURST_MASK, 8);       // 将 8 左移对齐并按掩码截断
```
### 警惕“读-改-写（RMW）”误清 W1C 状态位
- 许多中断状态寄存器采用 **W1C（Write-1-to-Clear，写 1 清零）** 设计。如果中断状态位和控制使能位混在同一个寄存器中，执行 `reg = readl(); reg |= EN; writel(reg);` 会把读出来的 `1` 原封不动写回去，**顺手把其他正在 pending 的中断标志位误清掉**！
  
- **铁律**：清中断时只向目标位写 `1`（如 `writel(IRQ_DONE_BIT, status_reg)`），绝不做“读-改-写”；硬件设计评审（Register Spec Review）时也应推动将控制位与 W1C 状态位拆分到独立寄存器。
## 编译器优化抑制：`volatile` 与 `READ_ONCE` / `WRITE_ONCE`

编译器为了提升性能，常会把“看似冗余的内存读写”合并、消除或缓存到 CPU 通用寄存器中，这在硬件交互和多核并发中是致命的
### 禁止直接解引用 MMIO 指针，必须走标准 I/O 访问函数
- 对外设寄存器映射地址直接写 `*reg = 1; while (*reg == 0);`，编译器在 `-O2` 优化下可能只读一次 `*reg` 放进寄存器里，导致死循环。
  
- **铁律**：MMIO 必须使用 `ioread32()` / `iowrite32()` 或 `readl()` / `writel()`（内部封装了 `volatile` 指针强转、内联汇编及架构级内存屏障）。
### 共享内存变量的防优化原语
- 对于在**中断 ISR 与进程线程之间**、或 **CPU 与 DMA 之间**共享的普通内存状态标志（如描述符的 `owner` 位），不能裸读写。
    > **什么是“共享的普通内存状态标志”？**
		它不是外设里的硬件寄存器（那是 MMIO，用 `readl`/`writel`），而是分配在 **主存（DDR）** 里的普通结构体或变量。典型场景有两种：
		1. **CPU 进程线程 ↔ 中断 ISR 之间**：比如驱动里定义了一个全局或结构体变量 `int irq_done = 0;`。线程在 `while (!irq_done);` 等它变 1，而中断处理函数（ISR）里写 `irq_done = 1;`。
		2. **CPU ↔ DMA 硬件之间**：比如网卡/PCIe 驱动里的 DMA 描述符（Descriptor）中有一个 `owner` 位（`0` 代表归 CPU 填数据，`1` 代表交给了 DMA 硬件去搬运，搬完后硬件再把它改回 `0`）。CPU 轮询这个 `owner` 位来判断硬件是不是干完活了。	

	> **为什么不能裸读写？**
		GCC 编译器在编译 C 代码时，**默认假设当前只有这一条控制流在读写这块内存**（它不知道半路会杀出个中断，也不知道外设 DMA 会偷偷改内存）。为了追求极致速度，编译器在 `-O2` 优化下会做出三种致命操作：
		1. 变量缓存到寄存器（死循环元凶）
			```c
			while (desc->owner == 1) 
			{ // 等待 DMA 硬件把 owner 改成 0 }
			```
			编译器一看：“循环体里根本没改 `desc->owner`，每次循环都去内存读太慢了！”于是它只从内存读一次 `desc->owner` 放进 CPU 通用寄存器 `x0` 里，之后每次循环都只判断 `x0 == 1`。**即使 DMA 硬件早就把内存里的 `owner` 改成了 0，CPU 根本不去内存看，直接卡死成永久死循环。**
		2. 冗余写入合并（Store Merging）
			```c
			dev->state = STATE_PREPARING;
			// ... 中间没有其他读写 dev->state 的代码
			dev->state = STATE_READY;
			```
			编译器认为第一次赋值是多余的，直接把 `STATE_PREPARING` 删掉。但如果中间恰好触发了中断，ISR 就会看到不一致的状态。
		3. 读写撕裂（Load/Store Tearing）
			某些架构或复杂表达式下，编译器可能把一次 32 位或 64 位的变量读写，拆分成多次更小位宽的指令（比如分两次写高 16 位和低 16 位）。如果另一端（如 DMA 或另一个 CPU 核）恰好在两次写入的缝隙读走了这个变量，就会读到一个“一半新、一半旧”的撕裂脏数据。
	
	> **正确的做法是什么？**
		为了既管住编译器的手脚，又不牺牲整段代码的优化性能，Linux 内核提供了 `READ_ONCE()` 和 `WRITE_ONCE()`：
		```c
			// 1. 轮询等待硬件或中断修改状态（防优化成死循环、防读取撕裂）
			while (READ_ONCE(desc->owner) == 1) {
			    cpu_relax();
			}
			// 2. 修改状态交给硬件或另一线程（防合并、防写入撕裂）
			WRITE_ONCE(desc->owner, 1);
		```
		- **它们的本质**：底层通过 `volatile` 指针强转，向编译器下死命令——**“这一行代码，必须老老实实生成一条完整的内存读/写指令，不许缓存到寄存器，不许合并，也不许拆开！”**
		- **为什么不直接在定义变量时加 `volatile`？** 因为给变量本身加 `volatile` 会导致**所有**访问它的地方（哪怕是已经加了锁的普通逻辑）都丧失编译器优化；而 `READ_ONCE` / `WRITE_ONCE` 则是“按需精准打击”，只在真正发生跨上下文/跨硬件并发的那一行强制访存。
- **铁律**：使用 `READ_ONCE(var)` 和 `WRITE_ONCE(var)` 强制编译器生成单次、不可拆分、不可合并的内存访存指令，且避免滥用破坏优化的全局 `volatile` 变量。

## 内存屏障（Memory Barriers）与执行序控制

### 编译屏障 vs CPU 内存屏障 vs DMA 屏障
- `barrier()`：**仅阻止编译器**重排指令，不生成硬件屏障指令（单核防中断重入时常用）。
  
- `mb()` / `rmb()` / `wmb()`：强制约束 CPU 对**普通内存与 MMIO 之间**的全局读写顺序，开销较大。
  
- `dma_rmb()` / `dma_wmb()`：**驱动热路径首选**。轻量级屏障，专门用于保证“CPU 写内存描述符”与“写 MMIO Doorbell 启动 DMA”之间的可见性顺序（在 x86 上几乎零开销，在 ARM64 上生成精准的 `dmb oshst` / `dmb oshld` 指令）。

### 典型“填描述符 → 敲门铃”黄金范式

```c
desc->addr = cpu_to_le64(dma_addr);
desc->len  = cpu_to_le32(len);
dma_wmb();                              // 1. 确保描述符内容已落入内存且对设备可见
desc->flag = cpu_to_le32(DESC_VALID);   // 2. 最后置位有效标志（若硬件轮询该位）
writel(tail_idx, dev->doorbell_reg);    // 3. writel 自带 wmb()，确保描述符完全就绪后才敲门铃
```

### 总线回读刷新（Read-back Flush）
在 PCIe 等支持 Posted Write 的总线上，执行完 `writel()` 清中断或关设备后，紧跟一次同一设备的 `readl()`，利用“Non-Posted 读不能超越前面 Posted 写”的总线保序铁律，强制将滞留在桥缓冲里的写事务刷入硬件，防止退出 ISR 后触发虚假重入中断。
>  1. **遇到了什么麻烦？（“发完即走”的 Posted Write）**
> 		在 PCIe 总线上，CPU 通过 `writel()` 往外设寄存器写数据时，走的是 **Memory Write（MWr）** 事务。PCIe 规范把 MWr 设计成了 **Posted（投递即走，不需要对端回确认包）** 机制来追求极致吞吐：
> 		- 只要 CPU 把写数据包交给主机桥（Root Complex），`writel()` 函数就立刻返回了。
> 		- 此时，这个写请求可能还堵在 **CPU 写缓冲、Root Complex 队列或 PCIe Switch 的内部 FIFO 里**，根本还没抵达远端的设备芯片。
> 	 
> 	**如果不处理会出什么致命 Bug？（虚假重入中断）**
> 	假设外设产生了一个中断，CPU 进入中断服务函数（ISR）：
> 		1. CPU 调用 `writel(1, irq_clear_reg)` 试图清除硬件的中断标志位。
> 		2. 因为写操作是 Posted 的，清中断的指令还在总线桥的缓冲区里“堵车”，**设备芯片上的中断引脚其实还拉高着！**
> 		3. CPU 以为清完了，直接退出 ISR 并重新打开 CPU 中断响应。
> 		4. 结果 CPU 瞬间又被同一个未清除的旧中断拉进 ISR——**轻则白跑一次空中断（虚假重入中断），重则电平触发中断下直接把系统卡死成无限中断风暴！**

> 2. **硬件有什么铁律？（“读不能插队到写前面”）**
> 	PCIe 规范为了保证数据一致性，在同一个传输通道（Traffic Class）内制定了一条死规矩（生产者-消费者保序模型）：
> 	- **Memory Read（MRd，内存读）属于 Non-Posted 事务**：CPU 发起 `readl()` 后，必须死等数据包穿过整条总线到达设备、设备把寄存器值塞进 Completion（CplD）包原路发回来，`readl()` 函数才会返回。 
> 	- **保序铁律：后发出的 Non-Posted 读，绝对不允许超越（插队）前面已经发出的 Posted 写！**
> 		就像单行道上，前面有一辆慢吞吞的货车（Posted 写），后面来了一辆必须拿到回执才能走的快递车（Non-Posted 读）。交规规定快递车**不准超车**，它只能顶着前面的货车一路往前推，直到把货车推进目的地大门，快递车才能拿到回执掉头回来。
	
> 3. **驱动怎么巧用它？（Read-back Flush 回读刷新）**
> 		既然“读”不能超越前面的“写”，而且“读”又必须等硬件回传结果才会返回，驱动工程师就想出了一个极其聪明的办法：
> 		```c
> 		// 1. 写入寄存器清除设备中断标志（Posted Write，可能堵在半路上）
> 		writel(IRQ_DONE_BIT, dev->base + IRQ_STATUS_REG);
> 		
> 		// 2. 紧接着回读一次该设备的任意安全寄存器（Non-Posted Read）
> 		//    这句 readl() 会像推土机一样，把上面那句 writel() 死死推进硬件寄存器里，
> 		//    直到硬件真正收到写操作、并把读结果传回 CPU，这行代码才会执行完毕！
> 		(void)readl(dev->base + IRQ_STATUS_REG);
> 		```
## 内存对齐、结构体填充与容器逆向指针

### 消除结构体隐式对齐空洞（Padding）

编译器会按目标 ABI 对结构体成员进行自然对齐，并可能插入成员间或尾部填充。对于映射硬件协议、WQE （rdma的工作请求）或 DMA 布局的结构体，必须确保 C 结构的字段偏移和总大小与协议规定完全一致；不要为优化内存占用而擅自重排协议字段。可在协议允许的范围内安排字段，并用显式保留字段和编译期尺寸/偏移断言验证布局。仅在协议要求紧凑或非自然对齐布局时使用 `__packed`，同时注意它可能引入非对齐访问。

### Cache Line 对齐防伪共享（False Sharing）

对经过性能分析确认存在 false sharing 的热路径数据，若不同 CPU 会频繁写入彼此独立的数据，可考虑用 `____cacheline_aligned_in_smp` 等内核设施隔离相关字段或子结构。不要仅因字段属于不同队列就机械添加对齐；对齐会增加内存占用和缓存压力，且应以目标平台和测量结果为依据。

### 内核面向对象的核心：`container_of()`

Linux 驱动大量通过结构体嵌套实现“继承”（如 `struct my_dev` 内嵌 `struct cdev` 或 `struct work_struct`）。在回调函数中仅拿到内嵌成员指针时，通过 `container_of(ptr, struct my_dev, work)` 利用 `offsetof` 逆向算出宿主结构体首地址，这是内核最核心的 C 语言技巧。

## 内核栈限制与禁止操作红线

内核态运行环境极其脆弱，触碰以下红线会直接导致系统崩溃或死锁：
### 严禁在栈上分配大数组或深层递归

- **内核栈确实有限且很小**，因此大型局部数组、深调用链和递归都可能导致栈溢出。但栈大小取决于架构和配置，`thread_info` 是否与内核栈共置也不是所有架构都相同；不宜把 ARM64、x86_64、32 位的数值写成无条件事实。
- **避免 `char buf[4096]` 是很好的规则。** 但 `-Wframe-larger-than=1024` 的阈值取决于构建配置；它通常产生编译警告，不代表一定会直接报错，除非构建把该警告提升为错误。
- **大缓冲区不要默认一律 `kmalloc`。** `kmalloc` 要求物理连续内存，大块分配可能失败；可按大小和使用场景选择 `kvmalloc`/`kvzalloc` 或页面分配。还要按当前上下文选择合适的 `GFP_*` 标志，并尽量避免在高频路径反复分配。
- **递归应避免无界或深递归。** “严禁递归”可作为项目内部的简单保守约定，但不是所有内核代码都能视为通用规则；有限、可证明深度的递归是否可接受，要结合栈预算和调用路径判断。
### 严禁使用浮点数（FPU / SIMD）

内核代码**不能随意使用** `float`、`double` 或 SIMD/向量指令。更准确地说，不是所有架构上都会必然触发“非法指令异常”：行为取决于架构、编译选项和内核是否显式管理 FPU/SIMD 状态。未经正确管理就使用这些寄存器，可能造成用户态寄存器状态被破坏，也可能触发架构相关错误。

内核确实提供了受限的 FPU 使用接口，但必须按架构 API 和调用上下文要求显式进入/退出；普通驱动代码应使用整数、定点运算或内核比例/舍入辅助函数。`DIV_ROUND_UP()`、`mult_frac()` 是常见工具，但不是所有小数算法都能直接替换成这两个宏。
### 严格区分执行上下文（严禁在原子上下文睡眠）

硬中断、Softirq/Tasklet，以及持有自旋锁时，通常不能调用可能睡眠的操作。例如：

- `msleep()`、可能阻塞的 `mutex_lock()`
- 可能缺页或睡眠的 `copy_from_user()`
- 使用 `GFP_KERNEL` 的分配

这些操作**不一定会在调用点立刻触发同一条 `BUG: scheduling while atomic`**；可能出现睡眠上下文告警、锁调试报错，或在实际阻塞/调度时出错。是否发生及报错形式取决于路径、配置和架构。`GFP_ATOMIC` 可用于某些原子上下文分配，但不能把它当成普遍替代方案：分配可能失败，且应尽量避免原子路径上的大型分配。

## 用户态与内核态边界安全（Trust Nothing）

### 不直接解引用用户态指针

用户态传入的任何指针、长度和参数都可能是恶意的或已缺页换出。所以：
- 不要直接解引用 `__user` 指针。用 `copy_from_user()` / `copy_to_user()`，或 `get_user()` / `put_user()` 等 uaccess 接口。无效地址可能触发缺页处理或访问错误；SMAP/PAN 是额外的硬件防护，不是可以依赖来替代正确 uaccess 的机制。
- `copy_from_user()` 和 `copy_to_user()` 返回**未成功复制的字节数**：零表示全部成功，非零表示部分或全部失败。`get_user()` / `put_user()` 则通常返回 `0` 或 `-EFAULT`，不是未复制字节数。
- uaccess 可能触发缺页并睡眠，所以通常不能在硬中断、Softirq 或持有自旋锁时调用。
- 复制成功也不代表输入可信：还要校验长度、枚举值、标志位和内部指针；计算 `长度 × 元素大小` 或 `偏移 + 长度` 时要防整数溢出，并限制分配和复制的最大尺寸。地址范围检查也不能替代真正的复制和参数验证。

### 防整数溢出校验

用户态传入 `offset` 和 `len` 时，直接写 `if (offset + len > max_size)` 可能因无符号整数回绕（Wrap-around）绕过检查。应使用内核安全算术宏 `check_add_overflow()` / `check_mul_overflow()` 或 `array_size()`。

例如检查范围：
```c
size_t end;

if (check_add_overflow(offset, len, &end) || end > max_size)
	return -EINVAL;
```
如果 `offset` 和 `len` 已经是无符号 `size_t`，也可以写成不做加法的形式：
```c
if (offset > max_size || len > max_size - offset)
	return -EINVAL;
```

计算数组大小时，`array_size(count, sizeof(*items))` 会在溢出时返回 `SIZE_MAX`，调用方仍要检查这个结果；对于结构体尾部的柔性数组，优先考虑 `struct_size()`。如果输入原本是有符号类型，还应先拒绝负值，再转换为无符号类型，以免负数转换后变成很大的长度。

## 确定性的错误处理与资源生命周期管理（`goto` 逆序回滚）

### 优先使用 `devm_*` / `pcim_*` 设备托管 API

- **`devm_*` 通常会自动回收，但前提是资源确实注册为该 `struct device` 的托管资源。** 设备绑定失败时，驱动核心会清理已登记的 devres；设备移除时，托管资源在驱动的 `remove()` 回调之后释放，通常按登记的逆序释放。它不是“无论如何都自动清理”：未使用 devm 管理的资源仍要自行释放；需要在设备仍绑定时提前释放的资源，也应显式处理。
	> **devres** 是 Linux 内核的 _device resource management_（设备资源管理）机制。它把资源登记到某个 `struct device` 上，设备驱动探测失败或设备解绑时，驱动核心会自动执行对应的释放操作。

- **不要为了避免手动清理而盲目使用 devm。** 某些资源的释放时机、重建/重复使用语义，或与 workqueue、IRQ 等资源之间的依赖关系，要求显式控制生命周期。可以为手动资源提供一个集中清理路径，或用 `devm_add_action_or_reset()` 把清理动作纳入 devres 管理。
### 手动资源的单出口 `goto` 阶梯回滚

- **`goto` 逆序回滚是常见且合适的模式，但不是每个函数都必须做成单出口。** 初始化步骤多、清理逻辑有顺序依赖时，使用错误标签阶梯通常最清晰；简短、无资源或清理简单的函数，直接返回错误也完全合理。
### 标准错误码返回

- **错误码采用 Linux 内核约定。** 通常返回负的 `-errno`，如 `-ENOMEM`、`-EINVAL`、`-ETIMEDOUT` 和 `-EPROBE_DEFER`。`ERR_PTR()` / `IS_ERR()` / `PTR_ERR()` 适用于专门采用错误指针约定的指针返回 API；普通指针不能一律假设可用这种方式判错。

## 内核态C库在Linux设备驱动常用的函数

### 1. 内核内存分配与生命周期托管（`devm_*` / `pcim_*` / `dmam_*`）

内核内存分配必须区分**物理连续性**、**是否允许睡眠**以及**资源自动回收（`devm_*`）**：

| 函数接口                                        | 头文件                   | 核心用途与注意事项                                                                                             |
| ------------------------------------------- | --------------------- | ----------------------------------------------------------------------------------------------------- |
| `kmalloc()` / `kzalloc()` / `kfree()`       | <linux/slab.h>        | 分配**物理连续**的普通内核内存（`kzalloc` 自动清零）。进程上下文用 `GFP_KERNEL`（允许睡眠），中断/自旋锁等原子上下文必须用 `GFP_ATOMIC`（严禁睡眠）        |
| `devm_kzalloc()` / `devm_kmalloc()`         | <linux/device.h>      | **设备托管内存分配**。绑定到 `struct device`，当 `probe()` 失败或 `remove()` 卸载时自动逆序释放，现代驱动存放私有数据首选                    |
| `vmalloc()` / `vzalloc()` / `vfree()`       | <linux/vmalloc.h>     | 分配**虚拟连续、物理不连续**的大块内存（如加载固件镜像），仅限进程上下文，不可直接用于连续 DMA                                                   |
| `kvmalloc()` / `kvzalloc()` / `kvfree()`    | <linux/mm.h>          | 优先尝试 `kmalloc`，物理连续内存不足时自动降级为 `vmalloc`                                                               |
| `__get_free_pages()` / `alloc_pages()`      | <linux/gfp.h>         | 按页（$2^N$ 个物理页框）分配连续底层物理页，适合需要严格页对齐或构建 Scatter-Gather 列表的场景                                            |
| `dma_alloc_coherent()` / `dma_map_single()` | <linux/dma-mapping.h> | **分配一致性 DMA 内存**（适合描述符环）或**映射流式 DMA 缓冲区**（配合 `dma_sync_single_for_*` 处理 Cache 一致性），获取合法的 `dma_addr_t` |

传统驱动在 `probe()` 初始化失败或 `remove()` 卸载时，需要手写冗长的 `goto` 逆序清理代码，极易漏释资源。Linux 内核引入了 **Devres（Device Resource Management）** 机制：所有带 `devm_`、`pcim_`、`dmam_` 前缀的接口都会将申请的资源挂载到 `struct device` 的内部链表上；**一旦 `probe()` 返回错误码，或设备 `remove()` 执行完毕，内核会自动按申请的严格逆序释放全部资源**。

现代驱动编写中，全生命周期托管不仅覆盖内存，还覆盖了几乎所有硬件与系统资源：

- **内存托管**：`devm_kzalloc()` / `devm_kmalloc()` / `devm_kcalloc()` / `devm_kstrdup()`，用于分配绑定设备生命周期的私有数据结构，是现代驱动 `probe()` 的首选。
- **DMA 内存托管**：`dmam_alloc_coherent()`，等价于 `dma_alloc_coherent()` 的自动托管版本，卸载时自动释放一致性 DMA 缓冲区。
- **MMIO 寄存器映射托管**：
	- 通用平台外设：`devm_ioremap_resource()` / `devm_platform_ioremap_resource()`，自动完成“申请内存区独占 + `ioremap` 映射”。
	- PCIe 设备：`pcim_enable_device()`（自动使能与关闭设备）、`pcim_iomap_regions()` + `pcim_iomap_table()`（等价于 `pci_request_regions()` + `pci_iomap()` 的托管版）。
- **中断托管**：`devm_request_irq()` / `devm_request_threaded_irq()`，设备解绑时自动释放中断号。
- **SoC 片上基础资源托管**：`devm_clk_get()`（时钟）、`devm_reset_control_get()`（复位）、`devm_gpiod_get()`（GPIO）、`devm_regulator_get()`（电源域），均在设备卸载时自动归还引用。
- **自定义兜底托管（高频工程利器）**：`devm_add_action_or_reset(dev, action_fn, data)`。对于内核没有提供 `devm_*` 版本的动作（如 `clk_prepare_enable()`、创建 Workqueue、注册自定义回调），可以用它把释放函数手动塞进 `devres` 链表，彻底消除 `goto` 回滚链并保证严格的逆序释放。

<mark style="background: #FF5582A6;">避坑点</mark>：
- **进程上下文**（`probe()`、`ioctl()`、`read()`/`write()`）：分配内存使用 `GFP_KERNEL`，内存紧张时允许休眠等待回收，成功率高。
- **原子上下文**（硬中断 ISR、Softirq/Tasklet、持有 `spinlock` 期间）：**绝对禁止睡眠**，内存分配必须用 `GFP_ATOMIC`（可能失败，必须判空），且严禁调用 `vmalloc()`、`mutex_lock()` 或 `copy_from_user()`。
- 绝不能直接把 `kmalloc()` 返回的虚拟地址或 `virt_to_phys()` 转出的物理地址写入硬件 DMA 寄存器。
- 必须在 `probe()` 中先调用 `dma_set_mask_and_coherent(&dev, DMA_BIT_MASK(64))`（不支持则回退 32 位）声明硬件寻址能力。
- 使用 `dma_map_single()` 做流式 DMA 时，CPU 与硬件交替访问前后必须调用 `dma_sync_single_for_device()` / `dma_sync_single_for_cpu()` 维护 Cache 一致性；`vmalloc()` 内存物理不连续，不能用 `dma_map_single()`，必须逐页提取后走 `dma_map_sg()`。
- **禁止跨接口释放**：用 `devm_kzalloc()` 申请的内存绝不能调用普通 `kfree()` 释放（卸载时会触发 Double Free 宕机），若需提前手动释放必须调用 `devm_kfree()`。
- SoC 片上外设常依赖其他驱动（如 Clock、Reset、Pinctrl、Regulator）先初始化完成。如果在 `probe()` 中获取这些资源返回 `-EPROBE_DEFER`，驱动不要当成致命报错打印 `dev_err`，而是直接向上返回 `-EPROBE_DEFER`（或使用 `dev_err_probe()`），内核会自动把该设备挂入延迟队列，待依赖驱动就绪后重新触发 `probe()`。
- Linux 内核栈空间通常仅 8KB ~ 16KB，驱动函数内 **严禁在栈上定义大数组（如 `char buf[4096]`）或写递归**，大缓冲区一律走动态分配；同时内核默认不保存浮点寄存器，严禁在驱动中使用 `float` / `double`。

### 2. 字符串处理、内存操作与安全校验

内核重实现了标准库操作，并增加了防溢出（`strscpy`）和防整数回绕宏：
- **内存块操作**（`<linux/string.h>`）：`memset()`、`memcpy()`、`memmove()`、`memcmp()`、`memzero_explicit()`（清零敏感密钥，防止被编译器优化消除）。
- **安全字符串操作**（`<linux/string.h>`）：
	- `strscpy(dst, src, size)`：现代内核首选的安全拷贝（替代已弃用的 `strcpy` / `strncpy`），保证目标字符串末尾以 `\0` 结尾。
	- `strlen()`、`strcmp()`、`strncmp()`、`strchr()`、`strstr()`、`kstrtou32()` / `kstrtoint()`（字符串转整型，带进制与溢出检查）。
- **格式化输出**（`<linux/kernel.h>`）：`snprintf()`、`scnprintf()`（返回实际写入字符数，连续拼接日志时不会溢出）。
- **防整数溢出宏**（`<linux/overflow.h>`）：`check_add_overflow()`、`check_mul_overflow()`、`array_size(a, b)`（校验用户态传入的长度参数防回绕）。

### 3. 硬件寄存器 I/O 访问（MMIO / Port I/O）与位操作

驱动严禁直接解引用物理地址或裸指针读写外设寄存器，必须经过映射与标准屏障接口：

- **地址映射与释放**：
	- `ioremap()` / `iounmap()`（`<linux/io.h>`）及托管版本 `devm_ioremap_resource()`：将物理 MMIO 地址映射为内核虚拟地址。
	- `pci_iomap()` / `pcim_iomap_regions()`（`<linux/pci.h>`）：PCIe BAR 空间专用映射接口。
- **MMIO 读写原语**（`<linux/io.h>`）：
	- `ioread8()` / `ioread16()` / `ioread32()` / `ioread64()` 与对应的 `iowrite*()`（通用跨架构接口，自带内存屏障）。
	- `readb()` / `readw()` / `readl()` / `readq()` 与 `writeb()` / `writew()` / `writel()` / `writeq()`（常见于内存映射外设；若需无屏障高速批量读写可用 `readl_relaxed()` / `writel_relaxed()`）。
- **位运算、位掩码与大小端转换**：
	- `<linux/bits.h>` / `<linux/bitfield.h>`：`BIT(nr)`、`GENMASK(h, l)`、`FIELD_GET(mask, reg)`、`FIELD_PREP(mask, val)`。
	- `<linux/bitops.h>`：原子位操作 `set_bit()`、`clear_bit()`、`test_and_set_bit()`，以及位查找 `find_first_bit()`、`ffs()`、`fls()`、`hweight32()`（统计 1 的个数）。
	- `<asm/byteorder.h>`：`cpu_to_le32()`、`le32_to_cpu()`、`cpu_to_be32()`、`be32_to_cpu()`（处理 CPU 与外设寄存器/描述符的大小端差异）。
### 4. 并发同步、原子操作与内存屏障
#### 自旋锁（Spinlock）
自旋锁（Spinlock）是 Linux 内核中最核心的底层并发同步原语，主要用于保护**极短的临界区**以及**中断上下文与其他执行上下文共享的数据结构**。当一个 CPU 核心尝试获取已被其他核心占用的自旋锁时，它**不会休眠或让出 CPU**，而是在原地循环忙等（Spin），直到锁被释放。

自旋锁的本质是利用 CPU 硬件提供的**原子读-改-写指令**（如 x86 的 `LOCK CMPXCHG`、ARM 的 `LDXR/STXR` 或 `LSE Atomics`）配合内存屏障实现多核互斥。

类似于：
> **你拿着一张排队号，站在自己的位置上不停看“轮到我了吗”，轮到你时用原子操作把门锁上；等的时候不离开（不睡眠），而且你站的位置本身就让别人没法插队（关抢占）。**

获取流程
```c
spin_lock:
  1. 关闭抢占（preempt_disable）—— 防止持锁任务被抢占后同 CPU 其他任务死锁
  2. 原子地尝试把锁从 unlocked 改为 locked
  3. 失败则自旋（qspinlock 会排队，减少总线风暴）
  4. 成功后记录 owner（调试模式）

spin_unlock:
  1. 原子释放锁
  2. 重新开启抢占（preempt_enable）	
```

| **接口函数**                                               | **关抢占** | **关软中断 (BH)** | **关本地硬中断**      | **适用场景（共享临界区的双方）**                                     |
| ------------------------------------------------------ | ------- | ------------- | --------------- | ------------------------------------------------------ |
| **`spin_lock()`** / `spin_unlock()`                    | 是       | 否             | 否               | 仅限**进程上下文 ↔ 进程上下文**共享（且绝不会被中断访问）                       |
| **`spin_lock_bh()`** / `spin_unlock_bh()`              | 是       | **是**         | 否               | **进程上下文 ↔ 软中断 / Tasklet / NAPI / Timer** 共享            |
| **`spin_lock_irq()`** / `spin_unlock_irq()`            | 是       | 否             | **是**           | **进程上下文 ↔ 硬中断 ISR** 共享，且**明确知道加锁前中断是开启的**              |
| **`spin_lock_irqsave()`** / `spin_unlock_irqrestore()` | 是       | 否             | **是**（保存/恢复原状态） | **最安全通用**：**任何上下文 ↔ 硬中断 ISR** 共享，或在不确定当前中断开关状态的公共函数中调用 |
| **`spin_trylock()`**                                   | 是       | 否             | 否               | 尝试获取锁，成功返回非 0，失败立刻返回 0（**不忙等**），适合避免死锁的探测逻辑            |
**自旋锁常见问题**：

<mark style="background: #FFF3A3A6;">1. 为什么需要关闭本地中断？</mark>
假设驱动中有一个共享队列，**进程上下文（如 `ioctl`）** 和**硬中断 ISR** 都会操作它。如果你在进程中只调用了普通的 `spin_lock()`（没关本地中断）：
1. CPU 0 上的进程调用 `spin_lock()` 成功拿到锁，正在修改链表。
2. 此时外设触发硬件中断，**恰好路由到了 CPU 0**，硬件强行打断当前进程，切入 ISR。
3. ISR 也尝试调用 `spin_lock()` 获取同一把锁。
4. **死锁瞬间形成**：ISR 在 CPU 0 上原地死等锁释放；而被打断的进程因为 ISR 没退出，永远无法重新获得 CPU 0 去执行 `spin_unlock()`。整个核心彻底卡死！
<mark style="background: #FFF3A3A6;">如何解决？</mark>
- 只要临界区会被硬中断访问，进程侧必须使用 `spin_lock_irqsave()`；若仅与软中断/NAPI/Tasklet 共享，使用 `spin_lock_bh()`。

<mark style="background: #FFF3A3A6;">2. 为什么递归加锁会出现死锁（不可重入）？</mark>
Linux 自旋锁不支持重入。同一执行流在持锁状态下，直接或通过深层函数调用链再次请求同一把锁，瞬间原地死锁。

例如：驱动里有一个“复位硬件”的函数 `reset_hw()`：
- 场景 1：用户态通过 `ioctl` 单独调用 `reset_hw()`，所以它内部必须加锁保护寄存器。
- 场景 2：异常处理函数 `handle_error()` 已经拿到锁了，在处理完状态后，想顺手调用 `reset_hw()` 复位一下硬件。
```c
void reset_hw(struct my_dev *dev)
{
    unsigned long flags;
    spin_lock_irqsave(&dev->lock, flags);
    /* 写寄存器复位硬件... */
    spin_unlock_irqrestore(&dev->lock, flags);
}

void handle_error(struct my_dev *dev)
{
    unsigned long flags;
    spin_lock_irqsave(&dev->lock, flags);
    /* 记录错误状态... */
    reset_hw(dev);   /* 致命！自己手里还攥着 dev->lock，进去又抢一次 -> 原地自死锁 */
    spin_unlock_irqrestore(&dev->lock, flags);
}
```
<mark style="background: #FFF3A3A6;">如何解决？</mark>
将内部辅助函数拆分为“无锁版本（如 `__do_work_locked()`）”与“带锁入口版本”，并用 `lockdep_assert_held(&lock)` 在编译/调试期强制校验持锁前提。
```c
/* 1. 内部辅助函数（函数内部不加锁，前提是调用者必须已经持锁） */
static void __reset_hw_locked(struct my_dev *dev)
{
    lockdep_assert_held(&dev->lock);  /* 强制校验：调用我之前必须已经拿着这把锁 */

    /* 纯粹的硬件复位操作，不再碰锁... */
}

/* 2. 带锁入口版本（给外部如 ioctl / sysfs 直接调用） */
void reset_hw(struct my_dev *dev)
{
    unsigned long flags;
    spin_lock_irqsave(&dev->lock, flags);
    __reset_hw_locked(dev);
    spin_unlock_irqrestore(&dev->lock, flags);
}

/* 3. 已经持锁的内部函数：直接调内部辅助版本，彻底避免重复加锁 */
void handle_error(struct my_dev *dev)
{
    unsigned long flags;
    spin_lock_irqsave(&dev->lock, flags);
    /* 记录错误状态... */
    __reset_hw_locked(dev);  /* 安全！不会二次加锁 */
    spin_unlock_irqrestore(&dev->lock, flags);
}
```

<mark style="background: #FFF3A3A6;">3. 为什么AB-BA交叉锁序会出现死锁？</mark>
核 0 持有锁 A 等待锁 B，核 1 持有锁 B 等待锁 A，双核同时满载空转锁死。
<mark style="background: #FFF3A3A6;">如何解决？</mark>
全模块强制约定统一的加锁顺序；开发阶段开启内核 **`CONFIG_PROVE_LOCKING`（Lockdep）**，无需等到死锁真正发生即可自动捕获潜在的锁依赖环。

<mark style="background: #FFF3A3A6;">4. 持锁状态下调用可引起系统睡眠的函数会出现什么问题？</mark>
获取自旋锁后本地抢占已被关闭，进入原子上下文。此时若调用 `msleep()`、`mutex_lock()`、`copy_from_user()`、`vmalloc()` 或 `kmalloc(..., GFP_KERNEL)`，一旦触发调度切换，内核直接报 `BUG: scheduling while atomic` 崩溃，甚至引发调度器死锁。
<mark style="background: #FFF3A3A6;">如何解决？</mark>
持锁期间严禁任何可能阻塞的调用，内存分配必须改用 `GFP_ATOMIC` 并做好判空处理。

自旋锁必须遵守的规则：
- 持锁期间绝对禁止睡眠（原子上下文红线）；
- 临界区必须极短；
- 严禁递归加锁（不可重入）；
- 多把锁必须严格按固定顺序获取；
#### 互斥锁（Mutex）
互斥锁（`struct mutex`）是 Linux 内核中最常用的**可睡眠互斥原语**，专门用于保护**仅在进程上下文运行、耗时较长或临界区内可能发生睡眠**的共享资源（例如用户线程通过 `ioctl` 提交 DMA 请求、I2C/SPI/MDIO 等慢速总线通信）。当线程尝试获取已被占用的互斥锁时，它会主动让出 CPU 进入休眠状态（阻塞），待锁释放后再被调度器唤醒。

类似于
> **一把只有一把钥匙的房间**：谁拿到钥匙谁进去，别人拿不到就**去旁边睡觉等通知**，而不是站在门口一直拧把手。


|**接口函数**|**行为与返回值**|**典型适用场景**|
|---|---|---|
|**`DEFINE_MUTEX(name)`** / **`mutex_init(&lock)`**|静态定义或动态初始化互斥锁|全局静态锁用前者；内嵌在设备私有结构体（`devm_kzalloc`）中的锁必须在 `probe()` 中用后者初始化|
|**`mutex_lock(&lock)`**|拿不到锁则进入**不可中断睡眠**（`D` 状态），不响应信号|临界区极短且绝不能中途被打断的内核内部逻辑（慎用于可能长期阻塞的硬件等待）|
|**`mutex_lock_interruptible(&lock)`**|拿不到锁则进入**可中断睡眠**（`S` 状态）；成功返回 `0`，被信号（如 `Ctrl+C`）打断返回 `-EINTR`|**用户态系统调用（`read`/`write`/`ioctl`）首选**，避免硬件异常卡死时用户进程变成杀不死的僵尸 `D` 态|
|**`mutex_lock_killable(&lock)`**|仅响应致命信号（如 `SIGKILL`），被打断返回 `-EINTR`|不希望被普通信号打断、但允许用户用 `kill -9` 强杀的场景|
|**`mutex_trylock(&lock)`**|尝试获取锁，**绝不睡眠**；成功返回 `1`，失败立刻返回 `0`|非阻塞试探（如用户态 `O_NONBLOCK` 标志下的访问）|
|**`mutex_unlock(&lock)`**|释放互斥锁并唤醒等待队列中的下一个线程|必须由持锁线程成对调用|
|**`mutex_destroy(&lock)`**|调试阶段标记锁已销毁（开启 `CONFIG_DEBUG_MUTEXES` 时检测非法复用）|设备 `remove()` 释放私有结构体前调用|

**互斥锁常见问题**：

<mark style="background: #FFF3A3A6;">递归加锁死锁</mark>
Linux 内核的 `struct mutex` 默认不支持重入。同一线程在持有 `mutex` 时，直接或通过深层调用链再次请求同一把锁，会立刻把自己挂起休眠，且永远没人能唤醒它。

<mark style="background: #FFF3A3A6;">如何解决？</mark>
采用与自旋锁相同的拆分范式——拆分为带锁入口函数和内部无锁辅助函数（如 `__do_op_locked()`），并在内部函数开头加上 `lockdep_assert_held(&dev->lock)` 强制校验。

<mark style="background: #FFF3A3A6;">在中断或者原子上下文中使用互斥锁会出现什么现象？</mark>
在硬中断 ISR、Softirq/Tasklet、Timer 回调或持有 `spinlock` 期间调用 `mutex_lock()`。一旦触发睡眠调度，内核立刻报 `BUG: scheduling while atomic` 崩溃。

<mark style="background: #FFF3A3A6;">如何解决？</mark>
凡是与中断共享的临界区，一律改用 `spinlock_t`；若必须在中断触发后获取 `mutex`，应将耗时逻辑推迟到 **Threaded IRQ（线程化中断）** 或 **Workqueue（工作队列）** 中执行。

<mark style="background: #FFF3A3A6;">优先级反转（Priority Inversion）</mark>
低优先级任务 L 持有 `mutex` 后，被中等优先级任务 M 抢占 CPU；此时高优先级任务 H 尝试获取同一把 `mutex` 被迫休眠。只要 M 一直霸占 CPU，L 就没机会运行并释放锁，导致高优先级任务 H 被低/中优先级任务无限期阻塞。

<mark style="background: #FFF3A3A6;">如何解决？</mark>
普通 `struct mutex` **不支持优先级继承（PI）**。在强实时嵌入式或工业控制场景下，应改用支持优先级继承的 **`struct rt_mutex`**（当 H 等待 L 持有的锁时，内核会临时将 L 的优先级提升至与 H 相同，使其尽快运行完并释放锁）。

自旋锁必须遵守的规则：
- 严禁在中断或原子上下文中使用；
- 严格的“谁加锁、谁解锁”所有权原则（Ownership）；
- 严禁递归加锁（不可重入）；
- 严禁对已持有的锁重新初始化或释放其宿主内存；
- 多锁加锁顺序与优先级反转防范;
	- 同时获取多把互斥锁时，所有代码路径必须严格遵守统一的加锁顺序，避免 **AB-BA 死锁**（开发期开启 `CONFIG_PROVE_LOCKING` / Lockdep 检测）。

#### 原子变量

#### 等待与完成

#### 防优化屏障


