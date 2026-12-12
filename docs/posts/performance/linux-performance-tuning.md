---
title: Linux 性能调试和优化
date: 2026-12-12
category: 性能与功耗
tags: [Linux, 性能优化, CPU, 内存, IO, 网络]
---

性能调优的第一步不是动手调参，而是用对工具找到真正的瓶颈点。这份笔记按 CPU、内存、IO、网络四大板块，系统梳理了各自的基本原理、核心性能指标、诊断工具链和实战调优方法，遇到性能问题时可以按图索骥。

## cpu

### 基本原理

#### 进程

- 进程和线程
  - 进程
    - 资源拥有的基本单位
    - task_struct: pid = tgid
  - 线程
    - 调度的基本单位
    - task_struct: pid != tgid
- 状态
  - TASK_RUNNING
    - TASK_RUNNING 并不是说进程正在运行，而是表示进程处于可运行状态

  - TASK_INTERRUPTIBLE
    - 因等待事件（比如IO事件）而进入睡眠

  - TASK_UNINTERRUPTIBLE
    - 因等待事件（比如IO事件）而进入睡眠，不可以被信号唤醒
- 调度
  - 调度策略
    - 普通调度策略
      - SCHED_NORMAL: 普通进程
      - SCHED_BATCH: 后台进程
      - SCHED_IDLE: 空闲进程
    - 实时调度策略
      - SCHED_FIFO: 高优先级的进程可以抢占低优先级的进程，而相同优先级的进程，先到先得
      - SCHED_RR: 高优先级的进程可以抢占低优先级的进程，而相同优先级的进程，轮换着来
      - SCHED_DEADLINE
  - 调度优先级
    - 实时进程: 0 ~ 99
    - 普通进程: 100 ~ 139
  - 调度器类
    - Fair
      - 常用的策略为: SCHED_NORMAL、SCHED_BATCH、SCHED_IDLE
      - 完全公平算法 -- CFS
        - CFS对应的调度策略: SCHED_NORMAL、SCHED_BATCH、SCHED_IDLE。
    - Real_Time
      - 常用的策略为: SCHED_FIFO 和 SCHED_RR
- 硬件中断处理
  
  - 关中断，处理时间很短
- 软件中断处理
  - 开中断，处理时间可以很长
  - 留意网卡软件中断的执行
- cpu上下文
  - cpu上下文: 包含cpu通用寄存器和PC指针等;
  - 进程上下文切换
    - 1、同一个进程的系统调用
      - 两次上下文切换:
    - 2、不同进程的调度切换
      - 进程上下文切换除了cpu通用寄存器、PC指针外，还包含了内核栈、全局变量、虚拟地址空间、TLB缓存切换（失效）等。
  - 线程上下文切换
  - 中断上下文切换

### 性能指标

#### cpu使用率（用得好）

- CPU 使用率，就是除了空闲时间外的其他时间占总 CPU 时间的百分比，包含: 用户cpu, 系统cpu, iowait, 硬件中断, 软件中断等。
- 相关工具
  - top
    - top的输出:
      - 🚩 默认统计最近 3 秒的平均值;
  - mpstat
    - mpstat的输出和top不一样:
      - 显示所有CPU的指标，每隔 1 秒输出一次:
        - $ mpstat -P ALL 1
  - pidstat
    - pidstat输出:
      - 显示所有进程的CPU指标，每隔 1 秒输出一次:
        - $ pidstat -u 1
  - gdb
    - 🚩 gdb调试需要中断程序运行，线上环境不允许;
  - perf
    - 实时显示占用 CPU 时钟最多的函数或者指令:

#### 实践

- 调优技巧
  - ① us cpu 占用高，说明用户态进程占用了较多cpu，着重排查应用程序本身的代码逻辑问题;
  - ② sy cpu占用高，说明内核态代码占用了较多的 CPU，所以应该着重排查内核线程或者系统调用的性能问题;
  - ③ wa cpu占用高，说明等待 I/O 完成所花的时间比较长，所以应该着重排查linux系统是不是存在IO相关的性能瓶颈;
  - ④ hi和si占用高，说明软中断或硬中断的处理程序占用了较多的 CPU，所以应该着重排查内核中的中断服务程序，一般是网络;
  - ⑤ 系统整体cpu使用较高，而实际的单个进程的cpu使用都不高，要考虑短时进程是否被频繁创建和销毁;

#### 平均负载（能用到）

- 平均负载最理想的指标值是等于CPU的个数。
- 平均负载是指单位时间内，系统处于可运行状态（Running）和不可中断等待状态（uninterruptible）的平均进程数
- 相关工具
  - uptime
  - top
  - dstat -y
- 调优技巧
  - ① 平均负载高可能是cpu密集型进程导致的;
  - ② 平均负载高并不一定代表 CPU 使用率高，还有可能是等待I/O的进程变多了;
  - ③ 平均负载高的时候，需要辅助其他的工具来做进一步的分析;

#### 上下文切换（无损耗）

- 如果系统的上下文切换次数比较稳定，那么理想数据是 1 万以内。
- 相关工具
  - vmstat
    - cs列: 系统每秒上下文切换的次数。
    - r列: 处于可运行态的进程数量
    - b列: 处于不可中断睡眠状态的进程数量
  - pidstat
    - 显示进程的每秒自愿和非自愿上下文切换次数:
      - $ pidstat -w
    - cswch/s: 进程每秒自愿上下文切换的总数
    - nvcswch/s: 进程每秒非自愿上下文切换的总数
      - 当一个任务由于需要的资源不可用而阻塞时，就会发生自愿上下文切换。
    - /proc/interrupts
    - /proc/softirqs
- 调优技巧
  - ① 如果进程的自愿上下文切换多了，表示进程在等待资源;
  - ② 如果进程的非自愿上下文切换多了，说明进程在被强制调度（被实时性更高的进程抢占）;
  - ③ 如果中断次数多了，说明中断处理程序在占用大量的cpu;
  - ④ 如果软中断次数多了，说明下半部处理程序在占用大量的cpu，一般是网络;

### 工具汇总

#### top

- 用法
  - us: 代表用户态cpu时间，不包含被调整过nice值的进程所占的cpu时间;
  - -p {pid}: 只显示某个进程的状态
  - 【交互】h: 显示帮助
  - 【交互】c: 切换显示完整的命令行
  - 【交互】M: 根据常驻内存(RES)用量进行排序
  - 【交互】P: 根据CPU使用百分比大小进行排序
  - 【交互】S: 切换到累加模式
  - 【交互】T: 根据时间或者累计时间进行排序(TIME+列)
  - 【交互】s: 改变两次刷新的延迟时间，默认是3s
  - 【交互】r: 修改某个进程的nice值（对应top的NI列）

#### ps

- 用法
  - 🚩 ps统计的是进程的整个生命周期
  - -e: 选择所有进程
  - -o: 用于设定输出格式
    - 例子:
  - -L Show threads, possibly with LWP and NLWP columns
  - -T Show threads, possibly with SPID column
  - -m Show threads after processes.
  - -f 全格式输出
  - -a 选择所有进程，除了session leader(见getsid(2))和与terminal不相关的进程。
  - -A, 选择所有进程（同-e）

#### mpstat

- 用法: mpstat -P ALL 1

#### sar

- 用法
  - 前提条件:

#### pidstat

