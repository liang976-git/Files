嵌入式工程师综合笔试题

------Unix系统编程及网络编程

1.  什么是分时操作系统？分时操作系统有哪些？

<details>
<summary>点击查看答案</summary>

**分时操作系统（Time-Sharing Operating System）** 是一种多任务操作系统，它将CPU的时间划分为若干个时间片（Time Slice），以时间片为单位将CPU轮流分配给各个终端用户使用。由于时间片很短（通常为几十毫秒），并且切换速度极快，给用户的感觉是多个用户在同时独占计算机资源。

**核心特点：**
- **多路性**：多个终端用户可以同时使用一台计算机
- **交互性**：用户可以与系统进行人机交互，即时输入命令并获得响应
- **独立性**：每个用户感觉不到其他用户的存在，仿佛独占系统
- **及时性**：系统能在较短的时间内对用户请求做出响应

**常见的分时操作系统：**
- **Unix**：最早、最经典的分时操作系统，1969年由贝尔实验室开发
- **Multics**：Unix的前身，通用电气和贝尔实验室合作开发
- **VMS**：DEC公司开发的分时操作系统
- **TSO（Time Sharing Option）**：IBM大型机上的分时系统
- **Multics** 对后来的 Unix 产生了深远影响
- **CP/M**：早期微型计算机上的分时操作系统
- **BSD Unix**：伯克利分发的Unix版本
- **Linux**：虽然本身是类Unix系统，但其交互模式也具有分时特性

</details>

2.  Linux下有哪些常见进程、网络、磁盘操作相关命令

<details>
<summary>点击查看答案</summary>

**进程相关命令：**
- `ps`：查看当前系统中的进程信息（如 `ps -ef`、`ps aux`）
- `top`：动态显示进程信息，实时监控系统资源使用情况
- `htop`：top的增强版，交互式进程查看器
- `kill`：向进程发送信号（如 `kill -9 PID` 强制杀死进程）
- `killall`：按进程名杀死进程
- `pkill`：按模式匹配杀死进程
- `pgrep`：按名称查找进程ID
- `nice`：以指定优先级启动进程
- `renice`：修改正在运行进程的优先级
- `nohup`：使进程在用户退出终端后继续运行
- `&`：将进程放到后台运行
- `jobs`：查看后台运行的作业
- `fg`/`bg`：将作业在前台/后台切换
- `ptrace`：进程跟踪调试
- `fork`：创建子进程（系统调用）

**网络相关命令：**
- `ifconfig`/`ip`：查看和配置网络接口
- `ping`：测试网络连通性
- `netstat`：查看网络连接、路由表、接口统计等信息
- `ss`：socket statistics，替代netstat的现代工具
- `tcpdump`：抓包工具，捕获网络数据包
- `wget`/`curl`：下载文件/发送HTTP请求
- `ssh`/`scp`：远程登录/远程文件拷贝
- `nslookup`/`dig`：DNS查询工具
- `traceroute`/`tracepath`：追踪数据包路由路径
- `arp`：查看和修改ARP缓存
- `route`/`ip route`：查看和配置路由表
- `iptables`/`nftables`：防火墙规则配置
- `nc`（netcat）：网络调试瑞士军刀
- `nmap`：网络扫描和主机发现
- `host`：DNS查找工具

**磁盘操作相关命令：**
- `df`：查看磁盘空间使用情况
- `du`：查看目录/文件占用磁盘空间大小
- `fdisk`/`parted`：磁盘分区工具
- `mount`/`umount`：挂载/卸载文件系统
- `lsblk`：列出块设备信息
- `mkfs`：创建文件系统
- `fsck`：文件系统检查与修复
- `dd`：低级别的数据拷贝和转换（如 `dd if=/dev/zero of=test bs=1M count=100`）
- `sync`：将缓冲区数据写入磁盘
- `iostat`：查看磁盘I/O统计信息
- `iotop`：按进程查看磁盘I/O使用情况
- `hdparm`：查看和设置硬盘参数
- `blkid`：查看块设备的UUID和文件系统类型
- `lsof`：列出打开的文件（包括磁盘文件）

</details>

3.  POSIX文件操作和标准库文件操作的区别什么？

<details>
<summary>点击查看答案</summary>

**标准库文件操作（C标准库 stdio.h）：**
- 使用 `FILE *` 结构体（流）来操作文件，内部维护缓冲区
- 常用接口：`fopen()`, `fclose()`, `fread()`, `fwrite()`, `fgets()`, `fputs()`, `fprintf()`, `fscanf()`, `fseek()`, `ftell()`
- 是C语言标准的一部分，具有**跨平台可移植性**
- 内部有用户态缓冲区（全缓冲、行缓冲、无缓冲），减少系统调用次数，提高效率
- 提供格式化的读写功能（如 `printf`、`scanf` 系列）
- 缓冲区由库自动管理

**POSIX文件操作（Unix/Linux系统调用 unistd.h / fcntl.h）：**
- 使用文件描述符（`int fd`）来操作文件
- 常用接口：`open()`, `close()`, `read()`, `write()`, `lseek()`, `stat()`, `fcntl()`, `ioctl()`, `mmap()`
- 是POSIX标准的一部分，主要用于Unix/Linux系统，与操作系统直接交互
- 无缓冲区（或说内核缓冲区），每次操作通常直接触发系统调用
- 功能更底层、更强大，可以控制文件的底层属性（如文件锁、非阻塞I/O等）
- 需要包含头文件 `<fcntl.h>`, `<unistd.h>`, `<sys/types.h>`, `<sys/stat.h>`

**核心区别：**

| 特性 | 标准库（stdio） | POSIX（系统调用） |
|------|----------------|-------------------|
| 抽象层级 | 高层抽象（流） | 底层抽象（文件描述符） |
| 缓冲区 | 用户空间缓冲区 | 无用户缓冲区，直接内核调用 |
| 可移植性 | 跨平台（C标准） | Unix/Linux平台 |
| 性能 | 批量操作时较优（减少系统调用） | 单次操作时直接 |
| 格式化I/O | 支持（printf/scanf） | 不支持 |
| 控制粒度 | 较粗 | 较细，可控制底层属性 |

标准库函数内部通常会调用POSIX系统调用来实现最终的文件操作。例如，`fopen()` 内部会调用 `open()`，`fwrite()` 内部在缓冲区满时会调用 `write()`。

</details>

4.  mmap的作用是什么？优点和注意事项。

<details>
<summary>点击查看答案</summary>

**mmap的作用：**

`mmap`（memory-mapped file，内存映射文件）是一种将文件或设备映射到进程虚拟地址空间的系统调用。映射完成后，进程可以像操作内存一样直接读写文件，无需使用 `read()`/`write()` 系统调用。同时，`mmap` 也可用于匿名映射来分配内存（如进程间共享内存）。

```c
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
int munmap(void *addr, size_t length);
```

**参数说明：**
- `addr`：指定映射到虚拟地址空间的起始地址（通常为NULL，由系统自动分配）
- `length`：映射区域的长度
- `prot`：映射区域的保护属性（`PROT_READ`、`PROT_WRITE`、`PROT_EXEC`、`PROT_NONE`）
- `flags`：映射标志（`MAP_SHARED` 共享映射 / `MAP_PRIVATE` 私有映射）
- `fd`：要映射的文件描述符
- `offset`：文件中的偏移量

**优点：**
1. **减少数据拷贝**：传统read/write需要"内核缓冲区→用户缓冲区"的数据拷贝，mmap直接将文件映射到用户空间，减少了用户态和内核态之间的数据拷贝
2. **简化文件操作**：像操作内存一样操作文件，代码更简洁
3. **提高大文件读写性能**：对于大文件的随机读写，mmap避免了频繁的lseek + read/write系统调用
4. **支持进程间共享内存**：通过 `MAP_SHARED` 标志，多个进程可以映射同一文件实现共享内存通信
5. **写入时机灵活**：修改的内容由操作系统在适当时候自动写回磁盘（脏页回写），无需显式调用write
6. **可结合页缓存**：利用操作系统的页缓存机制，避免额外的数据拷贝

**注意事项：**
1. **内存映射大小限制**：映射区域不能超过文件的实际大小
2. **mmap返回值检查**：必须检查是否返回 `MAP_FAILED`
3. **内存页对齐**：映射的偏移量和长度应为系统页大小的整数倍（部分系统要求）
4. **信号处理**：映射失败或访问非法映射地址时会产生 `SIGSEGV` 信号
5. **文件关闭时机**：`mmap` 后可以关闭文件描述符（`munmap` 之前），但不能关闭已打开的文件前使用 `mmap` 产生的映射
6. **MAP_SHARED vs MAP_PRIVATE**：`MAP_SHARED` 的修改会写回文件并对其他进程可见；`MAP_PRIVATE` 使用写时拷贝（COW），修改不会写回文件
7. **资源释放**：不再使用时必须调用 `munmap()` 释放映射区域，否则会导致虚拟地址空间泄漏
8. **并发安全性**：mmap本身不提供同步机制，多进程同时写入同一映射区域需要额外的同步手段
9. **性能考量**：对于小文件或顺序读写，mmap的页表管理开销可能比直接read/write更大
10. **不可映射某些特殊文件**：如终端设备文件等不适合mmap

</details>

5.  什么是写时拷贝（COW-Copy On Write）

<details>
<summary>点击查看答案</summary>

**写时拷贝（Copy On Write，COW）** 是一种优化资源复制的技术策略：在多个调用者（进程/线程）共同请求同一资源时，最初并不进行真正的复制操作，而是让多个调用者共享同一份资源副本。只有当某个调用者试图修改（写入）资源时，才真正创建该资源的独立副本，然后在副本上进行修改。

**在Linux进程创建中的应用（fork的COW机制）：**

当使用 `fork()` 创建子进程时，Linux内核并不会立即将父进程的所有内存数据复制一份给子进程，而是采取以下策略：
1. **共享页面**：父子进程共享相同的物理内存页，同时将这些页的页表项标记为"只读"
2. **引用计数**：内核为每个物理页维护引用计数，表示有多少进程映射了该页
3. **延迟拷贝**：当父子进程任意一方试图对共享的内存页进行写操作时，会触发**缺页异常（Page Fault）**
4. **真正拷贝**：内核捕获缺页异常后，才为写入方分配新的物理页，将原页内容复制到新页，更新页表映射
5. **独立修改**：此后两个进程各自拥有独立的物理页副本，互不影响

**优点：**
- **加速进程创建**：`fork()` 只需复制页表和设置COW标志，无需拷贝实际数据，速度极快
- **节省内存**：在进程没有大量写操作的情况下，父子进程共享物理内存，减少内存消耗
- **减少不必要的拷贝**：fork之后如果立即执行exec()，则几乎不需要拷贝任何内存数据

**其他COW的应用场景：**
- **COW文件系统**：如ZFS、Btrfs中，创建快照时使用COW，原始数据不被修改
- **COW字符串/容器**：编程语言中的字符串拼接等操作的优化（如Go语言的slice append）
- **虚拟化中的内存管理**：虚拟机内存的COW优化

</details>

6.  什么是零拷贝

<details>
<summary>点击查看答案</summary>

