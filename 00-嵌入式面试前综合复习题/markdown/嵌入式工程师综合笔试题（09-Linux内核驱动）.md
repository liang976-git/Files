嵌入式工程师综合笔试题

------Linux内核驱动

1.  Linux内核的五大核心部件是哪些？

<details>
<summary>点击查看答案</summary>

Linux内核的五大核心部件：

1. **进程调度器（Process Scheduler）**：负责管理进程的创建、销毁和切换，按照调度策略（如CFS）分配CPU时间片，决定哪个进程获得CPU资源。

2. **内存管理器（Memory Manager）**：负责管理系统的物理内存和虚拟内存，提供内存分配与回收、页面置换、内存映射等功能。

3. **虚拟文件系统（Virtual File System, VFS）**：为各种文件系统（ext4、NTFS、proc、sysfs等）提供统一的抽象接口，使用户可以通过相同的系统调用访问不同的文件系统。

4. **网络接口（Network Interface）**：负责处理网络协议栈（TCP/IP等）和网络设备驱动，提供网络数据的收发功能。

5. **进程间通信（Inter-Process Communication, IPC）**：提供进程之间交换数据的机制，包括管道、信号量、共享内存、消息队列、Socket等。

</details>

2.  MMU（memory manage unit）内存管理单元的作用是什么？

<details>
<summary>点击查看答案</summary>

MMU（Memory Management Unit）的主要作用：

1. **虚拟地址到物理地址的映射**：将进程使用的虚拟地址转换为实际的物理地址，通过页表（Page Table）实现映射关系。每个进程拥有独立的虚拟地址空间，MMU通过进程的页表基址（如ARM的TTBR寄存器）进行地址翻译。

2. **内存保护**：通过页表中的权限位（读/写/执行/用户态/内核态）实现内存访问保护，防止进程非法访问其他进程或内核的内存空间，当发生非法访问时触发异常（如ARM的Data Abort）。

3. **内存分页管理**：支持按页（通常4KB）管理内存，实现按需分页（Demand Paging）、页面置换（Swap）等虚拟内存机制，使得系统可以使用比实际物理内存更大的地址空间。

4. **Cache和TLB管理**：MMU内部包含TLB（Translation Lookaside Buffer）用于缓存页表项，加速地址翻译过程；同时参与Cache的管理。

5. **支持共享内存**：通过将不同进程的虚拟地址映射到同一物理地址区域，实现进程间共享内存通信。

在嵌入式系统中，开启MMU后才能使用虚拟内存机制，这也是Linux内核运行的前提条件之一。

</details>

3.  ARM CPU工作模式有哪些？特权模式有哪些？异常模式有哪些？

<details>
<summary>点击查看答案</summary>

ARM CPU共有7种工作模式：

| 模式 | 缩写 | 特权/用户 | 说明 |
|------|------|-----------|------|
| 用户模式（User） | USR | 用户模式 | 正常程序执行模式，权限最低 |
| 系统模式（System） | SYS | 特权模式 | 与User模式使用相同的寄存器，但拥有特权权限 |
| 快速中断模式（FIQ） | FIQ | 特权模式 | 处理快速中断，有独立的r8-r12寄存器 |
| 中断模式（IRQ） | IRQ | 特权模式 | 处理普通中断 |
| 管理模式（Supervisor） | SVC | 特权模式 | 操作系统保护模式，复位和SWI指令进入此模式 |
| 中止模式（Abort） | ABT | 特权模式 | 处理存储器异常（如页错误、地址异常） |
| 未定义模式（Undef） | UND | 特权模式 | 处理未定义指令异常 |

**特权模式**（除User外的所有模式）：System、FIQ、IRQ、Supervisor、Abort、Undef。特权模式可以访问系统资源和修改CPSR。

**异常模式**（响应异常自动进入的模式）：FIQ、IRQ、Supervisor、Abort、Undef。当特定异常发生时，CPU自动切换到对应异常模式。

</details>

4.  ARM CPU模式切换需要注意哪些问题？（PC、CPSR）

<details>
<summary>点击查看答案</summary>

ARM CPU模式切换时需要注意：

1. **CPSR（当前程序状态寄存器）保存与恢复**：
   - 模式切换时，硬件自动将CPSR保存到对应模式的SPSR（Saved Program Status Register）中。
   - 从异常/中断返回时，需要手动将SPSR恢复到CPSR（如使用`MOVS PC, LR`或`SUBS PC, LR, #4`）。
   - CPSR包含：条件标志位（N/Z/C/V）、中断禁止位（I/F）、Thumb状态位（T）、ARM工作模式位（M[4:0]）。

2. **PC（程序计数器/R15）的保存**：
   - 进入异常模式时，硬件自动将返回地址保存到对应模式的LR（Link Register, R14）中。
   - 不同异常类型的返回地址不同：
     - IRQ: LR_irq = PC + 4（下条指令地址+4）
     - FIQ: LR_fiq = PC + 4
     - SWI/Undef: LR_svc/LR_und = PC + 4（导致异常的下条指令）
     - Abort: LR_abt = PC + 4（实际为PC+8，需调整）

3. **寄存器独立性**：每种模式都有独立的SP（R13）和LR（R14），切换模式后使用的是该模式的私有寄存器，需要保证栈指针的正确初始化。

4. **原子性**：模式切换是原子操作，CPSR的模式位被修改的同时PC也被跳转，中间不会被打断。

5. **返回地址修正**：不同异常类型返回时，LR中的值可能需要减去不同的偏移量（0或4）才能正确返回到引发异常的下一条指令。

</details>

5.  简述内核裁剪的基本流程？

<details>
<summary>点击查看答案</summary>

内核裁剪的基本流程：

1. **配置内核选项**：使用配置工具选择需要的内核功能，常用方法：
   - `make menuconfig`：基于ncurses的终端菜单配置界面（最常用）
   - `make xconfig`：基于Qt的图形化配置界面
   - `make nconfig`：基于newt的终端配置界面
   - `make defconfig`：使用架构默认配置

2. **配置过程中的关键选项**：
   - **Processor type and features**：选择CPU型号、型号特性
   - **Device Drivers**：选择需要的设备驱动（网卡、USB、串口、GPIO等）
   - **File systems**：选择支持的文件系统（ext4、NFS、FAT等）
   - **Networking support**：网络协议支持
   - **Kernel hacking**：调试选项

3. **配置文件**：配置完成后生成`.config`文件，同时Kconfig会生成`include/config/auto.conf`供Makefile使用。每个内核子目录下的`Kconfig`文件定义了该目录的配置选项。

4. **编译内核**：
   - `make` 或 `make zImage`：编译内核镜像
   - `make modules`：编译所有选中的模块
   - `make dtbs`：编译设备树（ARM平台）

5. **安装内核**：
   - `make modules_install`：安装模块到`/lib/modules/`
   - `make install`：安装内核镜像和相关文件

6. **裁剪原则**：移除不需要的驱动、协议和功能，减小内核体积，加快启动速度，降低内存占用。对于嵌入式系统尤其重要。

</details>

6.  内核和模块的区别和联系是什么？

<details>
<summary>点击查看答案</summary>

**区别：**