- %usr: 进程在用户态执行的cpu时间
- 用法
  - 每隔 1 秒输出一组进程的cpu数据:
  - -p {pid} 指定查看某个进程的信息
  - -U {username} 显示属于这个用户的进程
  - -r: 内存
  - -d: IO
    - kB_rd/s: 该进程每秒从磁盘读取的数据大小
    - kB_wr/s: 该进程每秒写入磁盘的数据大小
    - kB_ccwr/s: 每秒取消的写请求数据大小
    - iodelay: 块 I/O 延迟，包括等待同步块 I/O 和换入块 I/O 结束的时间，单位是时钟周期。
  - -u: cpu（默认）
  - -R: 进程的realtime priority and scheduling policy
  - -w: 进程的上下文切换信息
    - cswch/s: 每秒自愿进行上下文切换的次数
      - 1、所谓自愿上下文切换，是指进程无法获取所需资源，导致的上下文切换。比如说， I/O、内存等系统资源不足时，就会
    - nvcswch/s: 表示每秒非自愿上下文切换的次数
  - -v: 进程相关的线程数和文件描述符数量
  - -s: 进程stack所用内存信息
- 场景

#### perf

- 用法
  - perf list:
    - 列出所有能够触发perf采样点的事件，类似/sys/kernel/debug/tracing/available_events的输出
    - 实测发现，perf 支持的事件要比trace多一倍左右。
      - 对比:
  - perf probe:
    - 定义新的动态tracepoint
    - --add: 添加一个probe event
      - 例如: perf probe --add do_sys_open
    - --del: 删除probe event
      - 例如: perf probe --del probe:do_sys_open
    - 例子: perf record -e probe:do_sys_open -aR sleep 10
  - perf trace:
    
    - 类似strace，不过性能更佳，例如: perf trace ls
  - perf stat:
    - 运行命令并收集性能统计信息
    - 🚩 实践过程
      - main.c
  - perf top:
    
    - 可以实时查看当前系统进程函数占用率情况
  - perf record:
    - 运行命令并保存profile到perf.data
    - -p {pid} 记录进程的events
    - -a: 从所有cpu上进行采集
    - -e {event}: 指定PMU（处理器监控单元） event，默认是cycles:ppp（CPU周期数）
    - -g: 启用调用图(堆栈链/回溯)记录
    - -F {freq}: 采样频率
    - 例如:
      - perf record -p 12069 -a -g -F 99 -- sleep 10
      - perf record -p 12069 -a -g -F 999 -- sleep 10
      - perf record -g -e cpu-clock ./perftest
    - 🚩 实践过程
      - perftest.cpp
  - perf report:
    - 从perf.data读取并显示profile
    - --no-children: 不统计Children开销
      - Self: Self 记录的是最后一列的符号（可以理解为函数）本身的采样数占总采样数的百分比
        - 目的: 找到最底层的热点函数
      - Children: 记录的是这个符号调用的其他符号（理解为子函数，包括直接调用和间接调用）的采样数之和占总采样数的百分比
        - 目的: 找到较高层的热点函数
  - perf script:
    
    - 从perf.data读取并显示详细的采样数据
  - perf kmem:
    - 跟踪/测量内核内存属性
    - record: 记录kmem events
  - perf kmem
    - record: 记录kmem events
    - --slab: 记录slab申请器的events
    - --page: 记录page 申请器的events
    - stat: 报告内核内存统计信息
      - --slab: 统计slab申请器的events
      - --page: 统计page 申请器的events
  - perf mem:
    
    - 分析内存访问
  - perf lock:
    
    - 分析锁性能
  - perf kvm:
    
    - 针对kvm虚拟化分析
  - perf sched:
    - 分析内核调度器性能
    - record: 采集和记录scheduling events
      - 例如（全局）: perf sched record -- sleep 10
      - 例如（进程）: perf sched record -p 752 -- sleep 10
        - main.c
    - script: 报告采集到的事件
    - latency: 报告每个任务的调度延迟和进程的其他调度属性
    - timehist: 提供调度事件的分析报告
      - 时间格式: msec.usec
  - 火焰图
    - 火焰图的横轴和纵轴的含义:
    - perf report

      [perf-record.webp - 飞书云文档](https://my.feishu.cn/file/boxcnn8v3ZcwMMfKaOcqfohwFu0)
    - 火焰图

      [perf-火焰图.webp - 飞书云文档](https://my.feishu.cn/file/boxcnMBiGxRJpCjbW32RUlVwh9d)
- 场景
  - ① 寻找热点函数，定位性能瓶颈
    - 具体实现是对事件进行采样，然后再根据采样数，评估各个函数的调用频率,
  - ② perf 可以用来分析 CPU cache、CPU 迁移、分支预测、指令周期等各种硬件事件
  - ③ perf 也可以只对感兴趣的事件进行动态追踪
- 🚩 实践过程
  - ① 寻找热点函数，定位性能瓶颈
  - ② 自定义追踪函数
    - 1、添加 do_sys_open 探针

#### pstree

- 用法
  - 经典用法:
  - -a 显示命令行参数
    - If the command line of a process is swapped out, 则该进程将显示在括号中，例如类似这样:
  - -c 禁止压缩子树（压缩后不显示子树信息）
  - -n 通过pid而不是name对相同祖先的进程排序
  - -g 显示PGIDs
  - -p 显示某个进程的进程树（包含线程）
  - -T 隐藏线程、只显示进程

#### taskset

- 用法
  - 测试:
  - -pc 0x3 {pid}: 绑定cpu0和cpu1到进程
  - -pc {pid}: 查看进程绑定的cpu(输出为 3，也就是011，表示第 0，1 个cpu)
- 场景

#### cpulimit

- 用法
  - -p {pid} -l {percent}: 进程允许的cpu用量为percent%
  - -k: 如果进程cpu超量，直接杀掉进程而不是限制cpu使用(默认);
  - -m: 输出统计信息;

#### pstack

- $ pstack 11613
- 用法
  - {pid} 对指定PID的进程输出函数调用栈
- 场景
  - ① 应用并未崩溃，如何查看stack trace信息?
    - (/stace+pstack)

#### strace

- 用法
  - -p {pid}
  - -f 跟踪子进程
  - -t 在输出中的每一行前加上时间信息
  - -T 显示每一个系统调用所耗的时间
  - -c 统计每一个系统调用的调用次数、错误次数、执行时间和执行时间占比
    - 需要按下ctrl+c停止。
  - -i 输出系统调用的入口指针
  - -e expr 指定一个表达式,用来控制如何跟踪
    - expr格式如下:
  - -o {file} 保存到{file}这个文件
    - eg:
- 场景
  - ① 正在运行的程序实际读取的是哪个配置文件?
  - ② 程序好像hang住了，具体是什么情况，为什么hang住? hang在了哪里?
  - ③ 进程运行很慢，但是没有源代码，想看看时间都花在了哪里?
  - ④ 容器环境下，如何对应用程序的网络行为进行调试和追踪?

#### stap

- 用法
  - stap --all-modules dropwatch.stp
    - 这是一个例子:

#### /proc

- 用法
  - 通过子进程的Pid得到父进程的Pid:
    - cat /proc/{pid}/status | grep PPid

### 调优实践

- 🚩 实践一: 用户cpu使用率较高，如何找到代码瓶颈点?
  - 分析过程
    - ① 通过top命令查看系统整体的cpu使用率和平均负载
    - ② pidstat -u 1| more 查看进程的cpu使用率，找到可疑进程
    - ③ pstree -p {pid}查看进程的进程结构（继承关系）
    - ④ strace -f -p {pid} 追踪进程的系统调用情况，是否存在频繁的系统调用?
    - ⑤ pstack {pid}找到代码瓶颈点
  - 环境搭建
    - $ cat /tffboot/test.sh
- 🚩 实践二: 软中断cpu使用率较高，如何找到代码瓶颈点?
  - 分析过程
    - ① 通过top命令查看系统整体的cpu使用率和平均负载
    - ② watch -d cat /proc/softirqs 找到瓶颈所在的软件中断
    - ③ perf record -g 采集内核事件
    - ④ perf report分析事件，找到瓶颈所在的内核函数代码
  - 环境搭建
    - host A（本机）:
- 🚩 实践三: cpu使用率较高，居然是ta造成的!
  - 分析过程
    - ① 通过top命令查看系统整体的cpu使用率和平均负载
    - ② pidstat -u 1| more 查看进程的cpu使用率，找到可疑进程
    - ③ iostat查看系统整体的I/O情况
    - ④ iotop查看进程的I/O压力情况
    - ⑤ strace -f -p {pid} 追踪进程的系统调用情况，是否存在频繁的系统调用?
  - 环境搭建
    - vi test.c

### 调优方法

#### 应用层面

- ① 算法优化，以排序为例，相同量级的数据，快排比冒泡更节省cpu
- ② 进程优先级调整
- ③ 异步处理
- ④ 多线程替代多进程

#### 系统层面

- ① CPU绑定
  - 把进程绑定到一个或多个cpu,减少跨 CPU 调度带来的上下文切换问题。
- ② 中断负载均衡
  - echo {1,2,4,8,10,20,40,80} > /proc/irq/129/smp_affinity

## 内存
### 基本原理
#### linux内核内存管理
- 【批发】linux内核基于伙伴算法管理物理内存页
- 【零售】linux内核基于slab管理内存
- linux内核所用物理内存大小统计

#### linux进程内存管理
##### 虚拟内存
- 进程独享虚拟地址空间（32位）
  
  - 0 ~ 3 G
- 进程内分段管理内存空间
  - 代码段
  - 数据段
  - heap
    - malloc()
  - stack
- 文件映射，匿名映射
  
  - mmap()
- 进程内存按照用途分类
  - 进程内存分类

  | 类型 | Private | Shared |
  |------|---------|--------|
  | Anonymous | 1. stack<br>2. malloc()<br>3. brk()/sbrk()<br>4. mmap(PRIVATE, ANON) | 1. POSIX shm*<br>2. mmap(SHARED, ANON) |
  | File-backed | 1. mmap(PRIVATE, fd)<br>2. pgms/shared libs | 1. mmap(SHARED, fd) |

##### 物理内存
- 进程所用物理内存大小统计
  - PSS
    - 一个进程所使用的内存可通过PSS和RSS来衡量。
    - 把一个共享库占用的内存，分摊到使用了这个共享库的各个进程头上
  - RSS(不合理)
    - 把共享库占用的内存直接加到每个进程头上
  - USS
    - 进程独自占用的物理内存（不包含共享库占用的内存）

#### 内存回收
##### 回收时机
- 内存紧缺回收(alloc_pages的时候)
- 周期性内存回收
  - linux内存回收总结：从swapd触发到回收3部曲！

    [‌‍‬‍⁠⁠‍﻿‍‍﻿﻿‬⁠‬‌⁠‌‬飞书云文档](https://my.feishu.cn/docx/P914dlXpro6CHnxErshcFuaNnYg)
- 手动回收
  - echo 1 > /proc/sys/vm/drop_caches
    - "clean" page cache
  - echo 2 > /proc/sys/vm/drop_caches
    - shrink slab(dentry & inode)
  - echo 3 > /proc/sys/vm/drop_caches

##### 回收方式
- 页回写
  - 直接释放物理页面
- 页交换
  - 回写到swap分区，然后释放物理页面
- OOM Killer

### 性能指标
#### 系统内存使用量
- buffer, cache, used
- 相关工具
  - /proc/meminfo
  - free
  - sar -r 1
  - vmstat

#### 系统内存余量
- free, available
  - available等于"空闲内存减去所有zones的lowmem reserve和high watermark，再加上page cache和slab中可回收的部分"

#### 进程虚拟内存
- main.c
- 相关工具
  - /proc/{pid}/maps
  - pmap -p 1

#### 进程内存使用量
- 相关工具
  - ps -aux
  - top
    - RES: 常驻内存大小
      - RES=RSan+RSfd+RSsh
    - RSan: 常驻匿名内存大小
    - RSfd: 常驻文件映射内存大小
    - RSsh: 常驻被锁定内存大小
    - SHR: 共享内存大小
  - /proc/{pid}/status
  - smem -k -s rss | more

#### 缓存与缓冲区命中率
- 缓存命中率，是指直接通过缓存获取数据的请求次数，占所有数据请求次数的百分比。
- 相关工具
  - cachestat/cachestat-bpfcc（系统整体）
    - HITS，表示page cache命中的次数;
  - cachetop/cachetop-bpfcc（进程）
  - pcstat（进程&文件）

#### swap分区使用量
- swap分区的作用是在系统物理内存不足时，将一部分物理内存中的数据交换到swap分区（磁盘上），从而把这部分物理内存释放出来给
- 相关工具
  - free（系统整体）
  - sar -S 1（系统整体）
  - smem -k（进程）

#### 内存泄露情况
- 相关工具
  - memleak -a -p {pid}
    - leak.c

#### 缺页异常（主、次）
- 缺页异常：cpu拿到虚拟地址，让MMU进行地址转换的时候，MMU找不到虚拟地址的页表映射关系。
- 相关工具
  - 进程自启动以来发生的缺页事件的总和:
    - ps -eo min_flt,maj_flt,cmd | more
  - 进程每秒缺页错误次数:
    - pidstat -r

### 工具汇总
#### free
- 用法
  - buff
    - 直接读写块设备所用的缓存
    - 文件系统元数据(metadata)比如SuperBlock所使用的缓存页
  - cache
    - Cached
      - 磁盘上的文件
      - tmpfs上的文件（Shmem）
    - SReclaimable
      - SReclaimable表示slab中可回收的部分。调用kmem_cache_create()时加上SLAB_RECLAIM_ACCOUNT标记，表明是可回收的
    - Doesn't include SwapCached.
    - used = total - free - buffers - cache
    - free
    - available

#### sar
- 用法
  - -r: 表示显示内存使用情况
    - kbcommit，表示当前系统负载需要的内存。它实际上是为了保证系统内存不溢出（不超出），对需要内存的估计值。
  - -S: 表示显示Swap使用情况
    - kbswpcad: 其实就是swap文件的file cache。

#### vmstat
- 用法
  - -f: 显示系统启动到今创建的所有的进程数
  - -S: 使用指定单位显示。参数有 k、K、m、M，分别代表1000、1024、1000000、1048576字节（byte）。默认单位为K（1024 bytes）
  - -a: 显示活跃和非活跃内存
  - -s: 内存使用详情
  - -m: 显示slab详情
  - -d: 磁盘读写的详情
  - -p: 显示指定磁盘分区统计信息

#### cachestat/cachestat-bpfcc
- 安装文档
- 安装方法:
- 用法
  - HITS，表示page cache命中的次数;
    - 提供了整个系统的 page cache 的读写命中情况

#### cachetop/cachetop-bpfcc
- 用法
  - 提供了每个进程的 page cache 的读写命中情况

#### pcstat
- 安装方法:
- 用法
  - 查看文件的缓存大小以及缓存比例:
    - $ pcstat /tftpboot/hello
  - 查看进程打开的所有文件的缓存大小以及缓存比例:
    - $ pcstat --pid {pid}

#### hcache
- go version > 1.12
- 用法
  - 输出系统中前10大使用缓存最多的文件:
    - hcache --top 10
  - 只显示基本名字:
    - hcache --top 10 -basename

#### memleak
- memleak跟踪内存申请和释放请求。
- 用法
  - -a: 表示显示每个内存分配请求的大小以及地址
  - -p {pid}: 指定要检测的进程
  - -c {command}: 运行指定的命令并只跟踪其分配，这会跟踪libc分配器。
  - -z {MIN_SIZE}: 只捕获大于等于MIN_SIZE字节的内存泄露
  - -Z {MAX_SIZE}: 只捕获小于等于MAX_SIZE字节的内存泄露
  - INTERVAL: 每隔INTERVAL秒打印未释放的申请及其调用堆栈的摘要。缺省值为5秒。
    - 每隔 1 秒打印一次进程31826的内存泄露统计:
      - memleak -a -p 31826 1
- 限制
  - ① 当追踪的进程快速申请和释放内存时，memleak可能会带来很大的开销
  - ② 此工具仅适用于Linux 4.6+

#### smem
- 用法
  - 统计物理内存用量，支持的维度: process, user, mapping, systemwide
  - -k: 显示单位后缀
  - -p: 用百分比显示
  - -u: 显示用户占用内存信息swap/rss/uss/pss大小
  - -w: 显示系统内存用量，包括内核空间和用户空间
  - -m: 统计mapping所用的物理内存
    - $ smem -m -k
  - -s {swap/pss/uss/rss}: 按照进程对swap/rss/pss/uss的使用量排序

### 调优实践
#### 🚩 实践一: linux c语言开发遇到的最常见的内存问题，该如何定位解决?
- 分析过程
  - ① 查看系统总体内存用量，确定大致问题:
    - vmstat -S K 1
  - ② 对使用物理内存最多的20个进程进行监控（间隔 1 s），确定进程是否存在内存异常:
    - watch -n 1 -d "smem -s rss | tail -n 20"
  - ③ 如果进程使用内存持续增加，进行内存泄露监控:
    - memleak -a -p {pid} 1
  - ④ 对其他内存使用量较高的进程代码进行review，主要关注如下部分:
    - malloc
    - brk()/sbrk()
    - mmap()
    - shmem等
  - ⑤ 进行代码层面的性能优化
- 环境搭建
  - main.c

#### 🚩 实践二: spark处理200w笔数据，有时候需要几秒，有时候需要几十秒，原因何在?
- 分析过程
  - ① 检查程序执行过程中有没有涉及到文件的操作?
    - lsof -p 28161| grep test.csv
  - ② 查看文件的缓存命中情况
    - pcstat /app/tools/test-tool/data/test.csv
  - ③ 记录测试结果
  - ④ 清除文件缓存
    - echo 1 > /proc/sys/vm/drop_caches
  - ⑤ 查看缓存命中情况
  - ⑥ 记录测试结果
  - ⑦ 结论: 由于文件缓存的作用，性能提升了10倍左右!
- 环境搭建
  - spark-sql>

### 调优方法
#### 应用层面
- ① 尽量使用缓存或者缓冲区来缓存数据
  - fluent-bit;
- ② 考虑使用tmpfs替代磁盘目录
  - mount -t tmpfs -o size=1G tmpfs /tftpboot/spark

#### 系统层面
- ① 减少swap使用，比如减少swappiness大小
- ② 限制进程内存资源
- ③ 使用HugePage（大页内存，4k->2M, 1G等），提高TLB的命中率
- ④ 通过 /proc/pid/oom_adj，调整核心应用的 oom_score
  - 范围【-17, +15】，值越大越容易被杀死

## IO
### 基本原理
#### 应用层I/O操作
- 是否利用标准库缓存
  - 非缓冲I/O
    - file.c
    - 系统调用提供，如: open, read, write, close等
  - 缓冲I/O
    - c语言标准输入输出库提供，如: fopen, fclose, fread, fwrite, fgetc, fgets, fputc, fputs等
- 是否利用内核里的页缓存
  - open(2) O_DIRECT
  - 直接I/O
    - 跳过操作系统的文件缓存，直接跟文件系统交互来访问文件
  - 非直接I/O
    - 需要经过操作系统的文件缓存
- 是否阻塞自身运行
  - open(2) O_NONBLOCK
  - 阻塞I/O
  - 非阻塞I/O
- 连续IO和随机IO
  - 连续IO
    - read->read->read
    - write->write->write
  - 随机IO
    - lseek->read
    - lseek->write

#### 虚拟文件系统
- 文件缓存
- inode缓存
- dentry缓存

#### I/O内核架构
​	[IO软件架构.webp - 飞书云文档](https://my.feishu.cn/file/boxcnVyiwF8mGF4eEOZKpU6PCob)

- 通用块设备层
  - 通用块设备层，包括块设备 I/O 队列和 I/O 调度器。它会对文件系统的 I/O 请求进行排队，再通过重新排序和请求合并，然后才要把
  - I/O队列
    - 对文件系统的 I/O 请求进行排队，再通过【重新排序】和【请求合并】，然后把请求发送到块设备驱动层。
  - I/O调度
    - 1. I/O调度指对I/O请求进行排序的过程。Linux 内核支持四种 I/O 调度算法，分别是 NONE、NOOP、CFQ 以及 DeadLine。
    - NONE
      - 完全不使用任何 I/O 调度器，常用在虚拟机中。
    - NOOP（电梯式调度程序）
      - 它实际上是一个先入先出的队列，只做一些最基本的请求合并（类似电梯算法），常用于闪存、SSD等存储。
    - CFQ（完全公平排队I/O调度器）
      - CFQ是现在很多发行版的默认 I/O 调度器，它为【每个进程】维护了一个 I/O 调度队列，并按照时间片来均匀分布每个进
    - DeadLine（截止时间调度程序）
      - DeadLine 调度算法，分别为读、写请求创建了不同的 I/O 队列，可以提高机械磁盘的吞吐量。DeadLine 调度算法，多用
  - 块设备驱动层
    - 负责最终物理设备的I/O操作
    - HDD
      - (/blog.csdn.ne...)
      - ① 寻道时间
      - ② 旋转时间
      - ③ 数据传输时间
    - SSD

### 性能指标
#### 磁盘用量、剩余等
- 相关工具
  - df -h

#### inode节点用量、剩余等
- inode节点空间不足，但是磁盘空间充足，可能是过多小文件造成的!
- 相关工具
  - df -i
    - 测试:

#### 使用率: 磁盘处理I/O的时间占比
- 相关工具
  - iostat -d -x -p sda （%util）
    - 【指标解释】
- 局限
  - 对于RAID和SSD，该指标不能反映其真实性能

#### 每秒的I/O请求数（读、写）
- 相关工具
  - iostat -d -x -p sda （r/s, w/s）
  - dstat -r
#### 每秒的I/O请求大小（读、写）
- 相关工具
  - iostat -d -x -p sda （rkB/s, wkB/s）
  - dstat -d

#### 响应时间: I/O 请求从发出到收到响应的间隔时间（读、写）
- 相关工具
  - iostat -d -x -p sda （r_await, w_await）

#### 进程I/O大小或者I/O延迟
- 相关工具
  - pidstat -d
    - kB_rd/s: 该进程每秒从磁盘读取的数据大小
    - kB_wr/s: 该进程每秒写入磁盘的数据大小
    - kB_ccwr/s: 每秒取消的写请求数据大小，当任务截断一些脏页缓存时可能会发生这种情况
    - iodelay: 块 I/O 延迟，包括等待同步块 I/O 完成时间和换入块 I/O 的时间，单位是时钟周期。
  - iotop
    - IO: 进程在等待I/O上花费的时间占比(%);
  - biotop
    - AVGms: 进程平均I/O时间，单位是ms

#### 进程每次IO操作的IO延迟
- 相关工具
  - biosnoop-bpfcc -Q
    - LAT(ms): 磁盘I/O的延迟，包括请求提交给设备到请求完成的时间
  - 实践
    - 1、file.c

#### 文件缓存
- 相关工具
  - 查看整体:
    - cat /proc/meminfo | grep "^Cached"
  - 单个文件:
    - pcstat /tffpboot/test
  - 释放文件缓存:
    - echo 1 > /proc/sys/vm/drop_caches

#### dentry和inode缓存
- dentry缓存（dcache）
  - 相关工具
    - cat /proc/slabinfo | grep -E '^#\|dentry'
      - name: slab object对象的名称
- inode缓存（icache）
  - 相关工具
    - cat /proc/slabinfo | grep -E '^#\|inode'
  - 释放: echo 2 > /proc/sys/vm/drop_caches
  - 前后对比查看: cat /proc/meminfo | grep SReclaimable

### 工具汇总
#### iostat
- 用法
  - -c: 显示cpu指标
  - -d: 显示磁盘使用情况
  - -k: 以KB为单位显示
  - -m: 以MB为单位显示
  - -x: 显示详细信息
  - -p: 显示某个磁盘或者分区的使用情况
- 场景

#### dstat
- 用法
  - -m: 显示内存使用情况
  - -c: 显示cpu使用情况
  - -n: 显示网络状况
  - -l: 显示系统负载情况
  - -r: 显示I/O请求读写请求数
  - -d: 磁盘读写情况
  - -y: 显示中断和上下文切换次数等
  - --socket: 显示套接字(tcp.udp等)的个数
  - --top-io: 显示消耗I/O最大的进程
  - --top-cpu: 显示消耗cpu最大的进程
  - --top-cputime: 显示使用cpu时间最大的进程(ms)
  - --top-latency: 显示总延迟最大的进程(ms)
  - --top-mem: 显示使用内存最大的进程

#### pidstat
- 用法
  - -d: 统计进程的I/O大小及I/O延迟

#### iotop
- 前两行分别表示，进程的磁盘读写大小总数和磁盘真实的读写大小总数。
- 用法
  - 不加任何参数显示所有【线程】的I/O使用情况
  - -P: 只显示【进程】的I/O使用情况
  - -o: 只显示实际执行I/O的进程或线程，而不是显示所有进程或线程
  - -p {pid}: 显示某个进程的I/O使用情况
  - -u {user}: 显示用户的I/O使用情况

#### ionice
- 用法
  - ionice对进程的I/O调度class and priority
  - -c {class}: 指定调度策略
    - {class}表示调度策略，其中0 for none, 1 for real time, 2 for best-effort, 3 for idle
  - -n {classdata}: 指定IO优先级级别
    - classdata表示IO优先级级别，对于best effort和real time，classdata可以设置为0~7，0的优先级最高
  - -p {pid}: 指定要查看或设置的进程号或者线程号

#### strace
- 用法
  - 追踪进程的I/O系统调用

#### filetop
- filetop实时追踪文件的读写情况。
- 用法
  - -a: 包含非常规文件，例如: sockets, FIFOs等
  - -C: 不清屏
  - -r: 最多打印多少行，默认为20
  - -s {all,reads,writes,rbytes,wbytes}: 按指标排序，默认为rbytes
  - -p {pid}: 只追踪{pid}这个进程的文件读写情况
  - 每隔 5 秒打印一次，共打印 1 0次
  - filetop 5 10

#### biotop
[bcc/INSTALL.md at master · iovisor/bcc · GitHub](https://github.com/iovisor/bcc/blob/master/INSTALL.md#ubuntu---binary)

- 用法

  [bcc/tools/biotop_example.txt at master · iovisor/bcc · GitHub](https://github.com/iovisor/bcc/blob/master/tools/biotop_example.txt)

  - I/O: 读或者写的I/O次数
  - 追踪进程I/O并按I/O吞吐量大小排序，默认每 1 秒统计一次
  - -C: 不清屏
  - 设置为每5秒打印一次，共打印10次:
    - biotop 5 10

#### biosnoop
- 用法

  [bcc/tools/biosnoop_example.txt at master · iovisor/bcc · GitHub](https://github.com/iovisor/bcc/blob/master/tools/biosnoop_example.txt)

  - LAT(ms): 磁盘I/O的延迟，包括请求提交给设备到请求完成的时间统计。
  - 追踪并打印进程访问I/O时的内核事件
  - -Q: include OS queued time
  - -d {DISK}: Trace this disk only

#### biolatency
- 用法

  [bcc/tools/biolatency_example.txt at master · iovisor/bcc · GitHub](https://github.com/iovisor/bcc/blob/master/tools/biolatency_example.txt)

  - 直方图的方式统计系统IO延迟（单位: us）
  - -T: 在输出里包含时间戳
  - -Q: include OS queued time in I/O time
  - -m: 按照ms统计系统IO延迟
  - -D: 分开打印每个磁盘的直方图
  - 输出带时间戳，每秒输出一次，共输出 5 次:
    - biolatency -T 1 5

#### blktrace
- 用法

  [Linux命令拾遗-使用blktrace分析io情况 - 扣钉日记 - 博客园](https://www.cnblogs.com/codelogs/p/16060775.html)

  - 第一个字段: 主、次设备号;
  - 采集:
    - blktrace -d /dev/vda1
  - 分析:
    - blkparse -i vda1
  - 例子:
    - blktrace -d /dev/vda1 -o - | blkparse -i -

#### fio
- IO性能基准测试

### 调优实践
#### 实践一、linux应用遇到I/O性能问题，如何一步一步进行调试?
- 分析过程
  - 查看系统总体I/O使用情况:
    - ① iostat -d -x -p sda 1
      - top验证
  - 查看所有进程的I/O使用情况，找到可疑的进程:
    - ② pidstat -d 1
  - 追踪可疑进程（子进程）的系统调用情况:
    - ③ strace -f -p {pid}
  - show出可疑进程的子进程树:
    - ④ pstree {pid}
  - 环境搭建
    - 1、file.c

#### 实践二、如何针对linux应用程序的I/O访问行为，具体分析每一步的时间开销?
- 环境搭建
  - 1、file.c
- 分析过程
  - ① 查看进程实时读写情况:
    - biosnoop
  - ② blktrace -d /dev/vda1 -o - | blkparse -i -
    - Q->G: 生成 I/O 请求所消耗的时间;
    - io操作时间戳

#### 实践三、rm 删掉的文件还能找回来吗? 能，不过得分情况!
- 实践过程
  - ① 创建文件: /app/test.c
    - vi /app/test.c
  - ② 删掉文件
    - $ rm /app/test.c
  - ③ 恢复过程1
    - 找到正在打开/app/file.c这个文件的进程id(20904)以及该文件在上述进程里的文件描述符(3)
  - ④ 恢复过程2
    - 恢复文件:
  - ⑤ 前提条件: filekeep
    - filekeep.c
- 实践总结
  - 1、struct dentry
    - ① 文件对象（struct file）是已打开的文件在内存中的表示
    - ② 由于多个进程可以打开和操作同一个文件，所以同一个文件也可能存在多个文件对象
    - ③ 虽然一个文件对应的文件对象不是唯一的，但是对应的索引节点（struct inode）和目录项（struct dentry）对象是唯一的
    - ④ rm命令底层调用了unlinkat()函数
    - ⑤ unlinkat(): 如果该文件的对象是对文件的最后一个引用且没有进程正在打开这个文件，才会真正的删除文件;否则，文件内容会依然保存在内存里，这样的文件就可以被恢复。

### 调优方法
#### 应用程序优化
- ① 追加写替代随机写
- ② 充分利用缓存（包括系统缓存和标准库缓存），降低实际 I/O 的次数
- ③ 可以在应用程序内部构建自己的缓存，或者用 Redis/memcached 这类外部缓存系统
- ④ 🚩 在需要同步写的场景中，尽量将写请求合并，而不是让每个请求都同步写入磁盘，即可以用 fsync() 取代 O_SYNC
  - while.c
- ⑤ 在使用 CFQ 调度器时，使用ionice调整进程的I/O调度优先级
  - 在使用 CFQ 调度器时，可以用 ionice 来调整进程的 I/O 调度优先级，特别是提高核心应用的 I/O 优先级。

#### 文件系统优化
- ① 优化文件系统的缓存
  - 比如，你可以优化 pdflush 脏页的刷新频率（比如设置 dirty_expire_centisecs 和 dirty_writeback_centisecs）以及脏页的限额（比
- ② 优化内核回收目录项缓存和索引节点缓存的倾向
  - 可以优化内核回收目录项缓存和索引节点缓存的倾向，即调整 vfs_cache_pressure（/proc/sys/vm/vfs_cache_pressure，默认值 10
- ③ 🚩 使用tmpfs，获得更好的I/O性能
  - 磁盘文件
  - 1、建表
  - tmpfs
    - 1、创建tmpfs

#### 磁盘优化
- ① SSD替代HDD
- ② 针对磁盘和应用程序 I/O 模式的特征，我们可以选择最适合的 I/O 调度算法
- ③ 在顺序读较多的场景中，我们可以增大磁盘的预读数据
  - 你可以通过下面的proc文件，调整 /dev/sda 设备的预读大小:
- ④ 可以优化内核块设备 I/O 的选项
  - 比如，可以调整磁盘队列的长度 /sys/block/sda/queue/nr_requests。

## 网络
### 基本原理
#### TCP/IP五层模型
​		![img](https://img-blog.csdn.net/20160126223713317)

- 应用层
  - 负责应用程序沟通，常见协议: http/ftp/tftp/snmp/smtp/telnet等，可自定义
- 传输层
  - 提供端到端的通信服务，常见协议: tcp和udp协议
- 网络层
  - 负责数据的分片、寻址和路由，常见协议: ip协议
- 数据链路层
  - 负责硬件设备之间的数据帧的传送和识别，例如帧同步、冲突检测等，常见协议: ethernet协议
- 物理层
  - 透明的传输比特流，常见硬件厂商:
    - broadcom（博通）
    - realtek（瑞昱）
    - intel

#### 🚩 实践一、linux c实现聊天功能及wireshark抓包分析
- 案例代码在这里 ->

  [linux-driver/app/tcp at main · simple-tec/linux-driver · GitHub](https://github.com/simple-tec/linux-driver/tree/main/app/tcp)

#### linux网络设备驱动（以dm9000芯片为例）
- 硬件datasheet在这里 ->
  - (/www.davico...)

- 最大传输单元mtu
  - mtu范围: 【68, 1500】
    - ip报头最小: 20 Bytes
    - tcp头部最小: 20 Bytes
    - 最大mss = 1500-20-20=1460
      - 最大报文段长度（MSS）是TCP协议的一个选项，用于在TCP连接建立时，收发双方协商通信时每一个报文段所能承载的
  - mtu限制了数据链接层上可以传输的数据包的大小，也因此限制了上层（IP层）的数据包大小
  - mtu和IP分片的关系
    - 当要求发送的IP数据包比数据链路层的MTU大时，必把该数据包分割成多个IP数据包才能发送。

- linux网卡驱动发送和接收
  - 参考代码(linux 4.9.229): drivers/net/ethernet/davicom/dm9000.c
  - 网卡驱动整体框架
  - 数据帧发送
    - 1、dm9000_start_xmit()
    - 2、dm9000_interrupt()
    - 3、dm9000_tx_done
  - 数据帧接收
    - 1、dm9000_interrupt()
    - 2、dm9000_rx()
    - 3、netif_rx()

#### 软中断NET_TX, NET_RX处理
- 参考代码(linux 4.9.229): net/core/dev.c
- 网络底半部发送: net_tx_action()
- 网络底半部接收: net_rx_action()

### 性能指标
#### 最大传输单元mtu
- 相关工具
  - 查看:
    - ifconfig eth0 | grep mtu
  - 修改（临时）:
    - ifconfig eth0 mtu 1450

#### 实践: IP数据包（包含IP头）超过MTU大小，会发生什么情形?
- 操作步骤
  - 【假设】eth0接口的mtu为1500!

#### 带宽: 链路的最大传输速度，单位b/s（比特/s），属于基础设施。
- 相关工具
  - ethtool eth0 | grep Speed

#### PPS, Packet Per Second，表示以网络包为单位的传输速率
- 相关工具
  - sar -n DEV

#### 吞吐量: 单位时间内传输的数据量，单位b/s或者B/s
- 相关工具
  - sar -n DEV
    - rxpck/s 和 txpck/s 分别是接收和发送的 PPS;

#### 往返延时（RTT）
- RTT(Round-Trip Time): 往返延时。在计算机网络中它是一个重要的性能指标，表示从发送端发送数据开始，到发送端收到来自接收端的
- 相关工具
  - 【ICMP】ping -c4 8.8.8.8
    - ping命令的输出中的最后一行:
  - 【TCP】hping3 -c 3 -S -p 80 httpbin.org

#### tcp半连接队列的大小
- 相关工具
  - max(64, net.ipv4.tcp_max_syn_backlog)

#### tcp全连接队列的大小
- 相关工具
  - min(backlog, net.core.somaxconn)

#### tcp/udp吞吐量
- 相关工具
  - 【tcp】
    - server端: iperf -s -p 10000
    - client端: iperf -c 192.168.0.100 -p 10000
  - 【udp】
    - server端: iperf -s -p 10000
    - client端: iperf -u -c 192.168.0.100 -p 10000

#### tcp缓冲区大小
- 相关工具或配置
  - tcp发送缓冲区大小:
    - 查看:
      - cat /proc/sys/net/ipv4/tcp_wmem
      - 该文件包含3个整数值，分别是: min, default, max
    - 更改:
      - sysctl -w net.ipv4.tcp_wmem="XXXX XXXX XXXX"
  - tcp接收缓冲区大小:
    - 查看:
      - cat /proc/sys/net/ipv4/tcp_rmem
      - 该文件包含3个整数值，分别是: min, default, max
    - 更改:
      - sysctl -w net.ipv4.tcp_rmem="XXXX XXXX XXXX"

#### udp缓冲区大小
- 相关工具或配置
  - udp缓冲区大小:
    - 查看:
      - cat /proc/sys/net/ipv4/udp_mem
      - 该文件包含3个整数值，分别是: min, default, max

#### socket连接数
- 相关工具
  - 查看tcp状态为SYN_RECV的sockets:
    - netstat -n -p -t | grep SYN_REC
  - 查看tcp状态为SYN_REC的sockets:
    - ss -n -p -t | grep SYN_REC

#### 套接字缓冲区大小
- 单个套接字缓冲区大小
  - 相关工具或配置
    - setsockopt(...,SO_SNDBUF,...)配置
      - 在调用connect或listen之前通过setsockopt设置。
    - setsockopt(...,SO_RCVBUF,...)配置
      - 在调用connect或listen之前通过setsockopt设置。
- 内核全局的套接字缓冲区大小
  - 相关工具或配置
    - 套接字接收缓冲区大小:
      - 查看:
        - cat /proc/sys/net/core/rmem_max
      - 修改:
        - sysctl -w net.core.rmem_max=212993
    - 套接字发送缓冲区大小:
      - 查看:
        - cat /proc/sys/net/core/wmem_max
      - 修改:
        - sysctl -w net.core.wmem_max=212993

### 工具汇总
#### wireshark
- 用法
  - 过滤器
    - 捕获过滤器: 用于决定捕获什么数据
    - 👍 显示过滤器: 在捕获的结果中进行详细查找
    - 详细语法:
      - Syntax: Protocol | String 1 | String 2 | Comparison operator | Value | Logical Operations | Other expression
      - Example: ftp | passive | ip | == | 10.2.3.4 | xor | icmp.type
    - 比较运算:
      - 英文写法: eq / C语言写法: == / 含义: 等于
      - 英文写法: ne / C语言写法: != / 含义: 不等于
      - 英文写法: gt / C语言写法: > / 含义: 大于
      - 英文写法: lt / C语言写法: < / 含义: 小于
      - 英文写法: ge / C语言写法: >= / 含义: 大于等于
      - 英文写法: le / C语言写法: <= / 含义: 小于等于
    - 逻辑运算:
      - 英文写法: and / C语言写法: && / 含义: 逻辑与
      - 英文写法: or / C语言写法: || / 含义: 逻辑或
      - 英文写法: xor / C语言写法: ^^ / 含义: 逻辑异或
      - 英文写法: not / C语言写法: ! / 含义: 逻辑非
- 例子
  - frame.cap_len > 100
    - 【备注】cap_len长度包括【以太网头 + ip头 + tcp头 + 应用数据】的总长度
  - ip.len >= 100
    - 【备注】ip.len是ip层以上的（包含ip头）数据的总长度
  - tcp.len >= 60
    - 【备注】tcp.len即tcp segment len，指的是tcp所承载的应用数据的长度（不包含tcp头部）
  - udp.length > 100
    - 【备注】udp.length是udp报头和udp载荷数据的总大小
  - 对多个条件进行过滤:
    - ip.addr==172.16.10.2 and tcp.flag.fin
  - 按字节位置的内容进行过滤（十六机制）:
    - tcp[0:2]==ac3a（匹配源端口号44090）
      - 【备注】tcp[n,m]: n是起始位置偏移，m是从指定位置的区域长度
  - 按比特位置的内容进行过滤:
    - tcp[13]&2
      - 【备注】用"&"符号指出要取这个字节中第2位即SYN位置的值
  - tcp.segment_data contains 49:27:6d:20:64:61:74:61
    - 【备注】49:27:6d:20:64:61:74:61是16进制的内容序列
  - Flow Graph
    - 1, 在选择一个包后，单击右键并选择 "Follow" -> "TCP Stream";

#### tcpdump
- 用法
  - -i eth0: 指定网络接口
  - -nn: 不解析ip地址和端口号的名称
  - -c {count}: 指定要抓取的数据包的个数
  - -w {file}: 抓包并保存到文件，比如: file.pcap
  - [expression] tcpdump的过滤表达式和wireshark是类似的
    - tcpdump的过滤表达式
      
      ![img](http://cdn.processon.com/63119746079129647b69c738?e=1662100822&token=trhI0BY8QfVrIGn9nENop6JAc6l5nZuxhjQ62UfM:S7zyfggeTmBuof_agmBn2mbyN7U=)
      
      - host、src host、dst host | tcpdump -nn host 192.168.1.100 | 主机过滤
      - port、src port、dst port | tcpdump -nn port 80 | 端口过滤
      - ip、ip6、arp、tcp、udp、icmp | tcpdump -nn tcp | 协议过滤
      - and、or、not | tcpdump -nn host 192.168.1.100 and port 80 | 逻辑表达式
      - tcp[tcpflags] | tcpdump -nn "tcp[tcpflags] & tcp-syn != 0" | 特定状态的 TCP 包
  - 输出格式: 时间戳 协议 源IP地址: 源端口 > 目的IP地址: 目的端口 网络包详细信息
  - 例子: tcpdump -i eth0 icmp and host 192.168.0.102 -nn

#### netstat
- 用法
  - -a: 显示所有的socket连接（包括listening和non-listening连接）
  - -l: 只显示listening状态的socket连接
  - -n: 表示显示数字地址和端口(而不是名字)
  - -p: 表示显示进程信息
  - -t: 只显示tcp连接（若不指定-l，则默认仅显示non-listening连接）
  - -u: 只显示udp连接（若不指定-l，则默认仅显示non-listening连接）
  - -x: 只显示unix连接
  - -i: 显示所有网络接口的状态
  - -s: 汇总了 ip、icmp、udp、tcp 等各种协议的收发统计信息
    - lp:
  - -e: 显示额外的信息，比如socket path等
  - -r: 显示内核的路由表，等同于route -e
  - 🚩 Recv-Q 和 Send-Q的解释
    - 注意，在不同套接字状态下，它们的含义不同:
- 场景
  - 1、列出所有的tcp端口（包含listen和非listen状态）:
    - $ netstat -ta
    - 列出处于Listen状态的tcp端口:
      - $ netstat -tl
    - 注意: netstat -t会列出处于no-listen状态的tcp连接
  - 2、显示各个协议的统计信息:
    - $ netstat -s
  - 3、显示tcp的统计信息
    - $ netstat -st
  - 4、初步检测你的系统有没有受到DDOS攻击:
    - $ netstat -n -p|grep SYN_REC | wc -l

#### ss
- 用法
  - -a: 显示所有的sockets（包括LISTEN和非LISTEN）
  - -l: 只显示LISTEN状态的sockets
  - -n: 不解析服务名字，显示数字和端口
  - -p: 显示进程信息
  - -t: 只显示tcp连接
  - -u: 只显示udp连接
  - -x: 只显示unix连接
  - -s: 连接信息汇总

#### iperf
- 用法
  - -f [kKM]: 分别表示以Kbits, Mbits, KBytes, MBytes显示报告
  - -s: 以server模式启动
  - -c: 以client模式启动
  - -p: 指定端口号
  - -u: 使用udp协议
  - -t {sec}: 表示测试多久，一般指定在client端（因为client为封包发送方）
  - -m: 在结果中打印tcp mss的值
  - -N: 禁止Nagle算法
- 场景
  - 测试tcp的吞吐量:
    - server端: iperf -s -p 10000
    - client端: iperf -c 192.168.0.100 -p 10000
  - 测试udp的吞吐量:
    - server端: iperf -s -p 10000 -u
    - client端: iperf -c 192.168.0.100 -p 10000 -u
  - -i {interval}: u100表示每隔100微秒发送一个网络帧
  - -H {hostname}: 设置此网关IP
  - --rand-source: 随机化源IP
  - --flood: 尽快的发送包，无需再指定-i

#### ping
- 用法
  - -n: 不会解析名称所发送的路由包大小。
  - 【 packetSize】+28字节<=1500且小于等于mtu，否则会执行分片操作
  - -M {pktap/cz}: 选择DF MTU发现策略，可选值如下:
    - do: 禁止分片
    - want: packet太大时执行分片
    - dont: 不设置DF标志
  - 例子: ping 192.168.0.101 -c 1

#### netperf
- 用法
  - 排序显示每个进程所使用的网络带宽，例如:
    - nethogs -d 2 -s
  - -d {seconds}: 指定刷新频率
  - -s: 按照网络发送量排序
  - 交互参数:
    - m: 切换byte, kb, mb等
    - r: 按照接收量排序
    - s: 按照发送量排序

#### iftop
- 用法
  - 界面参数说明:
  - -i {dev}: 设定监测的网卡
  - -B: 以bytes为单位显示流量(默认是bits)
  - -n: 不使用host信息、而是使用IP地址和端口的方式来显示
  - 常用组合:
    - iftop -i eth0 -B -n

### 调优实践
#### 🚩 实践一、ping不通服务器，该从哪些方面去调试?
- 分析过程
  - ①【物理层】查看网线接口灯的状态是否正常。
    - 网线连接路由器时，网口灯应该常亮和闪烁。
  - ②【数据链路层】ifconfig查看相应的网络接口是否存在RX errors或者TX errors
    - watch -d ifconfig eth0
  - ③【ARP】查看本地的arp缓存中目标IP的mac地址是否正确?
    - $ arp -a
  - ④【网络层】执行route查看针对目标IP的出口设备是否正常? 有docker bridge会创建它自己的172开头的路由规则，导致路由出错
  - ⑤【本机软件防火墙】通过iptables -L查看是否有针对目标服务器地址的可疑规则
  - ⑥【第三方防火墙】和服务器机器是否直连，中间有没有通过其他设备，该设备有无防火墙规则设定?
  - ⑦【Tcp层】通过nmap -sS -v 172.21.84.140或nmap -sT -v 172.21.84.140扫描服务器开关状态和顺序端口号

#### 🚩 实践二、对端socket发出了RST报文，导致连接异常关闭，该怎么分析?
- 分析过程
  - ① 通过wireshark或tcpdump分析tcp通信过程
  - ② RST是发生在3次握手过程中吗? 是否是向一个未监听的端口发送SYN包?
  - ③ 客户端和服务端程序有任何一方发生了异常退出吗?
  - ④ 是否在已关闭的socket上收到了数据?
  - ⑤ 客户端和服务端程序有任何一方发生了提前close()退出吗?
- 案例代码
  - 在已经关闭的socket上收到了数据，底层协议栈会发RST
    - server.c

      ```c
      #include <sys/types.h>
      #include <sys/socket.h>
      #include <stdio.h>
      #include <netinet/in.h>
      #include <arpa/inet.h>
      #include <unistd.h>
      #include <string.h>
      #include <stdlib.h>
      #include <fcntl.h>
      #include <sys/shm.h>
      
      #define SERV_PORT 8887
      #define WAIT_COUNT 5
      
      int main(int argc, char** argv)
      {
          int listen_fd, real_fd;
          struct sockaddr_in listen_addr, client_addr;
          socklen_t len = sizeof(struct sockaddr_in);
          listen_fd = socket(AF_INET, SOCK_STREAM, 0);
          if(listen_fd == -1)
          {
              perror("socket failed  ");
              return -1;
          }
          bzero(&listen_addr, sizeof(listen_addr));
          listen_addr.sin_family = AF_INET;
          listen_addr.sin_addr.s_addr = htonl(INADDR_ANY);
          listen_addr.sin_port = htons(SERV_PORT);
          bind(listen_fd, (struct sockaddr *)&listen_addr, len);
          listen(listen_fd, WAIT_COUNT);
          while(1)
          {
              real_fd = accept(listen_fd, (struct sockaddr*)&client_addr, &len);
              if(real_fd == -1)
              {
                  perror("accep fail  ");
                  return -1;
              }
              if(fork() == 0)
              {
                  close(listen_fd);
                  char pcContent[4096];
                  read(real_fd,pcContent,4096);
                  close(real_fd);
                  exit(0);
              }
              close(real_fd);
          }
          return 0;
      }
      ```

    - client.c

      ```c
      #include <sys/types.h>
      #include <sys/socket.h>
      #include <stdio.h>
      #include <netinet/in.h>
      #include <arpa/inet.h>
      #include <unistd.h>
      #include <string.h>
      #include <stdlib.h>
      #include <fcntl.h>
      #include <sys/shm.h>
      
      #define SERV_PORT 8887
      #define WAIT_COUNT 5
      
      int main(int argc, char** argv)
      {
          int send_sk;
          struct sockaddr_in s_addr;
          socklen_t len = sizeof(s_addr);
          send_sk = socket(AF_INET, SOCK_STREAM, 0);
          if(send_sk == -1)
          {
              perror("socket failed  ");
              return -1;
          }
          bzero(&s_addr, sizeof(s_addr));
          s_addr.sin_family = AF_INET;
          s_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
          s_addr.sin_port = htons(SERV_PORT);
          if(connect(send_sk,(struct sockaddr*)&s_addr,len) == -1)
          {
              perror("connect fail  ");
              return -1;
          }
          char pcContent[4096]={0};
          // first send
          write(send_sk,pcContent,4096);
          sleep(1);
          // second send
          write(send_sk,pcContent,4096);
          close(send_sk);
          return 0;
      }
      ```

    - wireshark截图
      
      - 截图
      
        ![img](http://cdn.processon.com/636c52876376897f2b136f08?e=1668046999&token=trhI0BY8QfVrIGn9nENop6JAc6l5nZuxhjQ62UfM:Ig1CsyUWm39G-NvIycCZoC7hl6o=)
  - 接收方应用程序未接收完接收缓冲区的数据，就提前close退出，底层协议栈会发RST
    - server.c
      
      - #include <sys/types.h>
    - client.c
      
      - #include <sys/types.h>
    - wireshark截图
      
      - 截图
      
        ![img](http://cdn.processon.com/636c518d1e085317c6a1bfc5?e=1668046749&token=trhI0BY8QfVrIGn9nENop6JAc6l5nZuxhjQ62UfM:ZHkQcmqDAes0RY8bV-K-8CZqKzE=)

#### 🚩 实践三、压测nginx服务时网络延迟居高不下，该如何解决?
- 环境搭建
  - 1. nginx打开nagle算法
    - nginx配置
    - Nagle算法和...
- 分析过程

### 调优方法
#### 数据链路层
- 网卡驱动优化
  - NAPI: 中断+轮询
  - 为网卡中断配置cpu亲和性（smp_affinity），将这些中断处理程序调度到不同的 CPU 上执行
- DPDK
  - 跳过帧数复杂的linux网络协议栈，直接由用户态进程用轮询的方式，来处理网络请求

#### 传输层
- tcp
  - tcp TIME_WAIT优化
    - ① 增大处于 TIME_WAIT 状态的连接数量: net.ipv4.tcp_max_tw_buckets
      - net.ipv4.tcp_max_tw_buckets控制kernel中最多的存在的TIME_WAIT数量。
    - ② 减小 net.ipv4.tcp_fin_timeout, 让处于FIN状态的tcp连接尽早释放
    - ③ 开启端口复用 net.ipv4.tcp_tw_reuse，这样被 TIME_WAIT 状态占用的端口，能很快被用于新的连接
  - 增加可用端口号或者文件数
    - ① 增大本地端口的范围 net.ipv4.tcp_local_port_range，这样就可以支持更多连接，提高服务并发能力
    - ② linux里，一切皆是文件，socket连接也是，可增加最大文件描述符的数量（ulimit -n 10240）
  - SYN相关优化
    - ① 增大 TCP 半连接的最大数量: net.ipv4.tcp_max_syn_backlog
    - ② 减少 SYN_RECV 状态的连接重传 SYN+ACK 包的次数 : net.ipv4.tcp_synack_retries
  - 其他优化
    - tcp nagle算法
      - 启用时可提高小封包场景下的网络利用率，但同时也增加了网络延迟
    - tcp延迟确认
      - 提高某些场景下的网络利用率
- udp
  - ① 增大UDP的缓冲区大小
  - ② 跟前面 TCP 部分提到的一样，增大本地端口号的范围
  - ③ 根据 MTU 大小，调整 UDP 数据包的大小，减少或者避免分片的发生

#### 配置套接字缓冲区大小
- 参考出处: linux-4.9.229/Documentation/sysctl/net.txt
- net.core.optmem_max: 每个套接字允许的最大辅助缓冲区大小
- net.core.rmem_max: 最大接收套接字缓冲区大小(以字节为单位)
- net.core.wmem_max: 最大发送套接字缓冲区大小(以字节为单位)

#### 应用程序
- ① 使用epoll取代select和poll
- ② 尽量使用连接池，比如postgress和redis编程都支持连接池方式，可避免每次请求的时候都要建立3次握手
- ③ 为socket配置较大的套接字的缓冲区SO_SNDBUF和SO_RCVBUF
- ④ 使用缓存技术，缓存一部分实时性没那么高的数据，减少不必要的网络访问

---