**零拷贝（Zero Copy）** 是指在数据传输过程中，不需要在用户空间和内核空间之间进行数据拷贝的技术。目的是减少或消除数据在内存中的拷贝次数，从而提高I/O性能，降低CPU开销。

**传统数据传输的拷贝过程（以读文件→网络发送为例）：**
1. `read()`：磁盘数据 → 内核缓冲区 → 用户缓冲区（1次内核→用户拷贝）
2. `write()`：用户缓冲区 → 内核Socket缓冲区 → 网卡（1次用户→内核拷贝）
- 共需要 **4次拷贝**（含DMA拷贝），**4次上下文切换**

**零拷贝技术的实现方式：**

1. **mmap + write**
   - 将内核缓冲区映射到用户空间，省去内核→用户的数据拷贝
   - 仍需用户→内核的Socket缓冲区拷贝
   - 3次拷贝，4次上下文切换

2. **sendfile（Linux 2.1+）**
   - 数据从内核缓冲区直接通过DMA拷贝到Socket缓冲区，再通过DMA拷贝到网卡
   - 全程在内核态完成，不需要用户态参与
   - 2次拷贝（都是DMA拷贝），2次上下文切换

3. **sendfile with DMA Scatter/Gather（Linux 2.4+）**
   - 网卡支持DMA Scatter/Gather功能时，内核只需向网卡传递描述符（缓冲区地址和长度）
   - 网卡通过DMA直接从内核缓冲区读取数据
   - 仅1次DMA拷贝（网卡读取），0次CPU拷贝，2次上下文切换
   - 这是真正的"零拷贝"

4. **splice（Linux 2.6.17+）**
   - 基于管道（pipe）的零拷贝机制
   - 在任意两个文件描述符之间传输数据，不要求其中一个是socket
   - 使用管道作为中间缓冲区，不涉及数据的实际拷贝

5. **writev / readv（分散/聚集I/O）**
   - 虽不是严格意义上的零拷贝，但可以将多个缓冲区的数据一次写入，减少系统调用次数

**零拷贝的优势：**
- 减少数据拷贝次数，提升吞吐量
- 减少上下文切换次数
- 降低CPU占用
- 降低内存带宽消耗
- 适用于大文件传输、网络数据流转发、高性能服务器等场景

**典型应用场景：**
- Kafka、Nginx等高性能网络服务
- 大文件传输
- 数据库系统
- 分布式存储系统

</details>

7.  fork和vfork的区别？

<details>
<summary>点击查看答案</summary>

| 特性 | fork() | vfork() |
|------|--------|---------|
| **内存复制方式** | 采用写时拷贝（COW），子进程获得父进程地址空间的副本（页表副本，物理页共享直到写入） | 子进程与父进程**完全共享**地址空间，连COW都不创建 |
| **地址空间** | 子进程有独立的地址空间（页表） | 子进程与父进程共享同一地址空间 |
| **执行顺序** | 不保证父子进程的执行顺序，调度顺序不确定 | 保证**子进程先执行**，父进程被阻塞，直到子进程调用 `exec()` 或 `_exit()` |
| **性能** | fork的开销较大（需要复制页表、设置COW等） | vfork开销更小（仅创建任务结构和分配PID，不复制页表） |
| **子进程可执行操作** | 子进程可以自由读写任何内存 | 子进程**不能修改**任何父进程的变量（因为共享地址空间），且必须立即调用 `exec()` 或 `_exit()` |
| **信号处理** | 父子进程信号处理互不影响 | 共享信号处理方式 |
| **文件描述符** | 子进程继承父进程的文件描述符表（引用计数+1） | 同样继承，但vfork的语义更严格 |
| **返回值** | 父进程返回子进程PID，子进程返回0，失败返回-1 | 同fork |

**vfork的典型用途：**
`vfork` 主要用于子进程创建后立即调用 `exec()` 加载新程序的场景。由于子进程不需要复制父进程的地址空间（exec后会完全替换），vfork避免了COW页表的创建开销，效率更高。

**现代Linux的现状：**
在现代Linux内核中，`vfork` 已经通过 `clone()` 系统调用实现，且fork已经高度优化（使用COW），fork的性能已经非常接近vfork。因此，在实际开发中推荐使用 `fork()` 而不是 `vfork()`，因为 `vfork` 使用不当（如子进程修改了父进程变量）会导致未定义行为。

</details>

8.  fork与system 、exec函数族的关系，system与exec函数族的区别。

<details>
<summary>点击查看答案</summary>

**fork与exec函数族的关系：**

`fork()` 和 `exec()` 通常是配合使用的。`fork()` 用于创建子进程（复制父进程），而 `exec()` 用于在当前进程中加载并执行一个新的程序，替换当前进程的代码段、数据段、堆栈等。

典型的使用模式：
```c
pid_t pid = fork();
if (pid == 0) {
    // 子进程中执行新程序
    execl("/bin/ls", "ls", "-l", NULL);
    perror("exec failed");
    _exit(1);
} else if (pid > 0) {
    // 父进程等待子进程结束
    wait(NULL);
}
```

**exec函数族：**
- `exec` 不是一个单独的函数，而是一组函数的统称，包括：
  - `execl()`, `execlp()`, `execle()`
  - `execv()`, `execvp()`, `execvpe()`
- exec函数族的作用是在当前进程中加载并执行一个可执行文件，**进程PID不变**，但代码段、数据段、堆栈被完全替换
- 只有在exec失败时才会返回，成功则不返回（因为原进程代码已被替换）

**system函数：**
```c
int system(const char *command);
```
- `system()` 函数内部通过 `fork()` + `exec()` + `wait()` 的组合来实现
- 其等价实现大致如下：
```c
int system(const char *cmd) {
    pid_t pid;
    int status;
    if ((pid = fork()) == 0) {
        // 子进程
        execl("/bin/sh", "sh", "-c", cmd, NULL);
        _exit(127);
    } else if (pid > 0) {
        // 父进程等待子进程
        waitpid(pid, &status, 0);
    }
    return status;
}
```
- system() 接受一个shell命令字符串，通过 `/bin/sh -c` 来执行

**system与exec函数族的区别：**

| 特性 | system() | exec函数族 |
|------|----------|-----------|
| **功能** | 执行一条shell命令 | 加载并执行一个新的可执行程序 |
| **进程创建** | 内部会fork创建子进程 | 不创建新进程，在当前进程中替换 |
| **是否阻塞** | 阻塞等待命令执行完成 | 不等待，直接替换当前进程 |
| **使用难度** | 简单，一个函数调用即可 | 需要配合fork使用，较复杂 |
| **灵活性** | 低，只能执行shell命令 | 高，可以精确控制执行的程序和参数 |
| **安全性** | 较低，命令通过shell解析，存在注入风险 | 较高，直接执行程序 |
| **返回值** | 返回命令退出状态 | 成功不返回，失败返回-1 |
| **资源控制** | 难以精确控制 | 可以精确控制文件描述符、信号处理等 |

</details>

9.  如何使用fork创建n个子进程

<details>
<summary>点击查看答案</summary>

**方法一：循环创建（注意陷阱）**

初学者容易犯的错误写法（产生2^n个子进程）：
```c
// 错误！子进程也会继续fork，导致进程数指数增长
for (int i = 0; i < n; i++) {
    fork();
}
```

**方法二：使用标志变量区分父子进程**
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    int n = 5;
    pid_t pid;

    for (int i = 0; i < n; i++) {
        pid = fork();
        if (pid < 0) {
            perror("fork failed");
            exit(1);
        }
        if (pid > 0) {
            // 父进程继续创建下一个子进程
            continue;
        }
        // 子进程跳出循环，不再继续fork
        printf("子进程 PID=%d, 父进程 PID=%d\n", getpid(), getppid());
        break;  // 关键：子进程break跳出循环
    }

    // 父进程等待所有子进程
    for (int i = 0; i < n; i++) {
        wait(NULL);
    }

    return 0;
}
```

**方法三：使用变量i精确标识每个子进程**
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int n = 5;
    pid_t pid;

    for (int i = 0; i < n; i++) {
        pid = fork();
        if (pid < 0) {
            perror("fork failed");
            exit(1);
        }
        if (pid == 0) {
            // 子进程
            printf("我是第 %d 个子进程，PID=%d\n", i + 1, getpid());
            _exit(0);  // 子进程执行完后退出
        }
        // 父进程继续循环
    }

    // 父进程等待所有子进程结束
    for (int i = 0; i < n; i++) {
        int status;
        wait(&status);
        printf("子进程 %d 退出，状态=%d\n", i + 1, WEXITSTATUS(status));
    }

    return 0;
}
```

