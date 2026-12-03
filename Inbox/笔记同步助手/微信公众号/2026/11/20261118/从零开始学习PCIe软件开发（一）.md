---
author: 霞姐聊IT
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzUxMjEyNDgyNw==&mid=2247527997&idx=1&sn=8742e5dc3f1e99f128e4a0a37a686b9a&chksm=f803d6e8da9f98d42680d3ef480fbc93ed15ef5fddd3176ef287ce950441cc9a4857b887eb66&mpshare=1&scene=1&srcid=11185iUDUuzL9641dLBmwE4Q&sharer_shareinfo=b81ecd526b2bf7b649bed24951bdfae3&sharer_shareinfo_first=b81ecd526b2bf7b649bed24951bdfae3#rd
saved: 2026-11-18 23:18:30
tags:
  - 笔记同步助手
id: 2806364d-3a39-4de5-8079-78a25f77a4ff
---

公众号名称：一口Linux

作者名称：霞姐聊IT

发布时间：2026-11-18 22:27

## 一、前言：PCIe软件开发的核心内容

PCIe是服务器、PC和许多嵌入式系统中主流的高速设备互连标准。

GPU、NVMe固态硬盘、高速网卡、FPGA加速卡、视频采集卡等硬件设备，很多都通过PCIe与主机系统连接。

对驱动开发工程师而言，学习PCIe并不需要从物理层电气规范、信号编码和链路训练算法入手，更重要的是理解以下问题：

_OS__如何发现PCIe设备？_

_软件如何读取PCIe设备配置空间？_

_CPU如何访问设备内部寄存器？_

_PCIe设备如何通过DMA访问主机内存？_

_设备完成传输后，如何通知CPU？_

_驱动如何管理多个并发请求？_

_当DMA超时、中断丢失或设备异常时，如何定位问题？_

这些问题构成了PCIe软件开发的主要工作内容。

PCIe软件开发可以归纳为五个核心模块：

**设备枚举→BAR/MMIO访问→DMA数据传输→中断处理→设备管理与调试。**

本文主要讨论Linux Host侧的普通PCIe设备驱动，而不是PCIe Root Complex控制器驱动或Endpoint侧驱动。

这几类驱动开发虽然共享PCIe基础知识，但软件架构和开发重点存在明显差异。

![[Inbox/笔记同步助手/微信公众号/2026/11/images/7b321372b37af2b1520f2a6d9da73652_MD5.jpg]]

## **二、建立PCIe系统架构的基本认识**

### **2.1PCIe系统三要素**

一个典型的PCIe系统包含三个重要角色。

**RootComplex（RC）**

**它承担主机侧 PCIe 事务处理、配置空间访问及地址转换等硬件功能，并为操作系统枚举和访问 PCIe 设备提供基础支持。**

**在此基础上，Linux 通过 PCI 子系统完成设备枚举、资源分配和驱动匹配等工作。**

**Endpoint（EP）**

Endpoint是PCIe总线上的终端设备，例如FPGA、NVMe SSD、网卡和加速器。

普通Linux PCIe驱动开发主要围绕Endpoint展开。

**PCIeSwitch**

PCIe Switch允许多个Endpoint连接到PCIe拓扑中，并负责相关事务的路由和转发。

简化系统拓扑示意图如下：

![[Inbox/笔记同步助手/微信公众号/2026/11/images/3e8d6388472c1ed61ec4956d32cc2aee_MD5.jpg]]

  

### 2.2 PCIe协议分层

PCIe协议分为三层：

| **协议层** | **主要功能** | **软件开发关注点** |
| --- | --- | --- |
| Transaction Layer | 事务请求和完成机制 | TLP、Memory Read/Write、Completion |
| Data Link Layer | 可靠链路传输 | DLLP、ACK/NAK、重放 |
| Physical Layer | 物理信号及链路训练 | Link Speed、Link Width、LTSSM |

对于初学PCIe驱动的软件工程师，建议先掌握事务层（Transaction Layer），并理解链路速率和宽度等基本概念。

LTSSM、物理层均衡训练和电气规范可以在后续从事链路调试时深入学习。

### **2.3 理解TLP**