| 特性 | 内核（Built-in） | 模块（Module） |
|------|-------------------|----------------|
| 编译方式 | 编译进内核镜像（vmlinuz） | 编译为独立的.ko文件 |
| 加载时机 | 系统启动时随内核一起加载 | 运行时动态加载/卸载 |
| 内核大小 | 增大内核镜像体积 | 不影响内核镜像大小 |
| 内存占用 | 启动时即占用内存 | 不加载时不占用内存 |
| 卸载 | 不能卸载 | 可以动态卸载（rmmod） |
| 启动速度 | 功能越多启动越慢 | 按需加载，不影响启动速度 |

**联系：**

1. **代码层面相同**：模块代码和内核built-in代码使用相同的内核API和数据结构。
2. **编译系统统一**：模块和内核都通过Kconfig/Makefile编译系统构建，模块编译依赖内核源码树。
3. **运行时等价**：模块加载后与内核built-in代码在执行层面完全等价，享有相同的权限和访问能力。
4. **依赖关系**：模块可以依赖内核中已有的符号（函数、变量），通过`EXPORT_SYMBOL`导出。
5. **宏支持**：通过`module_init()`和`module_exit()`宏声明模块的初始化和退出函数；内核built-in代码则使用`__initcall`系列宏。
6. **条件编译**：内核头文件通过`CONFIG_XXX`宏区分模块和built-in代码路径。

</details>

7.  内核裁剪中：make，make zImage，make modules，make clean， Kconfig，
    Makefile， make menuconfig各自的作业是什么？哪些有联系？

<details>
<summary>点击查看答案</summary>

各命令/文件的作用：

| 命令/文件 | 作用 |
|-----------|------|
| `make` | 根据当前`.config`配置编译整个内核（包括内核镜像和所有选中的模块） |
| `make zImage` | 只编译内核镜像，生成压缩的zImage（x86平台常用，ARM也支持） |
| `make modules` | 只编译所有在`.config`中选为`[M]`的模块，生成.ko文件 |
| `make clean` | 清除编译生成的目标文件（.o等），但保留配置文件和核心文件 |
| `make mrproper` | 彻底清理，删除所有编译产物包括.config（比make clean更彻底） |
| `Kconfig` | 每个子目录下的配置描述文件，定义该目录下的配置选项、依赖关系、帮助信息 |
| `Makefile` | 每个子目录下的编译规则文件，根据CONFIG_XXX决定编译哪些源文件（obj-y为built-in，obj-m为模块） |
| `make menuconfig` | 启动基于ncurses的菜单配置界面，读取Kconfig文件，生成/修改.config配置文件 |

**联系关系：**

```
Kconfig → make menuconfig → .config → Makefile → make/make zImage/make modules
```

- `Kconfig`文件定义了配置选项 → `make menuconfig`读取Kconfig生成配置界面 → 用户配置后生成`.config`文件
- `Makefile`读取`.config`中的`CONFIG_XXX`变量 → 决定每个目录下编译哪些文件（built-in或module）
- `make`、`make zImage`、`make modules`都是执行Makefile中的编译规则
- `make clean`清理Makefile生成的编译产物

</details>

8.  uboot，kernel，nfs分别是什么？各自的作用是什么？

<details>
<summary>点击查看答案</summary>

**U-Boot（Universal Boot Loader）：**
- **作用**：嵌入式系统中的引导加载程序，是系统上电后执行的第一段程序。
- **功能**：
  - 初始化硬件（时钟、DDR、串口等基本硬件）
  - 从存储介质（Flash/SD/eMMC）加载内核镜像到内存
  - 设置内核启动参数（bootargs），将控制权交给内核
  - 支持网络引导（TFTP下载内核）
  - 提供命令行交互界面，支持环境变量管理
- **位置**：运行在SPL/BL2之后，内核之前

**Linux Kernel：**
- **作用**：操作系统的核心，管理系统的硬件资源和软件资源。
- **功能**：
  - 进程管理、内存管理、文件系统管理、设备驱动管理
  - 提供系统调用接口给用户空间程序
  - 管理中断、定时器、DMA等硬件资源
  - 实现网络协议栈、进程间通信等核心服务

**NFS（Network File System）：**
- **作用**：网络文件系统，允许通过网络将远程主机的目录挂载到本地。
- **在嵌入式开发中的作用**：
  - **根文件系统远程挂载**：开发阶段通过NFS挂载根文件系统，避免每次修改程序都要烧写Flash
  - **内核NFS引导**：内核启动后通过NFS挂载rootfs，加速开发调试
  - **共享文件**：主机和目标板之间共享文件
- **典型启动流程**：U-Boot → 加载内核到内存 → 设置bootargs指定nfs root → 内核启动后通过网络挂载NFS根文件系统

</details>

9.  链接地址，装载地址，运行地址各自是什么？

<details>
<summary>点击查看答案</summary>

**链接地址（Link Address）：**
- 在编译链接阶段由链接脚本（.ld文件）指定的虚拟地址。
- 编译器根据链接地址生成代码中的绝对地址引用（如函数调用、全局变量访问）。
- 例如：U-Boot链接地址通常为`0x87800000`，内核链接地址通常为`0x80008000`。

**装载地址（Load Address）：**
- 程序被加载到内存中的实际物理地址/虚拟地址。
- 由Bootloader在加载阶段将程序从存储介质搬移到内存的起始地址。
- 装载地址可以与链接地址不同（位置无关代码/PIC或位置有关代码需要重定位）。

**运行地址（Run Address）：**
- 程序实际执行时PC所指向的地址，即代码真正在CPU上运行时所处的地址。
- 对于位置有关代码（非PIC），运行地址必须等于链接地址，否则会出错。
- 对于位置无关代码（PIC），运行地址可以与链接地址不同。

**三者关系：**
- **理想情况**：链接地址 = 装载地址 = 运行地址，程序无需重定位即可正确运行。
- **需要重定位的情况**：当装载地址 ≠ 链接地址时，程序运行前需要进行代码重定位（将代码从装载地址拷贝到链接地址处执行），或者使用位置无关代码。
- **常见做法**：Bootloader中的重定位代码将自身从Flash（低地址）拷贝到DDR（链接地址）处执行；内核解压后从解压地址重定位到链接地址运行。

</details>

10. Linux内核编译中：Kconfig和Makefile各自的作用是什么？

<details>
<summary>点击查看答案</summary>

**Kconfig的作用：**
- 定义内核配置选项：每个子目录下的`Kconfig`文件描述该目录可配置的选项。
- 支持多种配置类型：`bool`（Y/N）、`tristate`（Y/M/N，支持模块）、`int`、`hex`、`string`。
- 定义依赖关系：通过`depends on`、`select`、`imply`等关键字定义选项间的依赖。
- 提供帮助信息：`help`字段为用户提供选项说明。
- 被`make menuconfig`等配置工具读取，生成配置界面。
- 配置结果写入`.config`文件，同时生成`include/config/auto.conf`。

**Makefile的作用：**
- 定义编译规则：根据`.config`中的`CONFIG_XXX`变量决定编译哪些源文件。
- 核心变量：
  - `obj-y += xxx.o`：将xxx.c编译进内核（built-in）
  - `obj-m += xxx.o`：将xxx.c编译为可加载模块（.ko）
  - `obj-$(CONFIG_XXX) += xxx.o`：根据配置动态决定编译方式
- 支持条件编译、多文件模块编译等高级用法。
- 被`make`命令读取，驱动实际的编译过程。

**两者关系：**
- Kconfig定义"可配置什么"，Makefile定义"如何编译"。
- Kconfig中的配置名（如`CONFIG_HELLO_MODULE`）直接对应Makefile中的条件变量。
- 配置工具读取Kconfig → 生成.config → Makefile根据.config决定编译行为。