**方法四：利用返回值区分（推荐）**
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int n = 5;
    pid_t pid;

    for (int i = 0; i < n; i++) {
        pid = fork();
        if (pid == 0) {
            // 子进程：执行任务后退出
            printf("子进程 PID=%d 执行任务...\n", getpid());
            _exit(i);  // 用退出码标识是第几个子进程
        } else if (pid < 0) {
            perror("fork");
            exit(1);
        }
        // 父进程继续
    }

    // 父进程回收子进程
    int status;
    while ((pid = wait(&status)) > 0) {
        printf("回收子进程 PID=%d, 退出码=%d\n", pid, WEXITSTATUS(status));
    }

    return 0;
}
```

</details>

10. 简述什么是孤儿进程，僵尸进程，守护进程，各自有什么特点或危害？

<details>
<summary>点击查看答案</summary>

**一、孤儿进程（Orphan Process）**

**定义：** 父进程先于子进程退出，此时子进程就成为孤儿进程。

**特点：**
- 孤儿进程会被系统中的**1号进程（init/systemd）收养**
- init 进程会自动回收孤儿进程的退出状态，因此孤儿进程不会产生危害
- 孤儿进程继续正常运行，直到它自己退出
- 在容器技术中，孤儿进程可能被容器的 PID 1 进程收养

**危害：** 通常无害，init 进程会妥善管理孤儿进程。

**二、僵尸进程（Zombie Process）**

**定义：** 子进程先退出，但父进程没有调用 `wait()`/`waitpid()` 来回收子进程的退出状态，此时子进程的进程描述符（PCB）仍然保留在系统进程表中，成为僵尸进程。

**特点：**
- 僵尸进程已经终止运行，不占用CPU和内存（除了PCB中的少量信息）
- 在进程列表中状态显示为 `Z`（zombie）
- 占用进程表中的一个条目（PID）

**危害：**
- 如果大量僵尸进程积累，会**耗尽系统进程表（PID数量限制）**，导致无法创建新进程
- 僵尸进程占用PID资源，影响系统稳定性
- 这是实际开发中需要重视和避免的问题

**解决僵尸进程的方法：**
1. 父进程及时调用 `wait()` 或 `waitpid()` 回收子进程退出状态
2. 使用信号处理函数（`SIGCHLD` 信号），在信号处理中循环调用 `waitpid(-1, &status, WNOHANG)` 回收
3. 双重fork：子进程fork出孙子进程后立即退出，让孙子进程成为孤儿进程被init收养
4. 父进程忽略 `SIGCHLD` 信号（`signal(SIGCHLD, SIG_IGN)`），系统会自动回收僵尸子进程

**三、守护进程（Daemon Process）**

**定义：** 守护进程是在后台运行的、脱离终端控制的特殊进程。它在系统启动时创建，一直运行到系统关闭（也可以由用户手动启动）。

**特点：**
- 生命周期长，通常随系统启动而启动，随系统关闭而终止
- 脱离终端控制，不受终端信号（如SIGHUP）的影响
- 在后台运行，不与任何终端交互
- 通常以 root 权限运行
- 进程ID（PID）通常较大
- 会话组长（Session Leader），创建新的会话
- 工作目录通常设置为根目录 `/`
- 文件创建掩码（umask）设为0

**守护进程的创建步骤：**
1. `fork()` 创建子进程，父进程退出（脱离终端）
2. `setsid()` 创建新会话，成为新会话的组长
3. 再次 `fork()` 并退出父进程（确保进程不是会话组长，防止获取终端）
4. `chdir("/")` 将工作目录改为根目录
5. 关闭不需要的文件描述符（0、1、2，即标准输入、输出、错误）
6. 重定向标准输入输出到 `/dev/null`
7. `umask(0)` 清除文件创建掩码

**常见的守护进程：**
- `sshd`（SSH服务）、`httpd/nginx`（Web服务）、`mysqld`（数据库）、`crond`（定时任务）、`syslogd`（日志服务）、`systemd`（系统服务管理）

</details>

11. wait 和 waitpid 函数的作用

<details>
<summary>点击查看答案</summary>

**wait() 和 waitpid() 的作用：**
两者都是用于**等待子进程状态变化并获取子进程退出状态**的系统调用。当子进程终止（正常退出或异常终止）或被信号停止时，其退出状态信息不会自动被父进程获取。如果不调用 wait/waitpid，子进程就会变成僵尸进程。

**wait() 函数：**
```c
#include <sys/types.h>
#include <sys/wait.h>
pid_t wait(int *status);
```
- **阻塞等待**任意一个子进程终止
- 返回终止的子进程的PID
- `status` 参数用于获取子进程的退出状态（可为NULL表示不关心退出状态）
- 只能等待任意一个子进程，不能指定具体子进程
- 如果没有子进程，返回 -1

**waitpid() 函数：**
```c
pid_t waitpid(pid_t pid, int *status, int options);
```
- 可以等待**指定的子进程**（通过 `pid` 参数）
- `pid > 0`：等待PID为指定值的子进程
- `pid = -1`：等待任意子进程（等价于wait）
- `pid = 0`：等待与调用进程同组ID的任意子进程
- `pid < -1`：等待进程组ID等于pid绝对值的任意子进程
- `options` 选项：
  - `WNOHANG`：非阻塞模式，若没有已终止的子进程则立即返回0
  - `WUNTRACED`：也报告被停止的子进程状态
  - `WCONTINUED`：也报告被继续的子进程状态
- 支持非阻塞等待（`WNOHANG`），比wait更灵活

**退出状态宏：**
- `WIFEXITED(status)`：正常退出时为真
- `WEXITSTATUS(status)`：获取正常退出的退出码（需先用WIFEXITED判断）
- `WIFSIGNALED(status)`：被信号终止时为真
- `WTERMSIG(status)`：获取导致终止的信号编号
- `WIFSTOPPED(status)`：被信号停止时为真
- `WSTOPSIG(status)`：获取导致停止的信号编号

**使用示例：**
```c
int status;
pid_t pid = waitpid(child_pid, &status, 0);  // 阻塞等待指定子进程
if (WIFEXITED(status)) {
    printf("子进程 %d 正常退出，退出码=%d\n", pid, WEXITSTATUS(status));
} else if (WIFSIGNALED(status)) {
    printf("子进程 %d 被信号 %d 终止\n", pid, WTERMSIG(status));
}
```

**两者对比：**

| 特性 | wait() | waitpid() |
|------|--------|-----------|
| 等待范围 | 任意子进程 | 可指定特定子进程 |
| 阻塞行为 | 总是阻塞 | 可以非阻塞（WNOHANG） |
| 多子进程处理 | 一次只能回收一个 | 可精确控制 |

</details>

12. Linux进程的状态有哪些？

<details>
<summary>点击查看答案</summary>

**Linux进程的常见状态：**

| 状态 | 标记 | 说明 |
|------|------|------|
| **运行/就绪态（Running）** | `R` | 进程正在运行或在运行队列中等待CPU调度 |
| **可中断睡眠（Interruptible Sleep）** | `S` | 进程正在等待某个事件完成（如I/O操作），可被信号唤醒 |
| **不可中断睡眠（Uninterruptible Sleep）** | `D` | 进程正在等待I/O完成，**不能被任何信号中断**（通常与硬件I/O相关） |
| **停止态（Stopped）** | `T` | 进程被信号（如SIGSTOP、SIGTSTP）暂停运行，可用SIGCONT继续 |
| **僵尸态（Zombie）** | `Z` | 进程已终止但父进程尚未回收其退出状态，进程描述符仍保留在进程表中 |

**Linux内核中的完整进程状态（源码定义）：**

```c
// include/linux/sched.h
#define TASK_RUNNING            0
#define TASK_INTERRUPTIBLE      1
#define TASK_UNINTERRUPTIBLE    2
#define __TASK_STOPPED          4
#define __TASK_TRACED           8
#define EXIT_ZOMBIE             16
#define EXIT_DEAD               32
#define TASK_DEAD               64
#define TASK_WAKEKILL           128
#define TASK_WAKING             256
#define TASK_PARKED             512
#define TASK_NOLOAD             1024
#define TASK_NEW                2048
#define TASK_RTLOCK_WAIT        4096
#define TASK_FREEZABLE          8192
```

**补充说明：**
- **TASK_IDLE**：空闲任务（`TASK_UNINTERRUPTIBLE | TASK_NOLOAD`），不影响系统负载统计
- **TASK_FROZEN**：系统休眠/挂起时进程被冻结的状态
- **__TASK_TRACED**：被调试器（如ptrace、gdb）跟踪暂停
- **EXIT_ZOMBIE / EXIT_DEAD**：僵尸进程的两个阶段，EXIT_DEAD表示即将被回收

**状态转换关系：**
```
创建 → TASK_RUNNING(R) → TASK_INTERRUPTIBLE(S) ←→ TASK_RUNNING(R)
                       → TASK_UNINTERRUPTIBLE(D) → TASK_RUNNING(R)
                       → __TASK_STOPPED(T) ←→ TASK_RUNNING(R)
                       → EXIT_ZOMBIE(Z) → 进程彻底消失