TLP（Transaction Layer Packet）是 PCIe 事务层数据包，用于在 PCIe 设备之间传递读写请求、配置访问、完成响应及消息通知等事务信息。

它主要包括 Memory Request、I/O Request、Configuration Request、Completion 和 Message 等类型。

不同类型的 TLP 具有不同的用途和完成语义。

| **TLP 类型** | **主要作用** | **事务特点** |
| --- | --- | --- |
| Memory Read（MRd） | 读取设备或内存地址空间中的数据 | Non-Posted，需要 Completion |
| Memory Write（MWr） | 向设备或内存地址空间写入数据 | Posted，不需要 Completion |
| I/O Read / Write | 访问 PCI I/O 地址空间 | Non-Posted，需要 Completion |
| Configuration Read / Write | 访问 PCIe 设备配置空间 | Non-Posted，需要 Completion |
| Completion（Cpl/CplD） | 返回请求的完成状态或读取数据 | 响应报文 |
| Message（Msg/MsgD） | 传递中断、错误报告等消息 | Posted，不需要 Completion |
| AtomicOp | 执行受支持的原子操作 | Non-Posted，需要 Completion |

对于普通PCIe设备驱动开发人员来说，最常接触的是 Memory Read/Write、Configuration Request 以及与中断和错误处理相关的事务。

驱动开发人员通常不需要自行构造这些 TLP，因为相关事务由 CPU、Root Complex 或 PCIe 控制器等硬件生成。但理解其基本语义，有助于认识软件操作与 PCIe 总线行为之间的关系。

例如：

**Memory Write Request 属于 Posted Request**，不需要接收方返回 Completion TLP。

比如，CPU 通过 iowrite32()向设备的 MMIO 寄存器写入数据时，函数返回并不意味着写入事务已经到达设备，更不代表设备内部操作已经完成。写入事务可能仍处于主机、PCIe 桥或其他路径中的缓冲队列。

**Memory Read Request 属于 Non-Posted Request**，需要接收方返回携带数据的 Completion with Data（CplD）TLP。

比如，CPU 通过 ioread32()读取设备的 MMIO 寄存器时，需要等待相应数据返回才能取得读取结果。其访问延迟通常包含请求传输、目标处理和 Completion 返回等环节。

在满足 PCIe 排序规则的条件下，读取同一设备的适当寄存器，还可以用于刷新此前的 Posted Write（Read-back Flush），确保相关写入按规定到达设备。但需要注意，这并不表示设备已经完成由寄存器写入触发的 DMA 等异步操作。

除了 Memory Request，其他 TLP 类型同样与驱动开发密切相关。

例如：

(1)**Configuration Request：**在 PCIe 设备枚举和配置过程中，Host 通过配置事务读取 Vendor ID、Device ID、BAR 和 Capability 等信息。

Linux 驱动中的 pci\_read\_config\_\*()等接口与这类访问有关。

(2)**Completion：**用于响应 Non-Posted Request。

理解 Completion 的状态和超时机制，有助于分析配置访问失败、MMIO 读取异常以及 Completion Timeout 等问题。

(3)**Message：**用于在 PCIe 设备之间传递特定的控制和事件信息，例如错误报告、电源管理事件等。

与 Memory Read/Write 不同，Message TLP 不以普通内存读写为目的， 而是通过专门的消息类型传递相应信息。

例如，PCIe 设备检测到错误时，可以通过 Error Message 向上游报告错 误事件。

(4)**AtomicOp：**为支持该功能的设备提供特定原子操作能力，通常属于高级设备或特殊应用场景，初学阶段了解其用途即可。

·

**对于驱动开发人员，理解 TLP 的重点不是记忆所有报文格式，而是掌握以下几个问题：**

(1)**事务类型：**软件执行的配置访问、MMIO 读写、DMA 和设备通知，分别涉及哪些 PCIe 事务

(2)**完成语义：**哪些请求需要 Completion，哪些不需要；事务完成与设备内部操作完成有什么区别

(3)**顺序与可见性：**Posted Write、Non-Posted Request 和 PCIe 排序规则如何影响寄存器访问与 DMA 控制