</details>

11. Linux内核模块是什么？模块和Linux内核的关系有哪些？

<details>
<summary>点击查看答案</summary>

**内核模块的定义：**
Linux内核模块是一种可以在运行时动态加载到内核中、或者从内核中卸载的代码片段。模块以`.ko`（Kernel Object）文件形式存在，本质上是经过特殊编译的目标文件。

**模块与内核的关系：**

1. **代码执行层面**：模块加载后，其代码和数据直接在内核空间运行，与built-in代码无异，拥有内核的所有权限。

2. **符号依赖**：模块可以使用内核导出的符号（函数和全局变量），通过`EXPORT_SYMBOL`或`EXPORT_SYMBOL_GPL`导出。模块也可以导出自己的符号供其他模块使用。

3. **版本验证**：加载模块时，内核会校验模块的版本信息（vermagic），确保与当前运行内核版本匹配，避免不兼容导致的内核崩溃。

4. **初始化与清理**：模块必须定义`module_init()`注册的初始化函数（加载时调用）和`module_exit()`注册的清理函数（卸载时调用）。如果模块是built-in，则只有init函数没有exit函数。

5. **生命周期管理**：模块有引用计数（`try_module_get`/`module_put`），正在被使用的模块不能被卸载。

6. **编译依赖**：模块编译依赖内核源码树和配置（需要完整的内核源码和.config）。

7. **应用场景**：设备驱动、文件系统、网络协议等都可以编译为模块，实现按需加载，减小内核体积。

</details>

12. Linux内核有哪几种内核锁？Linux内核的同步机制是什么？

<details>
<summary>点击查看答案</summary>

**Linux内核锁机制：**

1. **原子操作（Atomic Operations）**：`atomic_t`类型，提供原子的加减、比较操作，用于简单的计数器保护。

2. **自旋锁（Spinlock）**：`spinlock_t`，忙等待锁，获取不到锁时循环自旋。适用于短临界区和中断上下文。
   - `spin_lock()` / `spin_unlock()`：基本自旋锁
   - `spin_lock_irqsave()` / `spin_unlock_irqrestore()`：禁止中断的自旋锁
   - `spin_lock_bh()` / `spin_unlock_bh()`：禁止软中断的自旋锁

3. **读写锁（RW Lock）**：`rwlock_t`，允许多个读者并发访问，但写者独占。适用于读多写少场景。

4. **信号量（Semaphore）**：`struct semaphore`，可以休眠的锁，获取不到时睡眠等待。适用于较长临界区。
   - `down()` / `down_interruptible()` / `down_trylock()`
   - `up()`

5. **互斥体（Mutex）**：`struct mutex`，类似信号量但更高效，支持优先级继承。适用于进程上下文的互斥访问。

6. **完成量（Completion）**：`struct completion`，用于一个线程等待另一个线程完成特定操作。

7. **RCU（Read-Copy-Update）**：读拷贝更新，无锁读，写者拷贝后替换。适用于读远多于写的场景（如路由表）。

8. **顺序锁（Seqlock）**：读带版本号，写更新版本号，读失败重试。适用于读者不阻塞写者的场景。

**Linux内核同步机制总结：**

| 同步机制 | 适用场景 | 是否可休眠 |
|----------|----------|------------|
| 原子操作 | 简单计数器 | 否 |
| 自旋锁 | 短临界区、中断上下文 | 否（忙等） |
| 读写锁 | 读多写少 | 否 |
| 信号量 | 长临界区、进程上下文 | 是 |
| 互斥体 | 进程上下文互斥 | 是 |
| 完成量 | 等待事件完成 | 是 |
| RCU | 读远多于写 | 否（读） |

</details>

13. Linux内核怎样申请大块内核内存？

<details>
<summary>点击查看答案</summary>

Linux内核申请大块内存的方法：

1. **`vmalloc()`**：
   - 申请虚拟地址连续但物理地址不一定连续的大块内存。
   - 适用于需要较大内存但对物理连续性没有要求的场景。
   - 由于需要建立页表映射，性能略低于kmalloc。

2. **`kmalloc()`**：
   - 申请物理地址连续的内存，适用于DMA等需要物理连续的场景。
   - 最大通常为`2^MAX_ORDER`页（一般4MB/8MB，取决于配置）。
   - 较大内存申请可能失败。

3. **`__get_free_pages()`**：
   - 底层页面分配函数，直接分配物理页面。
   - `__get_free_pages(gfp_mask, order)`分配2^order个连续物理页面。

4. **`alloc_pages()`**：
   - 返回`struct page *`指针，是最底层的物理页面分配函数。
   - 需要配合`page_address()`或`kmap()`使用。

5. **`dma_alloc_coherent()`**：
   - 专用于DMA的内存分配，物理连续且CPU和DMA设备可同时访问（一致性内存）。

6. **CMA（Contiguous Memory Allocator）**：
   - 连续内存分配器，用于分配大块物理连续内存。

**选择原则**：
- 小内存（<128KB）且需要物理连续：`kmalloc()`
- 大内存且不需物理连续：`vmalloc()`
- DMA使用：`dma_alloc_coherent()`
- 超大内存：考虑CMA或用户空间mmap

</details>

14. Linux内核中如何通过双链表管理进程？（container_of、task_struct）

<details>
<summary>点击查看答案</summary>

Linux内核通过双向链表（`list_head`）组织所有进程的`task_struct`结构体：

**核心数据结构：**

```c
struct list_head {
    struct list_head *next, *prev;
};

struct task_struct {
    struct list_head tasks;      // 所有进程的链表节点
    struct list_head sibling;    // 兄弟进程链表
    struct list_head children;   // 子进程链表
    struct task_struct *group_leader;
    // ...
};
```

**全局进程链表：**
- `init_task`是0号进程（idle进程），是链表头。
- 所有进程通过`task_struct.tasks`成员串联成一个双向循环链表。
- 遍历起点：`for_each_process(task)` 或手动从`init_task.tasks`开始遍历。

**container_of宏的作用：**

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

通过链表节点指针反推出包含该节点的结构体指针。

**遍历进程示例：**

```c
struct task_struct *task;
for_each_process(task) {
    printk("pid: %d, comm: %s\n", task->pid, task->comm);
}
```

**其他进程组织方式：**
- `task_struct.children`：子进程链表。
- `task_struct.sibling`：兄弟进程链表。
- PID哈希表：通过PID快速查找进程。

</details>

15. Linux中进程切换的方式有哪几种？

<details>
<summary>点击查看答案</summary>

Linux中进程切换的方式：

1. **时间片用完（时钟中断触发调度）**：定时器中断触发`scheduler_tick()`，递减时间片计数器，耗尽时设置`TIF_NEED_RESCHED`标志。

2. **主动让出CPU**：进程调用`sched_yield()`主动放弃CPU。

3. **等待I/O或资源（阻塞切换）**：进程等待I/O完成、获取信号量/互斥体失败等，调用`schedule()`进入睡眠。

4. **进程创建/退出**：`fork()`后可能调度新进程；`exit()`时调用`schedule()`切换。

5. **中断唤醒高优先级进程**：中断处理中唤醒高优先级进程，设置`TIF_NEED_RESCHED`。

6. **显式调度器调用**：通过`sched_setscheduler()`等系统调用改变调度策略后触发。

**核心调度函数**：`schedule()`是所有进程切换的统一入口，完成`switch_mm()`（切换地址空间）和`switch_to()`（切换寄存器上下文）。