```

可以用 `ps aux` 或 `top` 查看进程状态（STAT列），`cat /proc/<pid>/status` 查看详细状态信息。

</details>

13. 进程间通信方式有哪些？它们的常见使用接口是什么？

<details>
<summary>点击查看答案</summary>

**Linux进程间通信（IPC）方式及常见接口：**

**1. 管道（Pipe）**
- 无名管道：`pipe()` — 单向通信，只能在有亲缘关系的进程间使用
- 命名管道（FIFO）：`mkfifo()` — 双向可读写，无亲缘关系进程也可使用

**2. 信号（Signal）**
- 接口：`kill()`, `raise()`, `signal()`, `sigaction()`, `sigprocmask()`
- 用于通知进程某个事件已发生

**3. 消息队列（Message Queue）**
- 接口：`msgget()`, `msgsnd()`, `msgrcv()`, `msgctl()`
- 基于System V IPC
- 进程可以向队列中添加消息，也可以从队列中读取消息

**4. 共享内存（Shared Memory）**
- System V：`shmget()`, `shmat()`, `shmdt()`, `shmctl()`
- POSIX：`shm_open()` + `mmap()`
- 效率最高的IPC方式，多个进程可直接读写同一块内存区域

**5. 信号量（Semaphore）**
- System V：`semget()`, `semop()`, `semctl()`
- POSIX：`sem_init()`, `sem_wait()`, `sem_post()`, `sem_destroy()`
- 主要用于进程间的同步与互斥

**6. 套接字（Socket）**
- 接口：`socket()`, `bind()`, `listen()`, `accept()`, `connect()`, `send()`, `recv()`
- 不仅可以实现同一台机器上的进程间通信，还可以实现网络上不同机器间的通信

**7. 匿名共享内存（mmap）**
- 接口：`mmap()` + `MAP_SHARED` + `MAP_ANONYMOUS`
- 多个进程映射同一匿名内存区域

**8. 文件锁（File Lock）**
- 接口：`fcntl()` + `F_SETLK/F_SETLKW`、`flock()`
- 通过文件作为中介实现进程间的协调

</details>

14. Linux进程间如何通信？通信方式各自有什么特点？

<details>
<summary>点击查看答案</summary>

**各通信方式的特点对比：**

| 通信方式 | 特点 |
|---------|------|
| **无名管道（pipe）** | ① 单向通信（半双工）<br>② 只能在有亲缘关系的进程间使用<br>③ 生命周期随进程，所有相关进程关闭后管道自动销毁<br>④ 面向字节流，数据无边界<br>⑤ 内核自动管理缓冲区，管道满时写阻塞，管道空时读阻塞<br>⑥ 简单易用 |
| **命名管道（FIFO）** | ① 单向通信<br>② 无亲缘关系的进程也可以通过文件路径访问<br>③ 以文件形式存在于文件系统中<br>④ 数据按先进先出（FIFO）顺序读取 |
| **信号（Signal）** | ① 异步通信机制<br>② 只能传递信号编号，不能传递数据<br>③ 用于通知进程发生了某个事件<br>④ 信号的处理可以是默认、忽略或自定义处理函数<br>⑤ 适合简单的事件通知 |
| **消息队列（Message Queue）** | ① 消息有类型，可按类型读取<br>② 可以在无亲缘关系进程间使用<br>③ 消息独立于进程存在（系统内核维护）<br>④ 有大小限制<br>⑤ 数据需要在用户态和内核态之间复制，有一定开销 |
| **共享内存（Shared Memory）** | ① **最快的IPC方式**，无需内核中转<br>② 多个进程可直接读写同一块内存<br>③ 需要配合同步机制（信号量、互斥锁等）使用<br>④ 需要处理并发读写的同步问题<br>⑤ System V方式和POSIX方式 |
| **信号量（Semaphore）** | ① 主要用于同步，而非传递数据<br>② 通过P（wait）/V（post）操作控制共享资源的访问<br>③ 可以实现互斥锁和计数器功能<br>④ System V和POSIX两种实现 |
| **套接字（Socket）** | ① 功能最强大的IPC方式<br>② 可以跨机器通信（网络通信）<br>③ 支持TCP（面向连接）和UDP（无连接）<br>④ 可以实现一对多、多对多通信<br>⑤ 既可用于本地IPC也可用于网络通信<br>⑥ 相对其他方式开销较大 |
| **mmap共享内存** | ① 通过内存映射实现共享<br>② 可以映射文件实现文件共享<br>③ 匿名映射可以实现纯内存共享<br>④ 使用MAP_SHARED标志<br>⑤ 比System V共享内存更灵活 |

</details>

15. kill和signal的函数的作用？ Kill --l 信号列表中不同信号的特征。

<details>
<summary>点击查看答案</summary>

**kill() 函数：**
```c
#include <signal.h>
int kill(pid_t pid, int sig);
```
- 向指定进程或进程组发送信号
- `pid > 0`：向PID为pid的进程发送信号
- `pid = 0`：向与发送进程同进程组的所有进程发送信号
- `pid = -1`：向所有有权限发送信号的进程发送信号
- `pid < -1`：向进程组ID为|pid|的所有进程发送信号
- `sig = 0`：不发送信号，仅用于检查进程是否存在（错误码ESRCH表示不存在）
- `sig > 0`：发送指定信号
- 成功返回0，失败返回-1

**signal() 函数：**
```c
#include <signal.h>
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
```
- 用于设置信号的处理方式
- `signum`：要处理的信号编号
- `handler`：信号处理函数的指针
  - `SIG_DFL`：默认处理
  - `SIG_IGN`：忽略信号
  - 自定义函数指针：用户定义的信号处理函数
- 返回之前的信号处理函数指针

**kill -l 信号列表及特征：**

| 信号编号 | 信号名 | 默认动作 | 特征说明 |
|---------|--------|---------|---------|
| 1 | SIGHUP | 终止 | 终端挂起或控制进程终止。常用于通知守护进程重新加载配置 |
| 2 | SIGINT | 终止 | 键盘中断（Ctrl+C）。用户中断当前进程 |
| 3 | SIGQUIT | 核心转储 | 键盘退出（Ctrl+\）。产生core dump |
| 4 | SIGILL | 核心转储 | 非法指令 |
| 5 | SIGTRAP | 核心转储 | 断点陷阱，用于调试器 |
| 6 | SIGABRT | 核心转储 | 异常终止（abort()函数发送） |
| 7 | SIGBUS | 核心转储 | 总线错误（对齐错误、不存在的地址等） |
| 8 | SIGFPE | 核心转储 | 浮点异常（除以零等） |
| 9 | SIGKILL | 终止 | **强制终止进程，不能被捕获、忽略或阻塞**。管理员常用 |
| 10 | SIGUSR1 | 终止 | 用户自定义信号1 |
| 11 | SIGSEGV | 核心转储 | 段错误（非法内存访问） |
| 12 | SIGUSR2 | 终止 | 用户自定义信号2 |
| 13 | SIGPIPE | 终止 | 管道破裂（写入无读端的管道） |
| 14 | SIGALRM | 终止 | 定时器超时（alarm()函数） |
| 15 | SIGTERM | 终止 | **软件终止信号**。kill默认发送此信号，进程可捕获并优雅退出 |
| 17 | SIGCHLD | 忽略 | 子进程终止或停止。父进程默认忽略 |
| 18 | SIGCONT | 继续 | 继续执行已停止的进程 |
| 19 | SIGSTOP | 停止 | **暂停进程，不能被捕获、忽略或阻塞** |
| 20 | SIGTSTP | 停止 | 键盘暂停（Ctrl+Z）。可被捕获或忽略 |
| 21 | SIGTTIN | 停止 | 后台进程尝试读取终端 |
| 22 | SIGTTOU | 停止 | 后台进程尝试写入终端 |

**特殊信号特征：**
- **SIGKILL(9)** 和 **SIGSTOP(19)**：是**不可捕获、不可忽略、不可阻塞**的两个特殊信号，操作系统保留了对这两个信号的绝对控制权
- **实时信号（31-64）**：Linux支持的实时信号，支持排队，不会丢失

</details>

16. 多线程同步和互斥的区别是什么？有哪些线程同步和互斥的手段？

<details>
<summary>点击查看答案</summary>

**同步与互斥的区别：**

| 特性 | 同步（Synchronization） | 互斥（Mutual Exclusion） |
|------|----------------------|------------------------|
| **目的** | 协调多个线程之间的**执行顺序和依赖关系** | 保证同一时刻**只有一个线程**访问共享资源 |
| **关系** | 线程之间存在**协作关系**，有先后顺序 | 线程之间是**竞争关系**，排他性访问 |
| **本质** | "你完成我才能开始" | "你不能同时和我一起做" |
| **场景** | 生产者-消费者模型、线程间的等待通知 | 保护临界区资源，防止数据竞争 |
| **类比** | 约定：A做完饭→B来吃饭 | 锁门：一次只允许一个人进房间 |

**互斥手段：**
1. **互斥锁（Mutex）**：最常用的互斥机制，一次只有一个线程能获得锁
2. **自旋锁（Spinlock）**：忙等待方式，线程不断循环检查锁状态
3. **读写锁（RWLock）**：允许多个读线程同时访问，但写线程独占
4. **信号量（Semaphore）**：计数器方式，可控制并发访问数量
5. **原子操作**：利用CPU原子指令实现无锁互斥（如 `atomic_t`）

**同步手段：**
1. **条件变量（Condition Variable）**：配合互斥锁使用，实现线程间的等待-通知机制
2. **信号量（Semaphore）**：P（wait）/V（post）操作实现同步
3. **屏障（Barrier）**：等待所有线程到达某个点后才继续执行
4. **事件/完成量（Completion）**：一个线程等待另一个线程完成某项操作
5. **互斥锁 + 条件变量**：经典的同步组合
6. **管道/消息队列**：进程间同步的常用方式

</details>

17. 互斥锁与自旋锁有何区别？

<details>
<summary>点击查看答案</summary>

| 特性 | 互斥锁（Mutex） | 自旋锁（Spinlock） |
|------|----------------|-------------------|
| **等待方式** | **睡眠等待**：获取不到锁时，线程进入睡眠状态，让出CPU | **忙等待**：获取不到锁时，线程在循环中不断检查锁状态，不释放CPU |
| **CPU消耗** | 等待时不消耗CPU | 等待时**持续消耗CPU**（忙轮询） |
| **适用场景** | 临界区执行时间**较长**，线程可能长时间持有锁 | 临界区执行时间**极短**，锁持有时间很短 |
| **上下文切换** | 有线程挂起/唤醒的开销（上下文切换开销较大） | 无上下文切换开销 |
| **实现层级** | 通常在用户空间实现（基于系统调用futex） | 通常在内核空间实现（依赖CPU原子指令） |
| **可递归** | 一般不可递归（也有递归锁变体） | 不可递归（可能导致死锁） |
| **多处理器** | 线程可被调度到其他CPU上运行 | 线程独占CPU等待，适合SMP多处理器环境 |
| **性能** | 低竞争时开销小；高竞争时线程切换开销大 | 低竞争时性能好（无切换开销）；高竞争时浪费CPU |
| **优先级反转** | 可能出现优先级反转问题（可通过优先级继承解决） | 不涉及优先级反转 |
| **内核中的使用** | 内核中广泛使用 | **Linux内核中更常用自旋锁** |

**选择原则：**
- **用户空间、临界区较长** → 使用互斥锁
- **内核空间、临界区极短（如中断处理）** → 使用自旋锁
- **多核CPU、锁持有时间短** → 自旋锁更高效
- **单核CPU** → 自旋锁在单核上没有意义（因为自旋线程独占CPU，被锁线程无法运行），应使用互斥锁
- 在现代Linux中，用户空间的 `pthread_mutex_t` 底层使用了 `futex`（Fast Userspace muTEX），无竞争时在用户空间完成，有竞争时才进入内核睡眠

</details>

18. Linux系统中，进程和线程有什么区别？

<details>
<summary>点击查看答案</summary>

| 特性 | 进程（Process） | 线程（Thread） |
|------|----------------|---------------|
| **定义** | 程序的一次执行实例，资源分配的基本单位 | CPU调度的基本单位，进程内的执行流 |
| **地址空间** | 每个进程有独立的虚拟地址空间 | 同一进程内的线程共享进程的地址空间 |
| **资源** | 拥有独立的代码段、数据段、堆、文件描述符、信号处理等 | 共享进程的代码、数据、堆、文件描述符，拥有独立的栈、寄存器、程序计数器 |
| **创建开销** | 大（需要复制页表、分配地址空间等） | 小（只需创建栈和少量管理结构） |
| **切换开销** | 大（需要切换页表、刷新TLB、保存/恢复大量上下文） | 小（只需保存/恢复少量寄存器和栈指针） |
| **通信方式** | 需要IPC机制（管道、共享内存、消息队列等） | 直接读写共享变量即可通信 |
| **健壮性** | 一个进程崩溃通常不影响其他进程 | 一个线程崩溃可能导致整个进程退出 |
| **安全性** | 进程间内存隔离，更安全 | 线程间共享内存，需要注意同步 |
| **系统调用** | `fork()`, `exec()`, `_exit()`, `wait()` | `pthread_create()`, `pthread_exit()`, `pthread_join()` |
| **关系** | 可以包含多个线程 | 不能脱离进程独立存在 |

**Linux中线程的特殊性：**
- Linux中线程本质上是一种特殊的进程，通过 `clone()` 系统调用创建
- 线程之间共享地址空间，使用 `CLONE_VM | CLONE_FS | CLONE_FILES` 等标志
- Linux的线程实现使用NPTL（Native POSIX Thread Library）
- 内核调度的最小单位是**任务（task）**，Linux对进程和线程不作严格区分
- `pthread_create()` 底层调用 `clone()` 系统调用

**适用场景：**
- **多进程**：需要独立性、安全性要求高、每个任务占用资源较多（如Web服务器每个连接fork一个进程）
- **多线程**：频繁通信、共享数据、创建/销毁频繁、性能要求高（如GUI程序、实时数据处理）

</details>

19. tcp连接建立的时候3次握手，断开连接的4次挥手的具体过程

<details>
<summary>点击查看答案</summary>

**TCP三次握手（Three-Way Handshake）— 建立连接：**

```
客户端                                      服务器
  |                                           |
  |  ---- (1) SYN, seq=x ----------------->  |  客户端发送SYN，进入SYN_SENT状态
  |                                           |  服务器收到SYN，进入SYN_RCVD状态
  |  <--- (2) SYN+ACK, seq=y, ack=x+1 ----  |  服务器回复SYN+ACK
  |                                           |
  |  ---- (3) ACK, seq=x+1, ack=y+1 ------>  |  客户端发送ACK，进入ESTABLISHED状态
  |                                           |  服务器收到ACK，进入ESTABLISHED状态
  |            连接建立完成                      |
```

**详细过程：**
1. **第一次握手**：客户端发送SYN报文（SYN=1, seq=x），表示请求建立连接。客户端进入 `SYN_SENT` 状态
2. **第二次握手**：服务器收到SYN后，回复SYN+ACK报文（SYN=1, ACK=1, seq=y, ack=x+1）。服务器进入 `SYN_RCVD` 状态
3. **第三次握手**：客户端收到SYN+ACK后，发送ACK报文（ACK=1, seq=x+1, ack=y+1）。双方都进入 `ESTABLISHED` 状态

**TCP四次挥手（Four-Way Handshake）— 断开连接：**

```
客户端                                      服务器
  |                                           |
  |  ---- (1) FIN, seq=u ------------------>  |  客户端发送FIN，进入FIN_WAIT_1
  |                                           |  服务器收到FIN，进入CLOSE_WAIT
  |  <--- (2) ACK, ack=u+1 ----------------  |  服务器回复ACK
  |                                           |
  |       此时服务器仍可向客户端发送数据         |
  |                                           |
  |  <--- (3) FIN, seq=w -------------------  |  服务器发送FIN，进入LAST_ACK
  |                                           |
  |  ---- (4) ACK, ack=w+1 ---------------->  |  客户端回复ACK，进入TIME_WAIT
  |                                           |  服务器收到ACK，进入CLOSED
  |   等待2MSL后进入CLOSED                      |