(4)**性能与调试：**TLP 类型、请求与完成延迟、Max Payload Size（MPS）和 Max Read Request Size（MRRS）等因素如何影响传输性能与问题定位

掌握这些基本概念后，再结合PCIe 配置空间、BAR/MMIO、DMA 和中断开发进行实践，就能逐步建立从软件API 到 PCIe 总线事务的完整认识。

## **三、PCIe软件开发需要掌握的基础知识**

PCIe软件开发是C语言、Linux内核、内存管理、并发控制和计算机体系结构的综合应用。

### **3.1C语言基础**

PCIe 驱动主要使用 C 语言开发，需要重点掌握指针和结构体、位运算与位掩码、内存对齐、整数类型和宽度、大小端转换、错误处理以及资源生命周期管理等知识。

这些知识在 PCIe 驱动开发中有着直接的应用：

**指针和结构体**： 用于组织设备私有数据、DMA描述符和缓冲区信息，以及管理寄存器映射地址。

**位运算与位掩码**：用于读取和设置设备寄存器中的控制位、状态位，例如使能 DMA、清除中断状态等。

**内存对齐**：用于满足 DMA 缓冲区、描述符以及硬件数据结构的对齐要求。

**整数类型和宽度**： 用于正确表示寄存器值、DMA 地址和传输长度，避免数据截断或溢出。

**大小端转换**：用于处理 CPU 与设备之间的数据表示差异，确保寄存器字段和数据结构被正确解析。

**错误处理与资源生命周期**： 用于处理设备初始化失败、DMA 超时及设备移除等情况，确保已申请的内存、BAR 映射和中断资源得到正确释放。

### **3.2Linux内核基础**

PCIe 设备驱动通常运行在Linux 内核空间，因此需要理解 Linux 设备驱动模型、内存管理、并发同步、中断处理以及内核调试等基本机制。

建议重点掌握以下内容：

| 基础知识 | 在 PCIe 驱动中的应用 |
| --- | --- |
| 内核模块 | 实现 PCIe 驱动的加载、初始化和卸载 |
| Linux Device Driver Model | 理解设备、驱动和总线之间的关系，以及设备生命周期管理 |
| PCI Driver Model | 通过pci\_driver、probe()和remove()实现 PCIe 设备匹配、初始化与移除 |
| kmalloc()/ kzalloc() | 分配驱动私有数据、请求管理结构等普通内核内存 |
| mutex | 串行化可能睡眠的操作，例如用户线程提交 DMA 请求 |
| spinlock | 保护中断上下文与其他执行上下文共享的队列或状态 |
| atomic\_t | 实现独立计数器、标志位等简单原子操作 |
| Wait Queue | 等待设备状态变化或 DMA 相关事件 |
| Completion | 等待某次 DMA 传输完成，并由中断等执行路径通知等待线程 |
| Workqueue | 将需要延后执行或可能睡眠的设备处理任务交给工作线程 |
| 中断上下文 | 理解 MSI/MSI-X 中断处理中的执行限制和同步要求 |
| 内核日志和调试接口 | 定位设备枚举失败、BAR 访问异常、DMA 超时和中断问题 |

其中，**PCI Driver Model、内存管理、并发同步和中断处理**是后续学习 BAR/MMIO、DMA 及 MSI/MSI-X 的重要基础。

需要注意，kmalloc()/ kzalloc()主要用于普通内核内存分配。

对于需要由 PCIe 设备直接访问的 DMA 缓冲区，还必须根据具体场景使用 Linux DMA API，例如 dma\_alloc\_coherent()或dma\_map\_single()，不能将普通内核虚拟地址直接交给设备使用。

### **3.3三种必须区分的地址**

在 PCIe 驱动开发中，CPU 需要访问设备寄存器、管理数据缓冲区，而PCIe 设备也可能通过 DMA 直接访问主机内存。

因此，理解CPU 虚拟地址、CPU 物理地址和 DMA 地址之间的区别非常重要。