</details>

16. Linux的内核空间和用户空间是如何划分的（以32位系统为例）？

<details>
<summary>点击查看答案</summary>

32位Linux系统的内存划分（以ARM为例）：

```
0x00000000 ┌──────────────────┐
           │   用户空间        │  (3GB)
           │   0 ~ 3GB        │
           │  代码段/数据段/堆 │  ← 向上增长
           │        ↓         │
           │        ↑         │
           │     栈空间       │  ← 向下增长
0xC0000000 ├──────────────────┤
           │   内核空间        │  (1GB)
           │   3GB ~ 4GB      │
           │  直接映射区       │  物理内存直接映射
           │  vmalloc区       │
           │  固定映射区       │
           │  高端内存区       │
0xFFFFFFFF └──────────────────┘
```

**用户空间（0 ~ 3GB）：**
- 每个进程独立的虚拟地址空间，通过各自的页表映射到不同的物理内存。
- 包含：代码段、数据段、BSS段、堆、栈、共享库、mmap区域。
- 进程间互相隔离，不能直接访问对方内存。

**内核空间（3GB ~ 4GB）：**
- 所有进程共享同一份内核地址空间。
- **直接映射区**：物理内存的前896MB直接映射到内核虚拟地址。
- **vmalloc区**：用于vmalloc()分配的虚拟连续内存。
- **固定映射区**：固定虚拟地址映射。
- **高端内存临时映射区**：用于临时映射高端物理内存页。

</details>

17. Linux软中断和工作队列的作用是什么？

<details>
<summary>点击查看答案</summary>

**软中断（Softirq）：**
- **作用**：用于延迟执行耗时的中断下半部处理，运行在中断上下文。
- **特点**：编译时静态定义；同一类型的软中断可以在多个CPU上并发执行；不可睡眠。
- **常见类型**：`HI_SOFTIRQ`、`TIMER_SOFTIRQ`、`NET_TX_SOFTIRQ`、`NET_RX_SOFTIRQ`、`TASKLET_SOFTIRQ`。

**工作队列（Workqueue）：**
- **作用**：将延迟处理的工作推迟到进程上下文中执行，可以睡眠。
- **特点**：运行在进程上下文（内核线程），可以调用可能睡眠的函数；支持延迟执行。
- **使用方式**：`DECLARE_WORK()`、`INIT_WORK()`、`schedule_work()`。

**对比总结：**

| 特性 | 软中断 | 工作队列 |
|------|--------|----------|
| 执行上下文 | 中断上下文 | 进程上下文 |
| 可否睡眠 | 不可 | 可以 |
| 并发性 | 同类型可多CPU并发 | 默认串行 |
| 实时性 | 较高 | 较低 |
| 适用场景 | 网络、定时器 | 需要睡眠的延迟处理 |

</details>

18. Linux内核内存映射原理及使用的函数？

<details>
<summary>点击查看答案</summary>

**内存映射原理：**

Linux内核的内存映射是将物理地址映射到虚拟地址空间的过程，通过页表机制实现。

**关键函数：**

```c
// 用户空间
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
int munmap(void *addr, size_t length);

// 内核空间 - 给用户空间映射
int remap_pfn_range(struct vm_area_struct *vma, unsigned long addr,
                    unsigned long pfn, unsigned long size, pgprot_t prot);

// 内核空间 - 映射物理地址到内核虚拟地址
void __iomem *ioremap(phys_addr_t phys_addr, size_t size);
void *kmap(struct page *page);
```

**驱动中mmap实现流程：**
1. 在`file_operations`中实现`.mmap`函数。
2. 在mmap函数中调用`remap_pfn_range()`将设备的物理地址/页面映射到用户空间的VMA。
3. 用户空间通过`mmap()`返回的指针直接访问设备内存。

</details>

19. 什么是独立编址和统一编址？什么是地址总线和数据总线？

<details>
<summary>点击查看答案</summary>

**独立编址（I/O Mapped I/O）：**
- I/O设备和内存使用独立的地址空间，CPU通过不同的指令访问内存和I/O端口。
- x86架构使用此方式，有专门的I/O指令（IN/OUT）。

**统一编址（Memory Mapped I/O, MMIO）：**
- I/O设备和内存使用同一地址空间，CPU通过相同的内存访问指令访问。
- ARM、MIPS等RISC架构使用此方式。
- 设备寄存器被映射到物理地址空间的特定范围。

**地址总线（Address Bus）：**
- CPU发出的用于指定要访问的内存单元或I/O端口地址的信号线。
- **单向**：由CPU驱动，指向目标设备。
- 位数决定CPU可寻址的空间大小。

**数据总线（Data Bus）：**
- CPU与内存/外设之间传输数据的信号线。
- **双向**：CPU可以读取数据也可以写入数据。
- 位数决定一次能传输的数据宽度。

| 特性 | 独立编址 | 统一编址 |
|------|----------|----------|
| 地址空间 | 独立 | 统一 |
| 访问指令 | 专用I/O指令 | 通用内存访问指令 |
| 架构 | x86 | ARM、MIPS |

</details>

20. 驱动中设备分那三个大类？字符设备中为什么要分类？

<details>
<summary>点击查看答案</summary>

**Linux设备的三大分类：**

1. **字符设备（Character Device）**：以字节流方式顺序访问的设备，如串口、GPIO、I2C/SPI设备。

2. **块设备（Block Device）**：以固定大小的数据块为单位访问，支持随机读写，如硬盘、SD卡。

3. **网络设备（Network Device）**：以网络数据包为单位收发数据的设备，如网卡。

**字符设备分类的原因：**
1. 功能区分：不同字符设备的控制方式差异大。
2. 接口标准化：为同类设备提供统一驱动框架。
3. 子系统管理：内核按功能划分（input子系统、RTC子系统等）。
4. misc设备的出现：简单字符设备共用一个设备号范围，简化管理。

</details>

21. 字符设备驱动程序的关键数据结构是哪些？

<details>
<summary>点击查看答案</summary>

**三大关键数据结构：**

**1. `struct file_operations`（文件操作集）：** 定义了用户空间对设备执行的操作（open/read/write/ioctl/close等）。

**2. `struct file`（文件结构体）：** 代表一个打开的文件实例，包含f_op（指向file_operations）、f_flags、f_pos、private_data等。

**3. `struct inode`（索引节点）：** 代表文件系统中的文件/设备节点，包含i_rdev（设备号）和i_cdev（指向cdev）。

**补充 - `struct cdev`：** 内核中代表一个字符设备实例，将设备号与file_operations关联。

</details>

22. 实现字符设备驱动的流程

<details>
<summary>点击查看答案</summary>

字符设备驱动的实现流程：

1. **定义并实现file_operations结构体**：声明open/read/write/ioctl/release等回调函数。

2. **实现各操作函数**：在回调函数中实现具体逻辑，使用`copy_to_user()`/`copy_from_user()`在内核与用户空间传输数据。

3. **模块初始化函数中注册字符设备**：
   - `alloc_chrdev_region()`分配设备号
   - `cdev_init()`初始化cdev
   - `cdev_add()`添加到系统
   - `class_create()`创建设备类
   - `device_create()`创建设备节点

4. **模块退出函数中注销设备**：`device_destroy()` → `class_destroy()` → `cdev_del()` → `unregister_chrdev_region()`

5. **注册模块入口/出口**：`module_init()`和`module_exit()`