```

**详细过程：**
1. **第一次挥手**：客户端发送FIN报文（FIN=1, seq=u），表示不再发送数据，进入 `FIN_WAIT_1` 状态
2. **第二次挥手**：服务器收到FIN后，回复ACK确认（ACK=1, ack=u+1），进入 `CLOSE_WAIT` 状态。客户端收到ACK后进入 `FIN_WAIT_2` 状态。此时服务器仍可向客户端发送数据（半关闭状态）
3. **第三次挥手**：服务器数据发送完毕后，发送FIN报文（FIN=1, seq=w），进入 `LAST_ACK` 状态
4. **第四次挥手**：客户端收到FIN后，回复ACK确认（ACK=1, ack=w+1），然后进入 `TIME_WAIT` 状态，等待 **2MSL（Maximum Segment Lifetime）** 后进入 `CLOSED` 状态。服务器收到ACK后立即进入 `CLOSED` 状态

**TIME_WAIT状态的作用（2MSL等待）：**
1. **确保最后一个ACK能到达服务器**：如果ACK丢失，服务器会重传FIN，客户端可以重发ACK
2. **确保旧连接的报文在网络中消逝**：防止旧连接的延迟报文被新连接错误接收
3. MSL通常为30-120秒，2MSL即60-240秒

</details>

20. TCP为什么需要3次握手？

<details>
<summary>点击查看答案</summary>

TCP需要三次握手的根本目的是**确认双方的收发能力都正常**，确保连接可靠建立。

**详细分析：**

1. **第一次握手**（客户端→服务器）：
   - 客户端确认：服务器的**接收能力**正常
   - 服务器确认：客户端的**发送能力**正常

2. **第二次握手**（服务器→客户端）：
   - 客户端确认：服务器的**发送能力**正常
   - 服务器确认：客户端的**接收能力**正常

3. **第三次握手**（客户端→服务器）：
   - 服务器确认：客户端的**接收能力**正常
   - 这也是对第二次握手中SYN的确认

**为什么不能两次握手？**

- 如果只有两次握手（没有第三次ACK），服务器无法确认客户端的接收能力
- 可能导致**历史重复连接**的建立：网络中延迟的旧SYN报文到达服务器，服务器以为是新连接并分配资源，但客户端不会响应（因为不是它发送的），造成服务器资源浪费
- 两次握手无法防止已失效的连接请求被服务器错误接受
- 三次握手是**最小的可靠连接建立次数**

**三次握手的核心价值：**
- 同步双方的初始序列号（ISN），确保数据可靠传输
- 确认双方的收发能力都正常
- 防止历史重复连接的建立，避免资源浪费
- 实现连接的双向确认

</details>

21. tcp和udp的区别

<details>
<summary>点击查看答案</summary>

| 特性 | TCP | UDP |
|------|-----|-----|
| **连接性** | 面向连接（需要建立连接） | 无连接 |
| **可靠性** | 可靠传输（确认、重传、排序） | 不可靠传输（尽最大努力交付） |
| **传输方式** | 面向字节流 | 面向报文 |
| **传输效率** | 较低（有确认、重传等机制） | 较高（无额外控制机制） |
| **首部开销** | 20字节（最小） | 8字节 |
| **通信模式** | 点对点（一对一） | 支持一对一、一对多、多对多、多对一 |
| **流量控制** | 有（滑动窗口机制） | 无 |
| **拥塞控制** | 有（慢启动、拥塞避免等） | 无 |
| **适用场景** | 文件传输、网页浏览、邮件等可靠性要求高的场景 | 视频直播、DNS查询、在线游戏、VoIP等实时性要求高的场景 |
| **编程模型** | listen/accept连接模型 | 直接sendto/recvfrom |
| **序号机制** | 有序号，保证数据按序到达 | 无序号，不保证顺序 |
| **超时重传** | 有超时重传机制 | 无 |
| **TCP的包结构** | 有源端口、目的端口、序号、确认号、窗口大小等字段 | 仅源端口、目的端口、长度、校验和 |
| **缓冲方式** | 发送和接收都有缓冲区 | 每个UDP报文独立处理 |
| **数据边界** | 无边界（字节流，需要应用层自己界定消息边界） | 有边界（保留报文边界） |

**选择原则：**
- 需要可靠传输、数据完整性 → TCP
- 需要低延迟、可容忍少量丢包 → UDP
- 需要广播/组播 → UDP
- 需要传输大量数据 → TCP

</details>

22. Linux网络编程（TCP和UDP）的一般步骤。

<details>
<summary>点击查看答案</summary>

**TCP服务器编程步骤：**

```c
// 1. 创建套接字
int sockfd = socket(AF_INET, SOCK_STREAM, 0);

// 2. 设置地址复用（可选，解决端口复用问题）
int opt = 1;
setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

// 3. 绑定地址和端口
struct sockaddr_in server_addr;
server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
server_addr.sin_addr.s_addr = htonl(INADDR_ANY);
bind(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr));

// 4. 监听
listen(sockfd, 128);

// 5. 接受客户端连接
struct sockaddr_in client_addr;
socklen_t len = sizeof(client_addr);
int connfd = accept(sockfd, (struct sockaddr *)&client_addr, &len);

// 6. 收发数据
recv(connfd, buf, sizeof(buf), 0);
send(connfd, buf, strlen(buf), 0);

// 7. 关闭连接
close(connfd);
close(sockfd);
```

**TCP客户端编程步骤：**

```c
// 1. 创建套接字
int sockfd = socket(AF_INET, SOCK_STREAM, 0);

// 2. 连接服务器
struct sockaddr_in server_addr;
server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
server_addr.sin_addr.s_addr = inet_addr("192.168.1.100");
connect(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr));

// 3. 收发数据
send(sockfd, buf, strlen(buf), 0);
recv(sockfd, buf, sizeof(buf), 0);

// 4. 关闭连接
close(sockfd);
```

**UDP服务器编程步骤：**

```c
// 1. 创建套接字
int sockfd = socket(AF_INET, SOCK_DGRAM, 0);

// 2. 绑定地址和端口
struct sockaddr_in server_addr;
server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
server_addr.sin_addr.s_addr = htonl(INADDR_ANY);
bind(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr));

// 3. 收发数据
struct sockaddr_in client_addr;
socklen_t len = sizeof(client_addr);
recvfrom(sockfd, buf, sizeof(buf), 0, (struct sockaddr *)&client_addr, &len);
sendto(sockfd, buf, strlen(buf), 0, (struct sockaddr *)&client_addr, len);

// 4. 关闭套接字
close(sockfd);
```

**UDP客户端编程步骤：**

```c
// 1. 创建套接字
int sockfd = socket(AF_INET, SOCK_DGRAM, 0);

// 2. 直接收发数据（无需connect）
struct sockaddr_in server_addr;
server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
server_addr.sin_addr.s_addr = inet_addr("192.168.1.100");
sendto(sockfd, buf, strlen(buf), 0, (struct sockaddr *)&server_addr, sizeof(server_addr));
recvfrom(sockfd, buf, sizeof(buf), 0, NULL, NULL);

// 3. 关闭套接字
close(sockfd);
```

**总结流程对比：**

| 步骤 | TCP服务器 | TCP客户端 | UDP服务器 | UDP客户端 |
|------|----------|----------|----------|----------|
| 1 | socket() | socket() | socket() | socket() |
| 2 | bind() | — | bind() | — |
| 3 | listen() | connect() | — | — |
| 4 | accept() | send/recv | recvfrom/sendto | sendto/recvfrom |
| 5 | send/recv | close() | close() | close() |
| 6 | close() | | | |

</details>

23. TCP的重发机制是怎么实现的？

<details>
<summary>点击查看答案</summary>

**TCP重传机制的实现：**

TCP通过**确认应答（ACK）** 和**超时重传**机制来保证数据可靠传输。

**1. 超时重传（Timeout Retransmission）**

- TCP发送数据后启动一个**重传定时器（Retransmission Timer）**
- 如果在定时器超时之前收到对应数据的ACK确认，则取消定时器，继续发送后续数据
- 如果定时器超时仍未收到ACK，则**重新发送**该数据段
- 超时时间通过**RTO（Retransmission TimeOut）** 来设定

**RTO的计算（基于RTT）：**
```
RTT（Round Trip Time）：数据从发送到收到确认的往返时间

SRTT = (1 - α) × SRTT + α × RTT     （加权移动平均，α通常为0.125）
RTTVAR = (1 - β) × RTTVAR + β × |SRTT - RTT|  （β通常为0.25）
RTO = SRTT + 4 × RTTVAR