| **地址类型** | **含义** | **在 PCIe 驱动中的用途** |
| --- | --- | --- |
| CPU 虚拟地址 | CPU 通过 MMU 地址转换机制使用的地址 | 驱动访问内核数据结构、DMA 缓冲区中的数据，以及通过映射后的虚拟地址访问设备 MMIO 寄存器 |
| CPU 物理地址 | 主机物理地址空间中的地址 | 表示主机内存的物理位置，是理解内存映射和 DMA 地址转换的基础 |
| DMA 地址 | PCIe 设备进行 DMA 时使用的地址 | 驱动将其配置到设备 DMA 寄存器或描述符中，使设备能够访问对应的主机缓冲区 |

例如，当 PCIe 设备需要通过 DMA 从主机内存读取数据时，驱动首先准备一块内存缓冲区。

CPU 使用虚拟地址向缓冲区写入待传输的数据，而 PCIe 设备则使用驱动提供的 DMA 地址访问该缓冲区。

**需要特别注意：DMA 地址不一定等于 CPU 物理地址。**

在启用 IOMMU 的系统中，设备使用的 DMA 地址可能是 I/O 虚拟地址（IOVA），需要经过 IOMMU 转换才能访问实际的物理内存。即使系统没有启用 IOMMU，也不能假设 DMA 地址与 CPU 物理地址始终相同，因为平台还可能存在其他地址转换或 DMA 寻址限制。

因此，PCIe 驱动不能简单地将 CPU 虚拟地址转换为物理地址，再直接写入设备的 DMA 控制寄存器。

正确的做法是通过 Linux DMA Mapping API，例如 dma\_alloc\_coherent()、dma\_map\_single()等，获取设备可使用的 DMA 地址，并按照 DMA API 的要求管理缓冲区的映射、同步和释放。

**理解这三种地址及其转换关系，是后续掌握 PCIe DMA 数据传输、IOMMU 和 DMA 缓冲区管理的重要基础。**

  

## 四、**第一步实践：观察LinuxPCIe设备枚举**

学习PCIe 软件开发，最好的起点是观察 Linux 如何发现、识别和管理真实的 PCIe 设备。

Linux系统启动后，PCI子系统通过**设备枚举**发现PCIe 设备，读取配置空间以识别设备身份和资源需求，并管理设备所需的地址资源。

在此基础上，Linux 根据设备信息进行**驱动匹配**，由对应驱动完成设备初始化。

理解这一过程，有助于建立从PCIe硬件设备到Linux驱动程序的整体认识。

接下来，我们将通过lspci 等工具，逐步观察设备枚举结果、配置空间、BAR 资源及驱动绑定情况。

  

### **4.1 使用 lspci 查看 PCIe 设备**

lspci是Linux 中查看 PCI/PCIe 设备信息的常用命令。

通过不同选项，可以查看设备枚举结果、设备ID、PCIe 拓扑、BAR 资源、链路状态及驱动绑定情况。

在PCIe 驱动开发中，通常先使用 lspci确认设备是否被Linux 识别，再检查设备 ID、硬件资源和驱动绑定状态，并结合内核日志分析初始化问题。

  

#### **（1）查看设备是否成功枚举**

执行：

lspci

该命令列出Linux 当前识别到的 PCI/PCIe 设备。

例如，开发FPGA PCIe 驱动时，可以先通过该命令确认 FPGA 板卡是否出现在设备列表中。

如果设备没有出现，应优先检查设备供电、复位、PCIe 链路以及上游 Root Port 等硬件和平台配置。

需要注意，**设备出现在lspci 中，只表示 Linux已经发现对应的Function，不代表设备已经绑定驱动或能够正常工作。**

  

#### **（2）查看设备 ID，理解驱动匹配**

执行：

lspci -nn

可能看到类似输出：

01:00.0 Processing accelerators \[**1200**\]: Device \[**1234**:**5678**\]

其中：

1200：Class Code，表示设备类别，这里对应 Processing Accelerator。

1234：Vendor ID，标识设备厂商。

5678：Device ID，标识设备型号。

PCIe驱动通常通过 pci\_device\_id匹配设备，例如：

static const struct pci\_device\_id my\_ids\[\] = {

{ PCI\_DEVICE(0x1234, 0x5678) },

{ 0, }

};

MODULE\_DEVICE\_TABLE(pci, my\_ids);