</details>

23. 写出注册一个misc类设备的基本流程？

<details>
<summary>点击查看答案</summary>

注册misc设备的基本流程：

1. **定义misc_device结构体**：设置`.minor = MISC_DYNAMIC_MINOR`、`.name`、`.fops`、`.mode`。

2. **实现file_operations回调函数**。

3. **模块初始化函数中调用`misc_register(&my_misc_device)`**。

4. **模块退出函数中调用`misc_deregister(&my_misc_device)`**。

5. **注册`module_init()`和`module_exit()`**。

misc设备的优势：主设备号固定为10，无需手动申请；`misc_register()`自动完成cdev注册和设备节点创建；适合简单字符设备。

</details>

24. 设备分类的优点是什么？缺点是什么？

<details>
<summary>点击查看答案</summary>

**优点：**
1. 统一接口，降低开发复杂度。
2. 模块化管理，方便内核裁剪。
3. 代码复用，减少冗余。
4. 设备节点组织清晰（/sys/class/）。
5. 支持热插拔。
6. 支持总线匹配机制。

**缺点：**
1. 分类边界模糊。
2. 框架复杂度高。
3. 性能开销（多层抽象）。
4. 过度抽象增加特殊设备开发难度。
5. 版本兼容性问题。
6. 调试困难。

</details>

25. 什么是总线控制器驱动、总线设备驱动、固件驱动？三者的关系

<details>
<summary>点击查看答案</summary>

**总线控制器驱动**：管理总线硬件控制器本身，如I2C控制器驱动、SPI控制器驱动。

**总线设备驱动**：挂载在总线上的具体设备驱动，如I2C传感器驱动。

**固件驱动**：负责加载和管理设备固件的驱动，使用`request_firmware()`API。

**关系**：总线控制器驱动是底层基础 → 总线设备驱动通过控制器接口与设备通信 → 固件驱动在初始化时向设备加载固件。

</details>

26. USB总线数据传输方式有哪四种？分别用在什么场合？

<details>
<summary>点击查看答案</summary>

1. **控制传输（Control Transfer）**：可靠传输，使用端点0，用于设备枚举和标准请求。

2. **批量传输（Bulk Transfer）**：大数据量可靠传输，不保证带宽，用于存储设备、打印机。

3. **中断传输（Interrupt Transfer）**：周期性低延迟小数据传输，用于键盘、鼠标。

4. **等时传输（Isochronous Transfer）**：保证带宽但不保证可靠性，用于音视频设备。

</details>

27. Platform总线是什么？作用是什么？

<details>
<summary>点击查看答案</summary>

Platform总线是Linux内核中的虚拟总线，用于管理不具有自枚举能力的设备（SoC内部外设）。

**作用：**
1. 设备-驱动匹配（通过compatible属性等）
2. 资源管理（中断号、IO内存等）
3. 设备生命周期管理（probe/remove）
4. 解耦设备和驱动
5. 支持设备树

</details>

28. 平台驱动、平台设备、平台总线三者关系？

<details>
<summary>点击查看答案</summary>

**平台总线**维护设备和驱动两个链表，当新设备或驱动注册时遍历对方链表进行匹配。

**平台设备（platform_device）**描述硬件设备的资源信息（中断号、IO内存等）。

**平台驱动（platform_driver）**实现设备的具体驱动逻辑，提供probe/remove回调。

匹配成功后调用`platform_driver.probe(platform_device)`。

</details>

29. Platform驱动中两个结构体platform_device和platform_driver，两者区别是什么？

<details>
<summary>点击查看答案</summary>

| 特性 | platform_device | platform_driver |
|------|-----------------|-----------------|
| 含义 | 描述硬件设备信息 | 实现设备驱动逻辑 |
| 包含内容 | 设备名称、硬件资源 | 匹配表、probe/remove回调 |
| 来源 | 设备树解析或C代码静态定义 | 驱动开发者编写 |
| 数量关系 | 一个设备对应一个 | 一个驱动可匹配多个设备 |

platform_device是"硬件"的抽象，platform_driver是"软件"的抽象，两者通过平台总线匹配机制关联。

</details>

30. probe 函数执行时机与作用？

<details>
<summary>点击查看答案</summary>

**执行时机：** platform_device和platform_driver通过总线匹配成功后，内核自动调用probe()。

**作用：**
1. 获取硬件资源（IO内存、中断号等）
2. 映射设备寄存器（ioremap）
3. 初始化硬件
4. 申请中断
5. 注册字符设备（cdev、class、device）
6. 保存私有数据（platform_set_drvdata）

probe函数是驱动的核心初始化函数。

</details>

31. 什么是设备树，设备树的作用是什么？

<details>
<summary>点击查看答案</summary>

**设备树（Device Tree）**是一种描述硬件信息的树形数据结构，以.dts编写，编译为.dtb，由Bootloader传递给内核。

**作用：**
1. 分离硬件描述与驱动代码
2. 减小内核体积
3. 支持运行时硬件描述变更（overlay）
4. 替代大量板级代码
5. 便于维护
6. 支持ACPI等标准的扩展

</details>

32. 设备树常用节点 / 属性？驱动中如何解析设备树节点属性？

<details>
<summary>点击查看答案</summary>

**常用属性：** `compatible`、`reg`、`interrupts`、`clocks`、`status`、`#address-cells`/`#size-cells`、`ranges`、`phandle`。

**解析API：**
```c
of_property_read_string(np, "compatible", &str);  // 读取字符串
of_address_to_resource(np, 0, &res);              // 读取reg
of_irq_get(np, 0);                                // 读取中断
of_get_named_gpio(np, "led-gpio", 0);             // 读取GPIO
of_property_read_u32(np, "timeout", &val);        // 读取整数
of_property_read_bool(np, "flag");                // 读取布尔
for_each_child_of_node(np, child) {}              // 遍历子节点
```

</details>

33. 模块加载、卸载、查看相关命令？

<details>
<summary>点击查看答案</summary>

```bash
insmod <module.ko>        # 加载模块（不处理依赖）
modprobe <module_name>    # 加载模块（自动处理依赖）
rmmod <module_name>       # 卸载模块
modprobe -r <module_name> # 卸载模块（自动处理依赖）
lsmod                     # 列出已加载模块
modinfo <module_name>     # 显示模块信息
cat /proc/modules         # 列出已加载模块
depmod -a                 # 生成模块依赖信息
```

`insmod`与`modprobe`区别：`insmod`直接加载指定.ko文件，不处理依赖；`modprobe`根据modules.dep自动加载依赖模块。

</details>

34. module_init 和 module_exit 执行时机？

<details>
<summary>点击查看答案</summary>

**module_init：**
- **内核built-in编译时**：注册到`.initcall.init`段，内核启动时在`do_initcalls()`中按优先级调用（默认level=6）。
- **模块加载时**：insmod/modprobe加载模块时调用模块的init函数。

**module_exit：**
- **内核built-in编译时**：被忽略（内核不可卸载）。
- **模块卸载时**：rmmod/modprobe -r卸载模块时调用模块的exit函数。

init函数返回0表示成功，非0表示失败（模块不会被加载）。exit函数负责释放资源。

</details>

35. 模块符号导出 EXPORT_SYMBOL 与EXPORT_SYMBOL_GPL作用与区别？

<details>
<summary>点击查看答案</summary>

两者都用于将内核函数/变量导出为公共符号供其他模块使用。

**区别：**