（RFC 6298）
```
- RTT的测量：通过时间戳选项（TCP Timestamps）或精确计时器
- RTO有最小值和最大值限制

**2. 快速重传（Fast Retransmit）**

- 发送方连续收到**3个重复ACK（Duplicate ACK）** 时，立即重传丢失的报文段，无需等待超时
- 3个重复ACK表示收到了3个该报文段之后的数据，强烈暗示该报文段已丢失
- 比超时重传更快，减少了不必要的等待时间

**3. SACK（Selective Acknowledgment，选择性确认）**

- TCP首部的SACK选项允许接收方告知发送方哪些数据段已收到
- 发送方只需重传真正丢失的数据段，而不必重传之后已经成功接收的数据
- 通过TCP选项中的SACK块来实现
- 有效减少了不必要的重传

**4. 重复SACK（D-SACK）**
- 基于SACK扩展，用于通知发送方哪些数据被重复接收
- 帮助发送方判断是ACK丢失还是网络重复导致的重传
- 有助于更准确地估算RTT和调整RTO

**重传机制的整体工作流程：**
1. 发送方按序发送数据段，每个数据段记录序号和发送时间
2. 接收方收到数据后发送ACK确认（累积确认或选择确认）
3. 发送方维护重传定时器
4. 收到ACK则确认数据已送达
5. 超时或收到3个重复ACK则触发重传
6. 超时后采用指数退避（Exponential Backoff）策略调整RTO

</details>

24. 流量控制和拥塞控制的实现机制

<details>
<summary>点击查看答案</summary>

**一、流量控制（Flow Control）**

**目的：** 防止发送方发送速度过快，导致接收方来不及处理（接收缓冲区溢出）。

**实现机制：滑动窗口（Sliding Window）**
- 接收方在TCP报文的**窗口字段（Window Size）** 中告知发送方自己的**接收窗口（rwnd）** 大小
- 发送方的发送窗口不能超过接收方通告的窗口大小
- 窗口大小为0时，发送方暂停发送数据，并启动**持续计时器（Persist Timer）**，定期发送窗口探测报文

**工作流程：**
1. 接收方在ACK报文中通告当前接收窗口大小（rwnd）
2. 发送方确保已发送但未确认的数据量 ≤ rwnd
3. 接收方通过读取数据来增加可用窗口
4. 如果接收方处理慢，通告较小的窗口甚至为0的窗口
5. 发送方据此调整发送速率

**二、拥塞控制（Congestion Control）**

**目的：** 防止网络中注入过多的数据导致路由器队列溢出、丢包等网络拥塞问题。

**核心变量：**
- **cwnd（Congestion Window）**：拥塞窗口，发送方维护
- **ssthresh（Slow Start Threshold）**：慢启动阈值
- **实际发送窗口 = min(rwnd, cwnd)**

**四种拥塞控制算法：**

**1. 慢启动（Slow Start）**
- cwnd初始值为1个MSS（最大报文段长度），每收到一个ACK，cwnd翻倍（指数增长）
- cwnd达到ssthresh后转入拥塞避免阶段
- 目的：快速探测网络容量

**2. 拥塞避免（Congestion Avoidance）**
- cwnd达到ssthresh后，每经过一个RTT，cwnd增加1个MSS（线性增长）
- 目的：谨慎地增加发送量，避免网络拥塞

**3. 快重传（Fast Retransmit）**
- 收到3个重复ACK后，立即重传丢失的报文段
- 同时将ssthresh设为当前cwnd/2

**4. 快恢复（Fast Recovery）**
- 快重传后，将cwnd减半（而非降为1），然后直接进入拥塞避免阶段
- 每收到一个重复ACK，cwnd += 1 MSS（因为每收到一个重复ACK说明有一个数据包离开了网络）

</details>

25. 简单说明TCP中常见滑动窗口算法、延迟确认算法、Nagle算法、Karn算法、拥塞控制算法（Reno算法、Cubic、BBR）的作用

<details>
<summary>点击查看答案</summary>

**1. 滑动窗口算法（Sliding Window）**
- TCP可靠传输的核心机制
- 发送方维护一个发送窗口，窗口内的数据可以连续发送无需等待确认
- 窗口大小由接收方的通告窗口（rwnd）和网络拥塞窗口（cwnd）共同决定
- 窗口随ACK的到达而滑动，实现流量控制和提高传输效率
- 避免了简单的停等协议（发一等一）的低效问题

**2. 延迟确认算法（Delayed ACK）**
- 接收到数据后不立即发送ACK，而是延迟一段时间（通常40ms以内或每收到2个报文段发送一次ACK）
- 可以将ACK与数据报文合并发送，减少网络上的小报文数量
- 如果延迟时间内有数据需要发送，则ACK随数据一起发送（捎带确认）
- 降低了网络拥塞，提高了带宽利用率
- 但如果数据量大且规律性强，延迟确认可能导致不必要的等待

**3. Nagle算法**
- 作用：减少网络中的小数据包（Tiny Segment）数量，缓解网络拥塞
- 规则：
  1. 如果发送缓冲区有数据且能构成一个完整报文段（≥MSS），立即发送
  2. 如果发送缓冲区数据不足一个MSS，则等待，直到收到前一个报文段的ACK或者缓冲区数据凑够MSS时再发送
  3. 有未确认的数据时，小数据会被缓冲
- 典型应用：Telnet、SSH等交互式应用
- 注意：Nagle算法与延迟确认可能导致40ms延迟（延迟ACK等Nagle的数据，Nagle等延迟ACK），可通过 `TCP_NODELAY` 选项禁用Nagle

**4. Karn算法**
- 解决RTT测量中重传报文的歧义问题
- 问题：如果一个数据段被重传，收到ACK时无法判断该ACK是对原始发送的确认还是对重传的确认
- Karn算法：**被重传的报文不参与RTT的计算**
- 对重传成功的报文，使用定时器指数退避来调整RTO
- 改进（Jacobson/Karels算法）：结合时间戳选项，可以精确测量RTT，解决了Karn算法无法采样的问题

**5. Reno算法（TCP Reno）**
- 经典的拥塞控制算法，在TCP Tahoe基础上引入**快恢复**
- 慢启动：cwnd指数增长
- 拥塞避免：cwnd线性增长
- 快重传：3个重复ACK立即重传
- 快恢复：快重传后ssthresh = cwnd/2，cwnd = ssthresh（而非降为1），直接进入拥塞避免
- 适用于低带宽、低延迟网络
- 在高BDP（带宽延迟积）网络中性能不佳

**6. Cubic算法**
- Linux内核的**默认拥塞控制算法**（自Linux 2.6.19起）
- 使用三次函数（Cubic Function）来调整cwnd
- cwnd的增长速度与上次丢包时的窗口大小有关，能够更快地恢复到之前的最优值
- 对高BDP网络和高带宽网络表现优异
- 公式：W(t) = C(t-K)³ + Wmax，其中Wmax是上次丢包时的cwnd，K是恢复到Wmax所需的时间
- 与丢包率无关，更稳定，适合长距离高带宽网络

**7. BBR算法（Bottleneck Bandwidth and RTT）**
- Google开发的拥塞控制算法（Linux 4.9+引入）
- **基于模型**：不是基于丢包，而是通过测量瓶颈带宽（BtlBw）和最小RTT（RTprop）来建模
- 核心目标：找到最大带宽和最小延迟的平衡点（BDP点）
- 不依赖丢包信号来判断拥塞
- 适用于高带宽、高延迟（长距离）网络和有一定丢包率的网络
- 能显著降低延迟并提高吞吐量
- BBRv2进一步改进了公平性和与传统TCP的共存性

</details>

26. 简单描述TCP拥塞控制的四个核心阶段（慢启动、拥塞避免、快重传、快恢复）

<details>
<summary>点击查看答案</summary>

**TCP拥塞控制的四个核心阶段：**

**1. 慢启动（Slow Start）**
- 连接刚建立时，cwnd = 1 MSS，ssthresh设为初始值（如65535字节或系统默认值）
- 每收到一个ACK，cwnd = cwnd + 1 MSS（相当于每个RTT翻倍：1→2→4→8→16...）
- 指数增长，快速探测网络容量
- **退出条件**：cwnd ≥ ssthresh → 进入拥塞避免；检测到拥塞 → 进入快重传/快恢复

**2. 拥塞避免（Congestion Avoidance）**
- 当cwnd达到ssthresh后进入此阶段
- 每经过一个RTT，cwnd += 1 MSS（线性增长，加法增加）
- 每收到一个ACK，cwnd增加 1/cwnd（一个RTT后总共增加1MSS）
- 更谨慎地增加窗口大小
- **退出条件**：检测到拥塞（3个重复ACK或超时）

**3. 快重传（Fast Retransmit）**
- 当发送方收到**3个重复ACK**时，立即重传丢失的报文段
- 不必等待超时定时器到期
- 同时将ssthresh = max(cwnd/2, 2*MSS)
- **目的**：快速恢复丢失的数据包，减少不必要的等待

**4. 快恢复（Fast Recovery）**
- 快重传后执行（TCP Reno）
- 将cwnd = ssthresh（而非慢启动的1 MSS）
- 每收到一个重复ACK，cwnd += 1 MSS
- 收到新的ACK（非重复ACK）后，cwnd = ssthresh，进入拥塞避免阶段
- **与TCP Tahoe的区别**：Tahoe在快重传后直接将cwnd降为1，重新进入慢启动

**整体流程图：**
```
       慢启动（指数增长）
          ↓ cwnd >= ssthresh
       拥塞避免（线性增长）
          ↓ 检测到拥塞
     ┌─────────────────┐
     │  3个重复ACK     │ 超时
     │  → 快重传       │ → ssthresh = cwnd/2
     │  → 快恢复       │ → cwnd = 1 MSS
     │  → cwnd减半     │ → 重新慢启动
     │  → 拥塞避免     │
     └─────────────────┘
```

</details>

27. 什么是IO复用？IO复用epoll、poll和select的区别？

<details>
<summary>点击查看答案</summary>

**什么是IO复用：**

IO复用（I/O Multiplexing）是指内核提供的一种机制，允许**单个线程（进程）同时监听多个文件描述符（FD）的I/O事件**。当任何一个或多个FD就绪（可读、可写或异常）时，内核通知应用程序，应用程序再进行实际的I/O操作。这样可以用一个线程管理大量的网络连接，而不需要为每个连接创建一个线程。

**主要的IO复用机制：select、poll、epoll**

**select：**
```c
int select(int nfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```
- 使用位图（`fd_set`）来表示关注的文件描述符集合
- 每次调用需要将fd_set从用户态拷贝到内核态
- 内核遍历所有fd检查就绪状态（O(n)复杂度）
- 返回后需要用户遍历所有fd来确定哪些就绪
- **最大限制**：默认最多监听1024个fd（FD_SETSIZE）
- 每次调用前需要重新设置fd_set（因为select会修改它）
- 可移植性最好，所有Unix系统都支持

**poll：**
```c
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```
- 使用`pollfd`数组代替位图，不受FD_SETSIZE限制
- 每次调用同样需要将数据从用户态拷贝到内核态
- 内核同样遍历所有fd检查就绪状态（O(n)复杂度）
- 返回后需要遍历所有fd确定就绪的fd
- 不需要每次重新设置监控的fd
- 没有最大文件描述符数量限制
- 可移植性较好

**epoll：**
```c
// 1. 创建epoll实例
int epfd = epoll_create(int size);

// 2. 注册/修改/删除监控的fd
struct epoll_event ev;
ev.events = EPOLLIN;
ev.data.fd = fd;
epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &ev);  // 添加
epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);  // 修改
epoll_ctl(epfd, EPOLL_CTL_DEL, fd, &ev);  // 删除