这里的PCI\_DEVICE()用于构造基于Vendor ID 和 Device ID 的匹配项。pci\_device\_id还支持Subsystem Vendor ID、Subsystem Device ID、Class Code 及 Class Mask 等匹配字段，也可以通过 PCI\_ANY\_ID对部分ID 字段进行通配。driver\_data则用于保存驱动相关数据，而不是独立的设备匹配条件。

Linux PCI 子系统会在设备注册和驱动注册等时机尝试设备与驱动匹配。

对于已经绑定其他驱动的设备，通常不会再自动绑定新的驱动，除非先解除原有绑定。

当设备与驱动匹配成功，并且允许进行绑定时，PCI 子系统会调用驱动的 probe()函数：

probe()返回0，表示初始化成功，设备与驱动完成绑定。

probe()返回负错误码，表示初始化失败，本次绑定不会成功。

因此，**lspci -nn 的主要用途，是确认设备实际 ID 是否与驱动的 pci\_device\_id 匹配表一致。**

如果设备可以枚举，但probe()没有执行，应继续检查驱动是否已注册、设备是否已绑定其他驱动，以及是否存在影响匹配的配置。

  

#### **（3）理解 PCI 设备地址**

Linux 通常使用 **Domain:Bus:Device.Function**标识一个PCI Function。

其中，Bus、Device、Function 简称 BDF，分别表示总线编号、设备编号和功能编号；Domain 则用于区分不同的 PCI 地址域。

执行：

lspci -D

可以显示完整的Domain，例如：

0000:01:00.0

│ │ │ │

│ │ │ └── Function：功能号

│ │ └───── Device：设备号

│ └──────── Bus：总线号

└───────────── Domain：PCI 域编号

这里的0000:01:00.0表示Domain 0000、Bus 01、Device 00、Function 0。

**为什么需要Domain？**

在具有多个PCI Host Bridge 或 PCI Segment 的系统中，可能存在多个 PCI Domain。

Linux 通常利用 Domain 编号区分不同的 PCI 地址域，具体编号和划分由平台硬件、ACPI 或 Device Tree 等固件描述以及内核配置决定。

例如，某ARM SoC 集成了两个独立的 PCIe Root Complex，Linux 可能将它们分别管理为 Domain 0000 和 Domain 0001：

ARM SoC

|

+---\--+-----+

| |

PCIe RC 0 PCIe RC 1

| |

Domain 0000 Domain 0001

| |

NVMe SSD FPGA

0000:01:00.0 0001:01:00.0

两台设备具有相同的BDF 01:00.0，但属于不同Domain，因此可以被 Linux 准确区分。

需要注意，**多个Root Port 或多个 CPU 并不必然对应多个 Domain**，实际划分取决于平台设计。

**一个物理PCIe 设备也可以包含多个 Function。**

例如，一块双端口PCIe 网卡可能将两个网络端口分别实现为独立的 PCI Function：

0000:01:00.0 Ethernet controller: Port 0

0000:01:00.1 Ethernet controller: Port 1

这两个Function 具有相同的 Domain、Bus 和 Device 编号，但 Function 编号不同。

每个Function 都具有独立的 PCI 配置空间，可以拥有各自的 BAR 资源，并由 Linux 分别进行驱动匹配和管理。

SR-IOV也是多 Function 的典型应用：设备可以提供 Physical Function（PF）和多个 Virtual Function（VF），每个 VF 都作为独立的 PCI 功能参与枚举和驱动绑定，其创建和资源配置由 PF 驱动及 PCI 子系统协调管理。

因此，**PCI设备地址标识的是一个PCI Function，而不一定是一块独立的物理 PCIe 设备。**

**另外，BDF 并不是设备永久不变的硬件属性。**

PCI 总线编号与系统拓扑、桥的 Bus Number 配置以及枚举结果有关，热插拔、拓扑调整或固件配置变化都可能使同一设备获得不同的 BDF。

在驱动开发中，PCI设备地址主要用于定位设备、查看资源和关联内核日志；驱动通常通过Vendor ID、Device ID 等信息进行匹配，而不是依赖固定的 BDF。

  

#### **（4）查看 PCIe 拓扑**

执行：

lspci -t