| 特性 | EXPORT_SYMBOL | EXPORT_SYMBOL_GPL |
|------|---------------|-------------------|
| 许可证要求 | 无限制 | 仅GPL/兼容许可证模块 |
| 使用范围 | 所有已加载模块 | 仅GPL模块 |

`EXPORT_SYMBOL_GPL`确保只有遵守GPL的模块才能使用特定内核接口，是内核社区推荐的做法。

</details>

36. 主次设备号作用？如何分配？register_chrdev与alloc_chrdev_region的区别?

<details>
<summary>点击查看答案</summary>

**设备号作用：** 主设备号标识设备类型（驱动），次设备号标识同类型中的具体设备实例。

**分配方法：**
- 静态：`register_chrdev_region()`
- 动态：`alloc_chrdev_region()`

**区别：**

| 特性 | register_chrdev | alloc_chrdev_region |
|------|-----------------|---------------------|
| 主设备号 | 必须指定（静态） | 动态分配 |
| cdev关联 | 自动关联 | 需要手动关联 |
| 灵活性 | 低（占用整个256次设备号） | 高（精确控制） |

推荐使用`alloc_chrdev_region()` + 手动`cdev_init()/cdev_add()`。

</details>

37. 简述 file_operations 常用接口作用？其中ioctl的主要参数及作用？

<details>
<summary>点击查看答案</summary>

**常用接口：**
- `open()`/`release()`：打开/关闭设备
- `read()`/`write()`：读写数据
- `unlocked_ioctl()`：设备控制命令
- `mmap()`：内存映射
- `poll()`：I/O多路复用
- `llseek()`：文件偏移

**ioctl参数：**
```c
long (*unlocked_ioctl)(struct file *filp, unsigned int cmd, unsigned long arg);
```
- `filp`：文件结构体，含私有数据
- `cmd`：命令码（通过`_IO`/`_IOR`/`_IOW`/`_IOWR`宏定义，包含幻数、序号、数据大小、方向）
- `arg`：用户空间参数（数值或指针）

</details>

38. 用户态如何和内核驱动交互？

<details>
<summary>点击查看答案</summary>

1. **文件操作接口（最常用）**：通过`/dev/xxx`设备节点，使用open/read/write/ioctl/close系统调用。

2. **proc文件系统**：`/proc/`下的文件节点，通过cat/echo读写。

3. **sysfs文件系统**：`/sys/`下的属性文件。

4. **netlink**：内核与用户空间的异步通信机制。

5. **debugfs**：内核调试虚拟文件系统。

6. **mmap**：将内核缓冲区映射到用户空间。

7. **信号/事件机制**：fasync异步通知、poll/select多路复用。

</details>

39. copy_from_user / copy_to_user 为什么不能直接指针赋值？

<details>
<summary>点击查看答案</summary>

**原因：**

1. **地址空间不同**：用户空间指针指向0~3GB，内核空间指针指向3GB~4GB，页表权限不同。

2. **安全性考虑**：用户空间指针不可信，可能传入非法地址（NULL、内核地址、越界），直接访问可能导致崩溃或安全漏洞。

3. **访问权限检查**：`copy_*_user()`内部会验证指针合法性和访问范围。

4. **错误处理**：返回未拷贝字节数（0表示成功），驱动可检查返回值。

5. **架构差异**：封装了架构相关的访问控制（如ARM PXN、x86 SMAP）。

</details>

40. Linux 中断处理上下半部概念？为什么分上下半部？

<details>
<summary>点击查看答案</summary>

**上半部（Top Half）**：硬件中断触发后立即执行，运行在中断上下文。执行紧急操作：读取硬件状态、清除中断标志、唤醒下半部。执行时间极短，不能睡眠。

**下半部（Bottom Half）**：延迟到稍后执行，执行耗时的非紧急操作：数据处理、协议栈解析等。可被硬件中断打断。

**分上下半部的原因：**
1. 实时性要求：快速响应硬件，不影响其他中断
2. 中断上下文限制：不能睡眠
3. 系统吞吐量：快速释放中断线
4. 硬件限制：超时可能丢失中断

</details>

41. Linux 下半部实现方式及区别？

<details>
<summary>点击查看答案</summary>

| 特性 | 软中断 | Tasklet | 工作队列 |
|------|--------|---------|----------|
| 运行上下文 | 中断上下文 | 中断上下文 | 进程上下文 |
| 可否睡眠 | 不可 | 不可 | 可以 |
| 多CPU并发 | 同类型可并发 | 不可并发 | 取决于队列 |
| 动态创建 | 否 | 是 | 是 |
| 编程复杂度 | 高 | 低 | 低 |

- **软中断**：高性能，网络收发、定时器
- **Tasklet**：大多数中断下半部首选
- **工作队列**：需要睡眠的延迟处理

</details>

42. 中断顶半部为什么不能休眠？

<details>
<summary>点击查看答案</summary>

1. **没有进程描述符**：中断上下文不关联task_struct，无法进行睡眠/唤醒操作。
2. **禁止调度**：中断处理期间CPU处于关中断状态，不能调用schedule()。
3. **持有自旋锁**：睡眠会导致锁永远无法释放，死锁。
4. **页表映射问题**：休眠后页表切换，中断中的内核栈和数据可能无法访问。
5. **中断栈限制**：中断栈空间有限（通常8KB/16KB）。
6. **实时性要求**：休眠会大幅增加中断处理时间。

</details>

43. 中断注册、注销函数？中断触发方式？

<details>
<summary>点击查看答案</summary>

**注册：**
```c
int request_irq(unsigned int irq, irq_handler_t handler, unsigned long flags,
                const char *name, void *dev);
int devm_request_irq(struct device *dev, unsigned int irq, irq_handler_t handler,
                     unsigned long flags, const char *name, void *dev);
int request_threaded_irq(unsigned int irq, irq_handler_t handler,
                         irq_handler_t thread_fn, unsigned long flags,
                         const char *name, void *dev);
```

**注销：**
```c
void free_irq(unsigned int irq, void *dev_id);
void devm_free_irq(struct device *dev, unsigned int irq, void *dev_id);
```

**触发方式：**
- `IRQF_TRIGGER_RISING`：上升沿触发
- `IRQF_TRIGGER_FALLING`：下降沿触发
- `IRQF_TRIGGER_HIGH`：高电平触发
- `IRQF_TRIGGER_LOW`：低电平触发

**常用标志：** `IRQF_SHARED`（共享中断）、`IRQF_ONESHOT`（线程化中断不重使能）

</details>

44. Linux 内核定时器使用？

<details>
<summary>点击查看答案</summary>

```c
// 内核定时器
static struct timer_list my_timer;
static void my_timer_func(struct timer_list *t) {
    mod_timer(&my_timer, jiffies + HZ);  // 重新启动定时器
}
timer_setup(&my_timer, my_timer_func, 0);
mod_timer(&my_timer, jiffies + msecs_to_jiffies(500));
del_timer_sync(&my_timer);

// jiffies时间转换
int msecs_to_jiffies(unsigned int m);
unsigned int jiffies_to_msecs(unsigned long);

// 高精度定时器
struct hrtimer;
hrtimer_init(&timer, CLOCK_MONOTONIC, HRTIMER_MODE_ABS);
hrtimer_start(&timer, ktime_set(0, 500000), HRTIMER_MODE_ABS);

// 延迟函数
mdelay(ms);  // 忙等
msleep(ms);  // 可睡眠
usleep_range(min, max);  // 微秒级可睡眠
```