// 3. 等待事件就绪
struct epoll_event events[MAX_EVENTS];
int nfds = epoll_wait(epfd, events, MAX_EVENTS, timeout);
```
- 使用**事件驱动**模型：通过`epoll_ctl`注册fd，内核通过回调机制将就绪的fd加入就绪链表
- `epoll_wait` 只返回就绪的fd，无需遍历所有fd（O(1)就绪事件获取，O(n)仅针对就绪事件）
- 不需要每次将fd集合从用户态拷贝到内核态（只在`epoll_ctl`时拷贝一次）
- 支持两种触发模式：
  - **LT（Level Triggered，默认）**：只要fd就绪就持续通知（类似select/poll）
  - **ET（Edge Triggered）**：仅在状态变化时通知一次，性能更高但编程更复杂
- 适合处理大量连接但活跃度不高的场景（如Web服务器）
- 仅支持Linux

**三者对比：**

| 特性 | select | poll | epoll |
|------|--------|------|-------|
| 数据结构 | 位图（fd_set） | pollfd数组 | 红黑树+就绪链表 |
| 最大fd数 | 1024 | 无限制 | 无限制 |
| fd拷贝 | 每次调用都拷贝 | 每次调用都拷贝 | 仅注册时拷贝 |
| 就绪检测 | O(n)遍历 | O(n)遍历 | O(1)回调 |
| 返回结果 | 修改fd_set，需遍历 | 返回就绪数组 | 仅返回就绪事件 |
| 触发方式 | 水平触发 | 水平触发 | LT/ET |
| 可移植性 | 所有Unix | 大多数Unix | 仅Linux |
| 性能（大量fd） | 差 | 中等 | 优 |

</details>

28. TCP/IP五层网络和ISO七层网络分别有哪些？

<details>
<summary>点击查看答案</summary>

**TCP/IP五层模型：**

| 层次 | 名称 | 典型协议/设备 |
|------|------|-------------|
| 第5层 | **应用层（Application Layer）** | HTTP、FTP、SMTP、DNS、SSH、Telnet、DHCP、SNMP、NTP |
| 第4层 | **传输层（Transport Layer）** | TCP、UDP |
| 第3层 | **网络层（Internet Layer）** | IP（IPv4/IPv6）、ICMP、ARP、RARP、OSPF、BGP |
| 第2层 | **数据链路层（Data Link Layer）** | 以太网（Ethernet）、PPP、ARP（也可归为网络层）|
| 第1层 | **物理层（Physical Layer）** | 光纤、双绞线、无线电波、比特流传输 |

**ISO七层模型（OSI参考模型）：**

| 层次 | 名称 | 典型协议/功能 |
|------|------|-------------|
| 第7层 | **应用层（Application Layer）** | HTTP、FTP、SMTP、DNS、SNMP、Telnet |
| 第6层 | **表示层（Presentation Layer）** | 数据格式转换、加密/解密、压缩（如SSL/TLS、JPEG、ASCII） |
| 第5层 | **会话层（Session Layer）** | 会话建立/管理/终止（如NetBIOS、RPC） |
| 第4层 | **传输层（Transport Layer）** | TCP、UDP，端到端可靠传输、流量控制 |
| 第3层 | **网络层（Network Layer）** | IP、ICMP、路由选择、逻辑寻址 |
| 第2层 | **数据链路层（Data Link Layer）** | 帧传输、差错检测、MAC寻址（如以太网） |
| 第1层 | **物理层（Physical Layer）** | 比特流传输、电气信号、接口定义 |

**两者的对应关系：**

```
ISO七层模型        TCP/IP五层模型
应用层      ←→      应用层
表示层      ←→      应用层（合并）
会话层      ←→      应用层（合并）
传输层      ←→      传输层
网络层      ←→      网络层
数据链路层   ←→      数据链路层
物理层      ←→      物理层
```

**区别说明：**
- OSI七层模型是**理论模型**（ISO制定），TCP/IP五层模型是**实际使用的模型**
- TCP/IP模型将OSI的上三层合并为应用层
- TCP/IP模型更实用，是互联网的实际标准
- OSI模型更注重概念和理论完整性

</details>

29. Linux TCP 服务器编程中，socket() 和 accept() 函数的返回值区别是什么？如何理解？

<details>
<summary>点击查看答案</summary>

**socket() 返回值：**
```c
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
```
- 返回一个**监听套接字（Listening Socket）** 的文件描述符
- 该套接字用于 `bind()`、`listen()` 和服务器端的初始化
- **不直接用于数据传输**，只用于接收新的客户端连接
- 一个服务器只需要一个监听套接字
- 通过 `accept()` 接受新连接后，产生新的连接套接字用于实际通信

**accept() 返回值：**
```c
int connfd = accept(sockfd, (struct sockaddr *)&client_addr, &len);
```
- 返回一个**已连接套接字（Connected Socket）** 的文件描述符
- 该套接字**专门用于与特定客户端进行数据收发**
- 每调用一次 `accept()` 返回一个新fd，对应一个客户端连接
- 通过返回的 `connfd` 使用 `send()`/`recv()` 与客户端通信
- 客户端的地址信息通过参数返回

**两者的关系和理解：**

```
socket() → bind() → listen() → accept() → recv()/send()
   |                    |           |              |
  监听fd              监听fd     连接fd(新)     用连接fd通信
  (sockfd)           (sockfd)   (connfd)       (connfd)
```

- `socket()` 创建的fd是服务器的"总入口"，类似于餐厅的前台/接待
- `accept()` 返回的fd是与具体客户端通信的"专属通道"，类似于服务员为每桌客人服务
- 监听套接字和连接套接字的区别：

| 特性 | socket()返回的监听fd | accept()返回的连接fd |
|------|---------------------|---------------------|
| 用途 | 监听和接受新连接 | 与特定客户端收发数据 |
| 数量 | 服务器只有一个 | 每个客户端一个 |
| 能否收发数据 | 不能直接收发数据 | 可以直接收发数据 |
| 调用流程 | bind→listen→accept | recv/send→close |

</details>

30. 网络应用程序设计模型（ C/S 和 B/S ）优缺点？

<details>
<summary>点击查看答案</summary>

**C/S（Client/Server，客户端/服务器）模型：**

**优点：**
- **性能较高**：客户端可以承担部分计算和数据处理任务，减轻服务器负担
- **交互体验好**：客户端可以是专门开发的桌面应用，界面和功能更丰富、响应更快
- **安全性较高**：可以采用更复杂的安全机制，客户端可以缓存数据
- **网络通信量小**：客户端可进行本地数据缓存，减少网络传输
- **协议灵活**：可以使用自定义协议，通信效率高
- **离线支持**：部分功能可以在离线状态下使用

**缺点：**
- **开发维护成本高**：需要分别开发和维护客户端和服务端
- **部署升级困难**：每次更新需要用户重新安装客户端
- **跨平台兼容性差**：不同操作系统需要开发不同版本的客户端
- **用户安装门槛**：需要用户下载安装客户端软件
- **版本碎片化**：不同版本客户端可能导致兼容性问题

**典型应用：** QQ、微信、Outlook、FTP客户端、SSH客户端、数据库客户端

**B/S（Browser/Server，浏览器/服务器）模型：**

**优点：**
- **部署维护方便**：客户端只需浏览器，无需安装，升级只改服务器端
- **跨平台**：所有支持标准浏览器的设备都可使用
- **开发效率高**：前端可使用HTML/CSS/JavaScript统一开发
- **用户友好**：无需安装，通过浏览器直接访问
- **版本统一**：所有用户使用同一版本
- **天然支持移动端**：手机浏览器可直接访问

**缺点：**
- **性能受限**：大部分计算在服务器端，交互体验不如C/S
- **依赖网络**：基本不支持离线使用
- **安全性挑战**：数据和逻辑暴露在浏览器端，面临更多安全风险
- **功能受限**：受浏览器沙箱限制，无法访问本地硬件资源
- **服务器压力大**：所有业务逻辑和计算都在服务器端完成
- **界面表现力有限**：虽然有H5/CSS3等增强，但仍不如原生客户端

**典型应用：** 淘宝、京东等电商网站、Gmail、百度网盘网页版、各类管理后台

| 对比维度 | C/S | B/S |
|---------|-----|-----|
| 客户端 | 专用客户端软件 | 浏览器 |
| 部署 | 需安装 | 无需安装 |
| 升级 | 需逐台更新 | 服务器端统一更新 |
| 跨平台 | 差（需多平台版本） | 好（浏览器标准化） |
| 性能 | 较高 | 相对较低 |
| 交互体验 | 丰富 | 受浏览器限制 |
| 安全性 | 较高 | 较低 |
| 开发成本 | 较高 | 较低 |

</details>

31. 画出：以太网帧、 IP数据报、 TCP数据报三者相互关系。

<details>
<summary>点击查看答案</summary>

**三者是层层封装的关系（从外到内）：**

```
以太网帧（Ethernet Frame）
┌──────────────────────────────────────────────────┐
│ 以太网帧头 │      IP数据报（IP Datagram）     │ FCS │
│ (14字节)  │ ┌──────────────────────────────┐ │(4B) │
│           │ │ IP头 │   TCP数据报             │ │     │
│           │ │(20B) │ ┌────────────────────┐ │ │     │
│           │ │      │ │TCP头│   应用数据     │ │ │     │
│           │ │      │ │(20B)│ (Payload)     │ │ │     │
│           │ │      │ └────────────────────┘ │ │     │
│           │ └──────────────────────────────┘ │     │
└──────────────────────────────────────────────────┘
```

**详细结构：**

**以太网帧（Ethernet Frame）：**
```
┌──────────┬──────────┬─────────────┬─────────┬─────┐
│ 目的MAC  │ 源MAC    │  类型字段   │ IP数据报 │ FCS │
│ (6字节)  │ (6字节)  │  (2字节)    │(46~1500B)│(4B) │
└──────────┴──────────┴─────────────┴─────────┴─────┘
```

**IP数据报（IP Datagram）：**
```
┌───────────────────────────────┬────────────┬─────────┐
│ IP头(20~60字节)               │            │         │
│ 版本│头长│服务类型│总长度     │ TCP数据报   │ IP选项  │
│ 标识│标志│片偏移  │TTL│协议  │ (Payload)  │(可选)   │
│ 源IP地址                       │            │         │
│ 目的IP地址                     │            │         │
└───────────────────────────────┴────────────┴─────────┘
```

**TCP数据报（TCP Segment）：**
```
┌──────────────────────────────┬───────────────────┐
│ TCP头(20~60字节)             │                   │
│ 源端口(2B) │ 目的端口(2B)     │                   │
│ 序列号(4B)                   │   应用层数据       │
│ 确认号(4B)                   │   (Payload)       │
│ 数据偏移│保留│标志位(URG/ACK/PSH/RST/SYN/FIN) │  │
│ 窗口大小(2B)                 │                   │
│ 校验和(2B) │ 紧急指针(2B)    │                   │
│ TCP选项(可选)                 │                   │
└──────────────────────────────┴───────────────────┘
```

**封装过程（发送数据时）：**
```
应用数据 → 加TCP头（传输层） → 加IP头（网络层） → 加以太网帧头和帧尾（数据链路层） → 转为比特流发送（物理层）
```

**解封装过程（接收数据时）：**
```
比特流 → 去帧头帧尾（数据链路层） → 去IP头（网络层） → 去TCP头（传输层） → 交给应用层
```

</details>

32. 常见网络通信协议有哪些？（ ARP、 ICMP、 ...）各个协议的作用是什么？

<details>
<summary>点击查看答案</summary>

**常见网络通信协议及其作用：**

| 协议 | 全称 | 层次 | 作用 |
|------|------|------|------|
| **ARP** | Address Resolution Protocol | 网络层/链路层 | 将IP地址解析为MAC地址。发送数据时查询目标IP对应的MAC地址 |
| **RARP** | Reverse ARP | 网络层/链路层 | 将MAC地址解析为IP地址（如无盘工作站获取IP，已被DHCP取代） |
| **ICMP** | Internet Control Message Protocol | 网络层 | 用于网络诊断和错误报告。如ping使用ICMP回显请求/应答，traceroute使用ICMP超时消息 |
| **IP** | Internet Protocol | 网络层 | 负责数据包的路由和寻址，提供无连接、不可靠的数据传输 |
| **TCP** | Transmission Control Protocol | 传输层 | 面向连接的可靠传输协议，提供流量控制、拥塞控制、数据排序和确认 |
| **UDP** | User Datagram Protocol | 传输层 | 无连接的不可靠传输协议，简单高效，适用于实时应用 |
| **DNS** | Domain Name System | 应用层 | 域名解析协议，将域名转换为IP地址 |
| **HTTP** | HyperText Transfer Protocol | 应用层 | 超文本传输协议，Web浏览的基础协议（端口80） |
| **HTTPS** | HTTP Secure | 应用层 | 安全的HTTP协议，基于TLS/SSL加密（端口443） |
| **FTP** | File Transfer Protocol | 应用层 | 文件传输协议（端口20/21），支持上传下载 |
| **TFTP** | Trivial FTP | 应用层 | 简单文件传输协议（端口69），基于UDP，用于简单文件传输 |
| **SSH** | Secure Shell | 应用层 | 安全的远程登录协议（端口22），替代Telnet |
| **Telnet** | Teletype Network | 应用层 | 远程登录协议（端口23），明文传输，不安全 |
| **SMTP** | Simple Mail Transfer Protocol | 应用层 | 简单邮件传输协议（端口25），用于发送邮件 |
| **POP3** | Post Office Protocol v3 | 应用层 | 邮局协议第3版（端口110），用于接收邮件 |
| **IMAP** | Internet Message Access Protocol | 应用层 | 互联网邮件访问协议（端口143），比POP3功能更强 |
| **DHCP** | Dynamic Host Configuration Protocol | 应用层 | 动态主机配置协议（端口67/68），自动分配IP地址等网络配置 |
| **NTP** | Network Time Protocol | 应用层 | 网络时间协议（端口123），用于时钟同步 |
| **SNMP** | Simple Network Management Protocol | 应用层 | 简单网络管理协议（端口161/162），用于网络设备管理 |
| **BGP** | Border Gateway Protocol | 网络层 | 边界网关协议，互联网核心路由协议，AS间路由 |
| **OSPF** | Open Shortest Path First | 网络层 | 开放最短路径优先，内部网关协议（链路状态路由协议） |
| **RIP** | Routing Information Protocol | 网络层 | 路由信息协议，内部网关协议（距离矢量路由协议） |
| **IGMP** | Internet Group Management Protocol | 网络层 | 互联网组管理协议，用于IP组播成员管理 |
| **PPPoE** | PPP over Ethernet | 链路层 | 以太网上的点对点协议，ADSL拨号常用 |

</details>

33. 在浏览器输入www.baidu.com，从按下回车直到页面显示出来的通信流程

<details>
<summary>点击查看答案</summary>

**完整通信流程：**

**1. URL解析**
- 浏览器解析输入的URL：协议（https）、主机名（www.baidu.com）、端口（443）、路径（/）
- 检查URL是否合法，进行URL编码

**2. DNS域名解析**
- 浏览器缓存 → 操作系统缓存（hosts文件） → 本地DNS服务器缓存 → 根DNS服务器 → 顶级域DNS（.com） → 权威DNS服务器（baidu.com）
- 递归查询或迭代查询获取www.baidu.com的IP地址（如110.242.68.66）
- DNS使用UDP协议（端口53）

**3. TCP三次握手建立连接**
- 浏览器与Web服务器IP:443端口进行TCP三次握手
- SYN → SYN+ACK → ACK

**4. TLS握手（HTTPS）**
- 由于是https，需要建立TLS加密连接
- 客户端发送支持的加密套件列表
- 服务器返回选定的加密套件和服务器证书
- 客户端验证证书（CA机构签名链）
- 双方协商密钥（密钥交换算法）
- 建立加密通道

**5. 发送HTTP请求**
- 浏览器构造HTTP请求报文：
```
GET / HTTP/1.1
Host: www.baidu.com
User-Agent: Mozilla/5.0 ...
Accept: text/html,application/xhtml+xml ...
Connection: keep-alive
```

**6. 服务器处理请求**
- Web服务器（如Nginx/Apache）接收请求
- 解析请求，路由到对应的处理程序
- 查询数据库、执行业务逻辑
- 构造HTTP响应

**7. 服务器返回HTTP响应**
```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: xxxxx