可以查看PCIe 设备的树形层级关系。

如果希望在树形拓扑中显示更多设备信息，可以执行：

lspci -tv

例如，一个简化的PCIe 系统可能具有如下拓扑：

Root Complex

|

Root Port

|

PCIe Switch

/ \\

/ \\

FPGA NVMe

在实际lspci -t输出中，类似+-\[01\]的标记表示对应分支中的PCI Bus 编号，可以与设备 BDF 中的 Bus 字段结合分析。

通过拓扑信息，可以确定设备所在的总线层级、上游Root Port 以及可能经过的 PCIe Switch。

例如，当某块FPGA 板卡无法枚举，或者链路状态异常时，可以先确认设备挂在哪个上游端口下，再检查相应 Root Port 或 Switch 的状态。

  

#### **（5）查看设备资源和驱动绑定状态**

查看指定设备的详细信息：

lspci -vv -s 0000:01:00.0

其中，\-vv表示显示更详细的信息，\-s用于指定目标设备。

建议重点关注：

| **信息** | **与PCIe 驱动开发的关系** |
| --- | --- |
| Region 0–5 | BAR 资源类型、地址和空间大小 |
| Command | Memory Space、Bus Master 等使能状态 |
| LnkCap / LnkSta | 链路支持能力及当前速率、宽度 |
| MSI / MSI-X | 设备中断能力与相关状态 |
| AER | PCIe 错误报告能力及状态 |

例如，LnkCap表示设备或端口支持的链路能力，LnkSta表示当前协商得到的链路状态。

如果LnkSta显示Width x1，而硬件设计预期链路工作在x4，就需要结合设备、插槽及上游端口的能力进一步判断是否发生了链路降宽。不能仅凭某一端的LnkCap就认定存在故障。

另外，Command 寄存器中的 Bus Master Enable 是设备正常发起 DMA 所需的重要条件，但该位已使能并不代表 DMA Engine 已经正确配置。

**查看驱动绑定状态：**

lspci -nnk -s 0000:01:00.0

重点关注：

Kernel driver in use:

Kernel modules:

其中：

Kernel driver in use：当前绑定到该PCI 功能的驱动。

Kernel modules：系统识别出的相关候选内核模块，不代表这些模块已经实际绑定。

通过这个命令，可以判断设备是否已经由预期驱动接管。

需要注意，lspci默认只显示设备摘要；BAR、链路和驱动绑定等详细信息，需要使用相应选项。对于配置空间的原始内容，还可以使用 \-x、\-xxx等选项查看，但普通驱动开发通常先分析\-vv的解码结果即可。

  

#### **（6）结合内核日志观察枚举与 probe()**

lspci主要展示Linux 当前识别到的设备及配置状态，而内核日志可以帮助了解设备枚举和驱动初始化过程中发生了什么。

查看PCI 相关日志：

dmesg | grep -i pci

查看指定设备的日志：

dmesg | grep -F '0000:01:00.0'

查看某个驱动的日志，例如驱动名称为my\_pcie：

dmesg | grep -i my\_pcie

如果驱动使用dev\_info()、dev\_err()等接口输出日志，通常可以将相关信息与对应PCI 设备的 Domain 关联起来。

例如：

my\_pcie 0000:01:00.0: BAR0 mapped successfully

my\_pcie 0000:01:00.0: device initialized

通过内核日志，可以进一步确认probe()是否执行、设备初始化是否成功，以及是否存在BAR 资源申请失败、PCIe 错误报告等问题。

  

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/4aa7732f_1795015108860?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxMjEyNDgyNw%3D%3D%26mid%3D2247527997%26idx%3D1%26sn%3D8742e5dc3f1e99f128e4a0a37a686b9a%26chksm%3Df803d6e8da9f98d42680d3ef480fbc93ed15ef5fddd3176ef287ce950441cc9a4857b887eb66%26mpshare%3D1%26scene%3D1%26srcid%3D11185iUDUuzL9641dLBmwE4Q%26sharer_shareinfo%3Db81ecd526b2bf7b649bed24951bdfae3%26sharer_shareinfo_first%3Db81ecd526b2bf7b649bed24951bdfae3%23rd&s=obsidian)