</details>

45. 内核中常见内存分配函数及区别？

<details>
<summary>点击查看答案</summary>

| 函数 | 物理连续 | 可否睡眠 | 适用场景 |
|------|----------|----------|----------|
| `kmalloc()`/`kzalloc()` | 是 | 可/不可 | 小内存，需要物理连续 |
| `vmalloc()` | 否 | 可 | 大内存，不需要物理连续 |
| `dma_alloc_coherent()` | 是 | 可 | DMA缓冲区 |
| `__get_free_pages()` | 是 | 可/不可 | 2^n连续物理页面 |
| `alloc_pages()` | 是 | 可/不可 | 最底层页面分配 |

**GFP标志：** `GFP_KERNEL`（可睡眠）、`GFP_ATOMIC`（不可睡眠，中断上下文）

</details>

46. 内核虚拟地址、物理地址转换？

<details>
<summary>点击查看答案</summary>

```c
// 直接映射区转换
phys_addr_t virt_to_phys(void *x);   // 虚拟→物理
void *phys_to_virt(phys_addr_t x);   // 物理→虚拟

// page结构体转换
void *page_address(struct page *page);
phys_addr_t page_to_phys(struct page *page);
struct page *virt_to_page(void *x);

// 高端内存映射
void *kmap(struct page *page);       // 永久映射（可睡眠）
void *kmap_atomic(struct page *page);// 临时映射（不可睡眠）
void kunmap(struct page *page);

// IO内存映射
void __iomem *ioremap(phys_addr_t phys_addr, size_t size);
void iounmap(volatile void __iomem *addr);
```

</details>

47. 用户态缓冲区为什么要用 kmap/kunmap？

<details>
<summary>点击查看答案</summary>

kmap/kunmap用于将内核无法直接访问的页面（高端内存页面或用户空间页面）映射到内核的临时虚拟地址空间。

**使用场景：**
1. 高端内存页面访问
2. DMA缓冲区处理
3. 用户态缓冲区直接操作
4. 文件系统页缓存

kmap建立永久映射（可睡眠），kmap_atomic建立临时映射（中断上下文可用）。

</details>

48. Linux 内核并发场景有哪些？

<details>
<summary>点击查看答案</summary>

1. **多CPU并发（SMP）**：多个CPU同时访问共享数据
2. **中断与进程并发**：中断打断进程执行
3. **软中断/Tasklet与进程上下文并发**
4. **可抢占内核的并发**：进程在临界区被抢占
5. **中断之间并发**：不同中断共享数据
6. **内核线程并发**
7. **多用户进程并发**
8. **模块加载/卸载与使用设备的并发**

| 并发场景 | 保护机制 |
|----------|----------|
| SMP多CPU | spinlock、mutex |
| 中断+进程 | spin_lock_irqsave |
| 软中断+进程 | spin_lock_bh |

</details>

49. 内核常用同步机制 & 区别（使用场景）

<details>
<summary>点击查看答案</summary>

| 同步机制 | 可否睡眠 | 适用场景 |
|----------|----------|----------|
| 原子操作 | 否 | 简单计数器 |
| 自旋锁 | 否 | 短临界区、中断上下文 |
| 读写锁 | 否 | 读多写少 |
| 信号量 | 是 | 长临界区 |
| 互斥体 | 是 | 进程上下文互斥 |
| 完成量 | 是 | 等待事件完成 |
| RCU | 否（读） | 读远多于写 |

推荐优先使用：互斥体 > 信号量（进程上下文）；自旋锁（中断上下文）。

</details>

50. 中断上下文保护临界区用什么？为什么不用互斥体？

<details>
<summary>点击查看答案</summary>

**中断上下文使用自旋锁（Spinlock）保护临界区。**

**不用互斥体的原因：**
1. 互斥体可以睡眠，中断上下文没有task_struct，无法进行睡眠/唤醒操作。
2. 中断上下文禁止调度，不能调用schedule()。
3. 如果在中断中使用互斥体，获取锁失败时尝试睡眠，会导致永久自旋死锁。
4. 优先级继承机制依赖进程上下文，中断中无法工作。

中断与进程共享数据时使用`spin_lock_irqsave()`/`spin_unlock_irqrestore()`。

</details>

51. 什么是死锁？死锁产生四个条件？

<details>
<summary>点击查看答案</summary>

**死锁**：两个或多个进程互相等待对方持有的资源，导致所有进程都无法继续执行。

**四个必要条件（Coffman条件）：**

1. **互斥条件**：资源在同一时刻只能被一个进程占用。
2. **请求与保持条件**：进程持有资源的同时又在等待其他资源。
3. **不可剥夺条件**：已分配的资源不能被强制剥夺。
4. **循环等待条件**：存在进程资源的循环等待链。

**预防方法：** 减少锁持有时间、不要嵌套获取多个锁、使用trylock避免长时间自旋、按固定顺序获取锁、使用lockdep检测潜在死锁。

</details>

52. 优先级反转？如何解决？

<details>
<summary>点击查看答案</summary>

**优先级反转**：低优先级进程持有高优先级进程需要的资源，而中优先级进程抢占了低优先级进程，导致高优先级进程间接被中优先级进程阻塞。

**解决方案：**

1. **优先级继承（Priority Inheritance）**：当高优先级进程等待锁时，临时提升持锁低优先级进程的优先级。**Linux内核的mutex已实现优先级继承。**

2. **优先级天花板**：每个资源分配天花板优先级，任务获取资源时优先级提升到天花板。

3. **禁止抢占**：在临界区中禁止抢占（`preempt_disable()`）。

</details>

53. 阻塞 IO 与非阻塞 IO 驱动如何实现？

<details>
<summary>点击查看答案</summary>

**阻塞IO**：数据未就绪时进程睡眠等待，使用等待队列（`wait_event_interruptible()`）实现。

**非阻塞IO**：数据未就绪时立即返回`-EAGAIN`，通过`O_NONBLOCK`标志启用。

**poll/select支持**：实现`file_operations.poll()`函数，使用`poll_wait()`注册等待队列，返回`POLLIN/POLLOUT`等掩码。

| 特性 | 阻塞IO | 非阻塞IO |
|------|--------|----------|
| 数据未就绪时 | 进程睡眠等待 | 立即返回-EAGAIN |
| 用户设置 | 默认行为 | open时设置O_NONBLOCK |
| CPU占用 | 低 | 需要轮询 |

</details>

54. 内核源码树编译外部模块条件？

<details>
<summary>点击查看答案</summary>

**条件：**
1. 完整的内核源码树（`/lib/modules/<kernel_version>/build`）
2. 已配置并编译过内核（需要`.config`）
3. `Module.symvers`文件（符号CRC信息）

**Makefile：**
```makefile
KDIR ?= /lib/modules/$(shell uname -r)/build
obj-m := my_module.o
all:
    $(MAKE) -C $(KDIR) M=$(PWD) modules
clean:
    $(MAKE) -C $(KDIR) M=$(PWD) clean
```

</details>

55. 驱动调试常用手段？

<details>
<summary>点击查看答案</summary>

1. **printk/pr_info/dev_err**：日志输出
2. **WARN_ON/BUG_ON/dump_stack**：验证和栈回溯
3. **debugfs/procfs/sysfs**：调试文件系统
4. **ftrace**：动态函数追踪
5. **kprobes**：动态探针
6. **KASAN**：内存错误检测（越界、use-after-free）
7. **KMEMLEAK**：内存泄漏检测
8. **slub_debug**：slab调试
9. **JTAG**：硬件单步调试
10. **lockdep**：锁依赖检测