<html>...</html>
```

**8. 浏览器解析和渲染页面**
- 解析HTML构建DOM树
- 解析CSS构建CSSOM树
- 合并构建渲染树（Render Tree）
- 布局（Layout）：计算每个节点的位置和大小
- 绘制（Paint）：将渲染树绘制到屏幕上
- 加载CSS、JavaScript、图片等子资源（每个资源可能需要新的HTTP请求）
- 执行JavaScript，可能触发DOM修改和重绘
- 页面完整显示

**9. TCP四次挥手断开连接（或保持连接）**
- 如果Connection: keep-alive则保持TCP连接
- 否则发送FIN断开连接

</details>

34. 设二进制文件test.dat中有大量二进制信息，信息结构为：消息头标志为UInt32类型，偏移0字节，长度为4字节，固定为0xFCFEFCFE，表示一个消息的开始；测试数据日期使用Char[3]类型，偏移4字节，Char[0]表示2000+年比如Char[0]=11表示2011年，Char[1]表示月,Chat[2]表示日；消息发送时间使用Int64类型，偏移7字节，长度为8字节，记录消息的发送时间为当前系统时间；消息序号使用UInt32类型，偏移15字节，长度为4字节，由软件节点自行计算序号，从1开始递增，重复使用；源节点名称使用Char[8]类型，偏移19字节，长度为8字节，记录该条消息的发送源节点名称；目的节点名称使用Char[8]类型，偏移27字节，长度为8字节，记录该条消息的接收目的点名称；校验和使用Uint32类型，偏移35字节，长度为4字节，校验和计算方式为：校验和前的所有字节的每个单字节相加；请编程将该二进制文件数据读取出来，解析出其中的测试时间、源节点及目标节点信息并以二进制形式存储到另一文件resault.bin中；

<details>
<summary>点击查看答案</summary>

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#include <time.h>

#pragma pack(push, 1)

typedef struct {
    uint32_t header;        // 偏移0,  4字节, 0xFCFEFCFE
    char     date[3];       // 偏移4,  3字节, [年-2000, 月, 日]
    int64_t  timestamp;     // 偏移7,  8字节, 发送时间戳
    uint32_t seq_num;       // 偏移15, 4字节, 消息序号
    char     src_node[8];   // 偏移19, 8字节, 源节点名称
    char     dst_node[8];   // 偏移27, 8字节, 目的节点名称
    uint32_t checksum;      // 偏移35, 4字节, 校验和
} MessageHeader;

#pragma pack(pop)

typedef struct {
    int      year;
    int      month;
    int      day;
    int64_t  timestamp;
    char     src_node[9];   // 8+1 用于存放'\0'
    char     dst_node[9];
} ParsedMessage;

uint32_t calc_checksum(const MessageHeader *hdr)
{
    const unsigned char *p = (const unsigned char *)hdr;
    uint32_t sum = 0;
    for (int i = 0; i < 35; i++) {  // 校验和前的所有字节(偏移0~34)
        sum += p[i];
    }
    return sum;
}

int main(void)
{
    FILE *fin = fopen("test.dat", "rb");
    if (!fin) {
        perror("打开test.dat失败");
        return -1;
    }

    FILE *fout = fopen("resault.bin", "wb");
    if (!fout) {
        perror("创建resault.bin失败");
        fclose(fin);
        return -1;
    }

    MessageHeader hdr;
    ParsedMessage msg;
    int msg_count = 0;

    while (fread(&hdr, sizeof(MessageHeader), 1, fin) == 1) {
        if (hdr.header != 0xFCFEFCFE) {
            continue;
        }

        if (calc_checksum(&hdr) != hdr.checksum) {
            fprintf(stderr, "校验和不匹配，跳过该消息\n");
            continue;
        }

        memset(&msg, 0, sizeof(msg));

        msg.year  = 2000 + (unsigned char)hdr.date[0];
        msg.month = (unsigned char)hdr.date[1];
        msg.day   = (unsigned char)hdr.date[2];
        msg.timestamp = hdr.timestamp;

        memcpy(msg.src_node, hdr.src_node, 8);
        msg.src_node[8] = '\0';

        memcpy(msg.dst_node, hdr.dst_node, 8);
        msg.dst_node[8] = '\0';

        fwrite(&msg, sizeof(ParsedMessage), 1, fout);

        printf("消息 %d: 日期=%04d-%02d-%02d, 时间戳=%ld, 源节点=%s, 目的节点=%s\n",
               ++msg_count, msg.year, msg.month, msg.day,
               (long)msg.timestamp, msg.src_node, msg.dst_node);
    }

    printf("共解析 %d 条消息\n", msg_count);

    fclose(fin);
    fclose(fout);

    return 0;
}
```

**说明：**
- 使用 `#pragma pack(1)` 确保结构体按1字节对齐，与文件中的二进制偏移精确对应
- 读取每个消息头后，先验证头部标志是否为 `0xFCFEFCFE`，再验证校验和
- 解析出日期、时间戳、源节点和目的节点信息
- 将解析结果以二进制形式写入 `resault.bin` 文件
- `ParsedMessage` 结构体作为输出格式，包含所有解析后的可读信息

</details>

35. 写出下列数据库操作指令

<details>
<summary>点击查看答案</summary>

**a) 创建一张名为xuedao的表，包含sid, name, sex这3个字段:**

```sql
CREATE TABLE xuedao (
    sid  INT,
    name VARCHAR(50),
    sex  VARCHAR(10)
);
```

**b) 向表xuedao中存入3条相应数据:**

```sql
INSERT INTO xuedao (sid, name, sex) VALUES
(1002, 'zs', 'man'),
(1001, 'tom', 'man'),
(1003, 'jack', 'woman');
```

**c) 在表xuedao的name字段后增加一个字段age:**

```sql
ALTER TABLE xuedao ADD age INT AFTER name;
```

**d) 修改表xuedao中按sid升序排列的前三条数据的age字段的值为20:**

```sql
UPDATE xuedao SET age = 20
WHERE sid IN (
    SELECT sid FROM (
        SELECT sid FROM xuedao ORDER BY sid ASC LIMIT 3
    ) AS tmp
);
```

**e) 查询表xuedao中sid=1001记录的name与sex信息:**

```sql
SELECT name, sex FROM xuedao WHERE sid = 1001;
```

**f) 将表中sid字段修改为主键:**

```sql
ALTER TABLE xuedao ADD PRIMARY KEY (sid);
```

**g) 再创建一张score表，包含subject, grade, sid三个字段，其中sid字段为关联表xuedao的sid字段的一个外键：**

```sql
CREATE TABLE score (
    subject VARCHAR(50),
    grade   INT,
    sid     INT,
    FOREIGN KEY (sid) REFERENCES xuedao(sid)
);
```

**h) 在表score中插入数据:**

```sql
INSERT INTO score (subject, grade, sid) VALUES
('math', 80, 1001),
('pragma', 90, 1001),
('math', 70, 1002),
('pragma', 58, 1002),
('math', 50, 1003),
('pragma', 88, 1003);
```

**i) 查询zs的pragma学科成绩:**

```sql
SELECT s.grade
FROM score s
JOIN xuedao x ON s.sid = x.sid
WHERE x.name = 'zs' AND s.subject = 'pragma';
```

**j) 查询存在不及格(grade<60)的学科(subject)的学生姓名、学科名称及成绩:**

```sql
SELECT x.name, s.subject, s.grade
FROM score s
JOIN xuedao x ON s.sid = x.sid
WHERE s.grade < 60;
```

**k) 查询出xuedao表中男生与女生的平均年龄:**

```sql
SELECT sex, AVG(age) AS avg_age
FROM xuedao
GROUP BY sex;
```

**l) 查询zs参加考试的总成绩:**

```sql
SELECT x.name, SUM(s.grade) AS total_score
FROM score s
JOIN xuedao x ON s.sid = x.sid
WHERE x.name = 'zs'
GROUP BY x.name;
```

</details>