</details>

56. 模块加载失败常见原因？

<details>
<summary>点击查看答案</summary>

1. **版本不匹配**：vermagic与运行内核不一致
2. **符号CRC校验失败**：Module.symvers不匹配
3. **缺少依赖符号**：依赖模块未加载
4. **init函数返回错误**：硬件初始化失败
5. **参数错误**：module_param值不符
6. **权限不足**：非root用户执行
7. **模块文件损坏**
8. **内核配置不支持**：依赖功能未开启

调试：`dmesg | tail`、`modinfo`、`modprobe --show-depends`

</details>

57. printk 日志级别？

<details>
<summary>点击查看答案</summary>

| 级别 | 值 | 宏 | 含义 |
|------|----|----|------|
| KERN_EMERG | 0 | 系统崩溃 | |
| KERN_ALERT | 1 | 必须立即处理 | |
| KERN_CRIT | 2 | 严重错误 | |
| KERN_ERR | 3 | 一般错误 | |
| KERN_WARNING | 4 | 警告信息 | |
| KERN_NOTICE | 5 | 正常但重要 | |
| KERN_INFO | 6 | 一般信息 | |
| KERN_DEBUG | 7 | 调试信息 | |

```bash
cat /proc/sys/kernel/printk        # 查看级别
echo 7 > /proc/sys/kernel/printk   # 设置显示所有级别
```

</details>

58. 写一个简单 LED 字符设备驱动的大致框架？

<details>
<summary>点击查看答案</summary>

```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/uaccess.h>
#include <linux/gpio.h>
#include <linux/of.h>
#include <linux/of_gpio.h>
#include <linux/platform_device.h>

static dev_t led_devno;
static struct cdev led_cdev;
static struct class *led_class;
static int led_gpio;

static int led_open(struct inode *inode, struct file *filp) { return 0; }
static int led_release(struct inode *inode, struct file *filp) { return 0; }

static ssize_t led_write(struct file *filp, const char __user *buf,
                         size_t len, loff_t *pos) {
    char val;
    if (copy_from_user(&val, buf, sizeof(val)))
        return -EFAULT;
    gpio_set_value(led_gpio, val ? 1 : 0);
    return sizeof(val);
}

static const struct file_operations led_fops = {
    .owner   = THIS_MODULE,
    .open    = led_open,
    .release = led_release,
    .write   = led_write,
};

static int led_probe(struct platform_device *pdev) {
    struct device_node *np = pdev->dev.of_node;
    int ret;

    led_gpio = of_get_named_gpio(np, "led-gpio", 0);
    devm_gpio_request_one(&pdev->dev, led_gpio, GPIOF_OUT_INIT_LOW, "led");

    alloc_chrdev_region(&led_devno, 0, 1, "my_led");
    cdev_init(&led_cdev, &led_fops);
    cdev_add(&led_cdev, led_devno, 1);
    led_class = class_create(THIS_MODULE, "led_class");
    device_create(led_class, &pdev->dev, led_devno, NULL, "my_led");
    return 0;
}

static int led_remove(struct platform_device *pdev) {
    device_destroy(led_class, led_devno);
    class_destroy(led_class);
    cdev_del(&led_cdev);
    unregister_chrdev_region(led_devno, 1);
    return 0;
}

static const struct of_device_id led_of_match[] = {
    { .compatible = "myvendor,my-led" }, { }
};

static struct platform_driver led_platform_driver = {
    .probe  = led_probe,
    .remove = led_remove,
    .driver = { .name = "my_led", .of_match_table = led_of_match },
};

module_platform_driver(led_platform_driver);
MODULE_LICENSE("GPL");
```

</details>

59. 按键中断驱动整体流程？

<details>
<summary>点击查看答案</summary>

**整体流程：**

1. **模块加载/Platform probe**：
   - 从设备树获取按键GPIO
   - `gpio_request()`申请GPIO，配置为输入
   - `devm_request_irq()`注册中断处理函数（下降沿/双边沿触发）

2. **中断上半部**：
   - 读取GPIO状态确认按键
   - 调度下半部（tasklet或工作队列）
   - 返回`IRQ_HANDLED`

3. **中断下半部**：
   - 消抖处理（延迟20~50ms再读取）
   - 读取GPIO电平，判断按下/释放
   - 生成input事件（`input_report_key()` + `input_sync()`）
   - 或通过等待队列通知read()用户空间

4. **用户空间读取**：
   - 阻塞/非阻塞read()读取按键值
   - poll/select等待按键事件

5. **模块卸载**：`free_irq()`释放中断 → `gpio_free()`释放GPIO → 注销设备

</details>

60. 描述一次硬件中断从触发到应用拿到数据的全过程？

<details>
<summary>点击查看答案</summary>

1. **硬件触发**：外设产生中断信号 → 中断控制器（GIC/PIC） → CPU的IRQ引脚。

2. **CPU响应**：CPU完成当前指令 → 保存CPSR到SPSR → 保存返回地址到LR → 切换到IRQ模式 → 跳转到异常向量表。

3. **异常向量入口**：`arch/arm/kernel/entry-armv.S`中的IRQ入口 → 保存寄存器 → 调用`asm_do_IRQ()`。

4. **中断处理**：`handle_IRQ_event()`遍历中断action链 → 调用注册的中断处理函数。

5. **上半部执行**：读取硬件数据/状态 → 清除中断标志 → 调度下半部（tasklet/workqueue） → 返回`IRQ_HANDLED`。

6. **下半部执行**：数据处理、协议解析等 → 数据存入缓冲区 → 唤醒等待的进程。

7. **用户空间获取**：阻塞read()被唤醒 → `copy_to_user()`将数据拷贝到用户空间 → 应用程序读取到数据。

</details>

61. 工作队列和 tasklet 如何选择？

<details>
<summary>点击查看答案</summary>

**选择tasklet的场景：**
- 下半部不需要睡眠
- 需要较高性能
- 同一tasklet不会多CPU并发（简化编程）

**选择工作队列的场景：**
- 下半部需要睡眠（获取互斥体、分配GFP_KERNEL内存、USB传输等）
- 需要进程上下文特性
- 可以设置优先级

**一般原则**：优先考虑工作队列（更通用），只有在性能要求极高且不需要睡眠时才使用tasklet。

</details>

62. 设备树不存在的旧平台，如何编写无设备树驱动？

<details>
<summary>点击查看答案</summary>

**无设备树驱动编写方式：**

1. **在C代码中静态定义platform_device**：
```c
static struct resource my_resources[] = {
    { .start = 0x40000000, .end = 0x40000FFF, .flags = IORESOURCE_MEM },
    { .start = 42, .end = 42, .flags = IORESOURCE_IRQ },
};

static struct platform_device my_device = {
    .name = "my_driver",
    .id = -1,
    .num_resources = ARRAY_SIZE(my_resources),
    .resource = my_resources,
};
```

2. **在板级文件中注册**：
```c
platform_device_register(&my_device);
```

3. **驱动使用name匹配**：
```c
static struct platform_driver my_driver = {
    .probe  = my_probe,
    .remove = my_remove,
    .driver = {
        .name = "my_driver",  // 与platform_device.name匹配
    },
};
```

这种方式不依赖设备树，通过C代码中name字符串匹配设备和驱动。

</details>
