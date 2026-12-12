---
title: Android 12 / kernel 4.19 启动时间观测与优化
date: 2026-12-12
category: 性能与功耗
tags: [RK3568, Android 12, kernel 4.19, initcall_debug, 启动优化]
---

定位内核启动慢，用 `initcall_debug` 抓日志、按 initcall 耗时排序，比凭感觉猜快得多。这篇以 RK3568/Android 12 为例，实测最大的浪费是 NAND 驱动白等 780ms（板子用的 eMMC），加上 LED、OHCI 和一堆冗余传感器驱动，裁掉后预计能省 1.5～2 秒。

## 添加initcall\_debug

在kernel-4.19中添加如下修改：

```c
diff --git a/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi b/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi
index 77076e195d8d..e04ee58ab2d5 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi
@@ -6,7 +6,7 @@
 
 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0";
+               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 initcall_debug loglevel=8";
        };
 
        aliases {
```

## 内核启动完整日志（init启动前）

以下为kernel4.19内核启动时的串口输出日志：

```shell
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 4.19.232 (xxx@xxx-vm) (Android (7284624, based on r416183b) clang version 12.0.5 (https://android.googlesource.com/toolchain/llvm-project c935d99d7cf2016289302412d708641d52d2f7ee), LLD 12.0.5 (/buildbot/src/android/llvm-toolchain/out/llvm-project/lld c935d99d7cf2016289302412d708641d52d2f7ee)) #508 SMP PREEMPT Wed Sep 16 11:44:47 CST 2026
[    0.000000] Machine model:XXX RK3566 Evaluation Board
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000fe660000 (options '')
[    0.000000] bootconsole [uart8250] enabled
[    0.000000] Reserved memory: created CMA memory pool at 0x0000000010000000, size 8 MiB
[    0.000000] OF: reserved mem: initialized node cma, compatible id shared-dma-pool
[    0.000000] On node 0 totalpages: 1043968
[    0.000000]   DMA32 zone: 15288 pages used for memmap
[    0.000000]   DMA32 zone: 0 pages reserved
[    0.000000]   DMA32 zone: 978432 pages, LIFO batch:63
[    0.000000]   Normal zone: 1024 pages used for memmap
[    0.000000]   Normal zone: 65536 pages, LIFO batch:15
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: Trusted OS migration not required
[    0.000000] psci: SMC Calling Convention v1.2
[    0.000000] percpu: Embedded 24 pages/cpu s58904 r8192 d31208 u98304
[    0.000000] pcpu-alloc: s58904 r8192 d31208 u98304 alloc=24*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 1027656
[    0.000000] Kernel command line: storagemedia=emmc androidboot.storagemedia=emmc androidboot.mode=normal  androidboot.dtb_idx=0 androidboot.dtbo_idx=0  androidboot.verifiedbootstate=orange androidboot.serialno=7d3e52aabbbcdace console=ttyFIQ0 firmware_class.path=/vendor/etc/firmware init=/init rootwait ro loop.max_part=7 androidboot.console=ttyFIQ0 androidboot.wificountrycode=CN androidboot.hardware=rk30board androidboot.boot_devices=fe310000.sdhci,fe330000.nandc androidboot.selinux=permissive buildvariant=userdebug initcall_debug earlycon=uart8250,mmio32,0xfe660000 loglevel=8
[    0.000000] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes)
[    0.000000] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes)
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] software IO TLB: mapped [mem 0xe9f00000-0xedf00000] (64MB)
[    0.000000] Memory: 3978448K/4175872K available (16318K kernel code, 2642K rwdata, 9620K rodata, 1344K init, 952K bss, 189232K reserved, 8192K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=8 to nr_cpu_ids=4.
[    0.000000]  Tasks RCU enabled.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] GICv3: GIC: Using split EOI/Deactivate mode
[    0.000000] GICv3: Distributor has no Range Selector support
[    0.000000] GICv3: no VLPI support, no direct LPI support
[    0.000000] ITS [mem 0xfd440000-0xfd45ffff]
[    0.000000] ITS@0x00000000fd440000: allocated 8192 Devices @210000 (indirect, esz 8, psz 64K, shr 0)
[    0.000000] ITS@0x00000000fd440000: allocated 32768 Interrupt Collections @220000 (flat, esz 2, psz 64K, shr 0)
[    0.000000] ITS: using cache flushing for cmd queue
[    0.000000] GIC: using LPI property table @0x0000000000230000
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x00000000fd460000
[    0.000000] CPU0: using LPI pending table @0x0000000000240000
[    0.000000] GIC: using cache flushing for LPI property table
[    0.000000] random: random: get_random_bytes called from start_kernel+0x22c/0x3d0 with crng_init=0
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000004] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.001447] calling  univ8250_console_init+0x0/0x38 @ 0
[    0.001978] initcall univ8250_console_init+0x0/0x38 returned 0 after 0 usecs
[    0.002648] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=80000)
[    0.003589] pid_max: default: 32768 minimum: 301
[    0.004083] Security Framework initialized
[    0.004470] calling  selinux_init+0x0/0x1f4 @ 0
[    0.004886] SELinux:  Initializing.
[    0.005258] initcall selinux_init+0x0/0x1f4 returned 0 after 0 usecs
[    0.005859] calling  integrity_iintcache_init+0x0/0x3c @ 0
[    0.006371] initcall integrity_iintcache_init+0x0/0x3c returned 0 after 0 usecs
[    0.007072] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes)
[    0.007697] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes)
[    0.009550] calling  trace_init_flags_sys_enter+0x0/0x18 @ 1
[    0.010075] initcall trace_init_flags_sys_enter+0x0/0x18 returned 0 after 0 usecs
[    0.010762] calling  trace_init_flags_sys_exit+0x0/0x18 @ 1
[    0.011274] initcall trace_init_flags_sys_exit+0x0/0x18 returned 0 after 0 usecs
[    0.011952] calling  cpu_suspend_init+0x0/0x58 @ 1
[    0.012393] initcall cpu_suspend_init+0x0/0x58 returned 0 after 0 usecs
[    0.013033] calling  asids_init+0x0/0x10c @ 1
[    0.013436] ASID allocator initialised with 32768 entries
[    0.013933] initcall asids_init+0x0/0x10c returned 0 after 0 usecs
[    0.014501] calling  spawn_ksoftirqd+0x0/0x50 @ 1
[    0.015015] initcall spawn_ksoftirqd+0x0/0x50 returned 0 after 0 usecs
[    0.015616] calling  migration_init+0x0/0x4c @ 1
[    0.016042] initcall migration_init+0x0/0x4c returned 0 after 0 usecs
[    0.016646] calling  check_cpu_stall_init+0x0/0x28 @ 1
[    0.017120] initcall check_cpu_stall_init+0x0/0x28 returned 0 after 0 usecs
[    0.017758] calling  srcu_bootup_announce+0x0/0x44 @ 1
[    0.018229] rcu: Hierarchical SRCU implementation.
[    0.018668] initcall srcu_bootup_announce+0x0/0x44 returned 0 after 0 usecs
[    0.019306] calling  rcu_spawn_gp_kthread+0x0/0x148 @ 1
[    0.019971] initcall rcu_spawn_gp_kthread+0x0/0x148 returned 0 after 0 usecs
[    0.020633] calling  cpu_stop_init+0x0/0xcc @ 1
[    0.021146] initcall cpu_stop_init+0x0/0xcc returned 0 after 0 usecs
[    0.021732] calling  init_events+0x0/0x74 @ 1
[    0.022154] initcall init_events+0x0/0x74 returned 0 after 0 usecs
[    0.022721] calling  init_trace_printk+0x0/0x1c @ 1
[    0.023172] initcall init_trace_printk+0x0/0x1c returned 0 after 0 usecs
[    0.023786] calling  event_trace_enable_again+0x0/0x6c @ 1
[    0.024305] initcall event_trace_enable_again+0x0/0x6c returned 0 after 0 usecs
[    0.024976] calling  jump_label_init_module+0x0/0x1c @ 1
[    0.025464] initcall jump_label_init_module+0x0/0x1c returned 0 after 0 usecs
[    0.026118] calling  init_zero_pfn+0x0/0x28 @ 1
[    0.026536] initcall init_zero_pfn+0x0/0x28 returned 0 after 0 usecs
[    0.027119] calling  dynamic_debug_init+0x0/0x33c @ 1
[    0.029661] initcall dynamic_debug_init+0x0/0x33c returned 0 after 3255 usecs
[    0.030322] calling  its_pmsi_init+0x0/0x18 @ 1
[    0.030802] Platform MSI: interrupt-controller@fd440000 domain created
[    0.031674] initcall its_pmsi_init+0x0/0x18 returned 0 after 3255 usecs
[    0.032284] calling  its_pci_msi_init+0x0/0x18 @ 1
[    0.032775] PCI/MSI: /interrupt-controller@fd400000/interrupt-controller@fd440000 domain created
[    0.033793] initcall its_pci_msi_init+0x0/0x18 returned 0 after 0 usecs
[    0.034403] calling  rockchip_init_usb_uart+0x0/0x17c @ 1
[    0.034927] initcall rockchip_init_usb_uart+0x0/0x17c returned 0 after 0 usecs
[    0.035592] calling  proc_uid_sys_stats_init+0x0/0x178 @ 1
[    0.036124] initcall proc_uid_sys_stats_init+0x0/0x178 returned 0 after 0 usecs
[    0.036798] calling  cpufreq_times_init+0x0/0x74 @ 1
[    0.037259] initcall cpufreq_times_init+0x0/0x74 returned 0 after 0 usecs
[    0.037883] calling  dummy_timer_register+0x0/0x34 @ 1
[    0.038379] initcall dummy_timer_register+0x0/0x34 returned 0 after 0 usecs
[    0.039020] calling  initialize_ptr_random+0x0/0x5c @ 1
[    0.039503] initcall initialize_ptr_random+0x0/0x5c returned 0 after 0 usecs
[    0.040528] smp: Bringing up secondary CPUs ...
I/TC: Secondary CPU 1 initializing
I/TC: Secondary CPU 1 switching to normal world boot
I/TC: Secondary CPU 2 initializing
I/TC: Secondary CPU 2 switching to normal world boot
I/TC: Secondary CPU 3 initializing
I/TC: Secondary CPU 3 switching to normal world boot
[    0.042087] Detected VIPT I-cache on CPU1
[    0.042111] GICv3: CPU1: found redistributor 100 region 0:0x00000000fd480000
[    0.042146] CPU1: using LPI pending table @0x0000000000250000
[    0.042184] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.043367] Detected VIPT I-cache on CPU2
[    0.043384] GICv3: CPU2: found redistributor 200 region 0:0x00000000fd4a0000
[    0.043416] CPU2: using LPI pending table @0x0000000000260000
[    0.043445] CPU2: Booted secondary processor 0x0000000200 [0x412fd050]
[    0.044593] Detected VIPT I-cache on CPU3
[    0.044610] GICv3: CPU3: found redistributor 300 region 0:0x00000000fd4c0000
[    0.044642] CPU3: using LPI pending table @0x0000000000270000
[    0.044669] CPU3: Booted secondary processor 0x0000000300 [0x412fd050]
[    0.044743] smp: Brought up 1 node, 4 CPUs
[    0.051551] SMP: Total of 4 processors activated.
[    0.051985] CPU features: detected: GIC system register CPU interface
[    0.052586] CPU features: detected: Privileged Access Never
[    0.053097] CPU features: detected: LSE atomic instructions
[    0.053606] CPU features: detected: User Access Override
[    0.054092] CPU features: detected: 32-bit EL0 Support
[    0.054562] CPU features: detected: RAS Extension Support
[    0.061752] CPU: All CPU(s) started at EL2
[    0.062153] alternatives: patching kernel code
[    0.067691] devtmpfs: initialized
[    0.080971] calling  populate_rootfs_async+0x0/0x24 @ 1
[    0.081482] initcall populate_rootfs_async+0x0/0x24 returned 0 after 0 usecs
[    0.081867] Trying to unpack rootfs image as initramfs...
[    0.082135] calling  bpf_jit_charge_init+0x0/0x44 @ 1
[    0.083086] initcall bpf_jit_charge_init+0x0/0x44 returned 0 after 0 usecs
[    0.083715] calling  init_mmap_min_addr+0x0/0x24 @ 1
[    0.084198] initcall init_mmap_min_addr+0x0/0x24 returned 0 after 0 usecs
[    0.084825] calling  pci_realloc_setup_params+0x0/0x34 @ 1
[    0.085330] initcall pci_realloc_setup_params+0x0/0x34 returned 0 after 0 usecs
[    0.086000] calling  rockchip_soc_id_init+0x0/0xd4 @ 1
[    0.086494] initcall rockchip_soc_id_init+0x0/0xd4 returned 0 after 0 usecs
[    0.087137] calling  net_ns_init+0x0/0x134 @ 1
[    0.087781] initcall net_ns_init+0x0/0x134 returned 0 after 0 usecs
[    0.088577] calling  fpsimd_init+0x0/0x7c @ 1
[    0.088984] initcall fpsimd_init+0x0/0x7c returned 0 after 0 usecs
[    0.089551] calling  tagged_addr_init+0x0/0x30 @ 1
[    0.090001] initcall tagged_addr_init+0x0/0x30 returned 0 after 0 usecs
[    0.090609] calling  enable_mrs_emulation+0x0/0x20 @ 1
[    0.091122] initcall enable_mrs_emulation+0x0/0x20 returned 0 after 0 usecs
[    0.091764] calling  armv8_deprecated_init+0x0/0x94 @ 1
[    0.092253] Registered cp15_barrier emulation handler
[    0.092721] Registered setend emulation handler
[    0.093151] initcall armv8_deprecated_init+0x0/0x94 returned 0 after 0 usecs
[    0.093800] calling  map_entry_trampoline+0x0/0x124 @ 1
[    0.094290] initcall map_entry_trampoline+0x0/0x124 returned 0 after 0 usecs
[    0.094962] calling  alloc_frozen_cpus+0x0/0x8 @ 1
[    0.095406] initcall alloc_frozen_cpus+0x0/0x8 returned 0 after 0 usecs
[    0.096013] calling  cpu_hotplug_pm_sync_init+0x0/0x20 @ 1
[    0.096518] initcall cpu_hotplug_pm_sync_init+0x0/0x20 returned 0 after 0 usecs
[    0.097188] calling  wq_sysfs_init+0x0/0x38 @ 1
[    0.097706] initcall wq_sysfs_init+0x0/0x38 returned 0 after 0 usecs
[    0.098315] calling  ksysfs_init+0x0/0xb0 @ 1
[    0.098738] initcall ksysfs_init+0x0/0xb0 returned 0 after 0 usecs
[    0.099306] calling  pm_init+0x0/0x80 @ 1
[    0.099741] initcall pm_init+0x0/0x80 returned 0 after 0 usecs
[    0.100278] calling  em_debug_init+0x0/0x2c @ 1
[    0.100757] initcall em_debug_init+0x0/0x2c returned 0 after 0 usecs
[    0.101343] calling  rcu_set_runtime_mode+0x0/0x14 @ 1
[    0.101837] initcall rcu_set_runtime_mode+0x0/0x14 returned 0 after 0 usecs
[    0.102476] calling  rcu_spawn_tasks_kthread+0x0/0x58 @ 1
[    0.103120] initcall rcu_spawn_tasks_kthread+0x0/0x58 returned 0 after 0 usecs
[    0.103785] calling  dma_init_reserved_memory+0x0/0x8 @ 1
[    0.104281] initcall dma_init_reserved_memory+0x0/0x8 returned -12 after 0 usecs
[    0.104959] calling  init_jiffies_clocksource+0x0/0x24 @ 1
[    0.105494] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6370867519511994 ns
[    0.106391] initcall init_jiffies_clocksource+0x0/0x24 returned 0 after 0 usecs
[    0.107061] calling  futex_init+0x0/0x110 @ 1
[    0.107468] futex hash table entries: 1024 (order: 4, 65536 bytes)
[    0.108082] initcall futex_init+0x0/0x110 returned 0 after 0 usecs
[    0.108651] calling  cgroup_wq_init+0x0/0x40 @ 1
[    0.109118] initcall cgroup_wq_init+0x0/0x40 returned 0 after 0 usecs
[    0.109713] calling  cgroup1_wq_init+0x0/0x40 @ 1
[    0.110152] initcall cgroup1_wq_init+0x0/0x40 returned 0 after 0 usecs
[    0.110753] calling  cpu_pm_init+0x0/0x20 @ 1
[    0.111155] initcall cpu_pm_init+0x0/0x20 returned 0 after 0 usecs
[    0.111724] calling  cma_init_reserved_areas+0x0/0x5c @ 1
[    0.112223] initcall cma_init_reserved_areas+0x0/0x5c returned 0 after 0 usecs
[    0.112906] calling  fsnotify_init+0x0/0x54 @ 1
[    0.113351] initcall fsnotify_init+0x0/0x54 returned 0 after 0 usecs
[    0.113935] calling  filelock_init+0x0/0xc8 @ 1
[    0.114372] initcall filelock_init+0x0/0xc8 returned 0 after 0 usecs
[    0.114955] calling  init_script_binfmt+0x0/0x24 @ 1
[    0.115413] initcall init_script_binfmt+0x0/0x24 returned 0 after 0 usecs
[    0.116036] calling  init_elf_binfmt+0x0/0x24 @ 1
[    0.116582] initcall init_elf_binfmt+0x0/0x24 returned 0 after 0 usecs
[    0.116591] Freeing initrd memory: 1312K
[    0.117551] calling  init_compat_elf_binfmt+0x0/0x24 @ 1
[    0.118040] initcall init_compat_elf_binfmt+0x0/0x24 returned 0 after 0 usecs
[    0.118694] calling  configfs_init+0x0/0xb4 @ 1
[    0.119156] initcall configfs_init+0x0/0xb4 returned 0 after 0 usecs
[    0.119744] calling  debugfs_init+0x0/0x6c @ 1
[    0.120177] initcall debugfs_init+0x0/0x6c returned 0 after 0 usecs
[    0.120753] calling  tracefs_init+0x0/0x4c @ 1
[    0.121168] initcall tracefs_init+0x0/0x4c returned 0 after 0 usecs
[    0.121745] calling  prandom_init_early+0x0/0x12c @ 1
[    0.122211] initcall prandom_init_early+0x0/0x12c returned 0 after 0 usecs
[    0.122840] calling  pinctrl_init+0x0/0xc0 @ 1
[    0.123248] pinctrl core: initialized pinctrl subsystem
[    0.123780] initcall pinctrl_init+0x0/0xc0 returned 0 after 3255 usecs
[    0.124380] calling  gpiolib_dev_init+0x0/0xec @ 1
[    0.124864] initcall gpiolib_dev_init+0x0/0xec returned 0 after 0 usecs
[    0.125472] calling  regulator_init+0x0/0xa4 @ 1
[    0.126171] probe of reg-dummy returned 1 after 0 usecs
[    0.126669] initcall regulator_init+0x0/0xa4 returned 0 after 0 usecs
[    0.127278] calling  iommu_init+0x0/0x3c @ 1
[    0.127679] initcall iommu_init+0x0/0x3c returned 0 after 0 usecs
[    0.128240] calling  component_debug_init+0x0/0x2c @ 1
[    0.128721] initcall component_debug_init+0x0/0x2c returned 0 after 0 usecs
[    0.129360] calling  genpd_bus_init+0x0/0x1c @ 1
[    0.129808] initcall genpd_bus_init+0x0/0x1c returned 0 after 0 usecs
[    0.130402] calling  register_cpufreq_notifier+0x0/0x44 @ 1
[    0.130928] initcall register_cpufreq_notifier+0x0/0x44 returned -22 after 0 usecs
[    0.131624] calling  opp_debug_init+0x0/0x4c @ 1
[    0.132057] initcall opp_debug_init+0x0/0x4c returned 0 after 0 usecs
[    0.132647] calling  cpufreq_core_init+0x0/0x50 @ 1
[    0.133103] initcall cpufreq_core_init+0x0/0x50 returned 0 after 0 usecs
[    0.133719] calling  cpuidle_init+0x0/0x48 @ 1
[    0.134137] initcall cpuidle_init+0x0/0x48 returned 0 after 0 usecs
[    0.134725] calling  sock_init+0x0/0xbc @ 1
[    0.135380] initcall sock_init+0x0/0xbc returned 0 after 0 usecs
[    0.135933] calling  net_inuse_init+0x0/0x2c @ 1
[    0.136365] initcall net_inuse_init+0x0/0x2c returned 0 after 0 usecs
[    0.136956] calling  net_defaults_init+0x0/0x2c @ 1
[    0.137405] initcall net_defaults_init+0x0/0x2c returned 0 after 0 usecs
[    0.138019] calling  init_default_flow_dissectors+0x0/0x5c @ 1
[    0.138570] initcall init_default_flow_dissectors+0x0/0x5c returned 0 after 0 usecs
[    0.139273] calling  netlink_proto_init+0x0/0x128 @ 1
[    0.139787] NET: Registered protocol family 16
[    0.140236] initcall netlink_proto_init+0x0/0x128 returned 0 after 0 usecs
[    0.141099] calling  debug_monitors_init+0x0/0x34 @ 1
[    0.141659] initcall debug_monitors_init+0x0/0x34 returned 0 after 0 usecs
[    0.142309] calling  schedtune_init+0x0/0xe8 @ 1
[    0.142734] schedtune: configured to support 6 boost groups
[    0.143245] initcall schedtune_init+0x0/0xe8 returned 0 after 0 usecs
[    0.143838] calling  irq_sysfs_init+0x0/0xc4 @ 1
[    0.144344] initcall irq_sysfs_init+0x0/0xc4 returned 0 after 0 usecs
[    0.144937] calling  audit_init+0x0/0x180 @ 1
[    0.145345] audit: initializing netlink subsys (disabled)
[    0.146013] initcall audit_init+0x0/0x180 returned 0 after 3255 usecs
[    0.146018] audit: type=2000 audit(0.133:1): state=initialized audit_enabled=0 res=1
[    0.147316] calling  release_early_probes+0x0/0x54 @ 1
[    0.147789] initcall release_early_probes+0x0/0x54 returned 0 after 0 usecs
[    0.148429] calling  init_per_zone_wmark_min+0x0/0x70 @ 1
[    0.148930] initcall init_per_zone_wmark_min+0x0/0x70 returned 0 after 0 usecs
[    0.149608] calling  bdi_class_init+0x0/0x64 @ 1
[    0.150063] initcall bdi_class_init+0x0/0x64 returned 0 after 0 usecs
[    0.150655] calling  mm_sysfs_init+0x0/0x3c @ 1
[    0.151078] initcall mm_sysfs_init+0x0/0x3c returned 0 after 0 usecs
[    0.151662] calling  ramoops_init+0x0/0x60 @ 1
[    0.152090] initcall ramoops_init+0x0/0x60 returned 0 after 0 usecs
[    0.152668] calling  rockchip_pinctrl_drv_register+0x0/0x20 @ 1
[    0.153241] initcall rockchip_pinctrl_drv_register+0x0/0x20 returned 0 after 0 usecs
[    0.153951] calling  gpiolib_sysfs_init+0x0/0xb0 @ 1
[    0.154425] initcall gpiolib_sysfs_init+0x0/0xb0 returned 0 after 0 usecs
[    0.155047] calling  rockchip_gpio_init+0x0/0x20 @ 1
[    0.155521] initcall rockchip_gpio_init+0x0/0x20 returned 0 after 0 usecs
[    0.156144] calling  pcibus_class_init+0x0/0x24 @ 1
[    0.156615] initcall pcibus_class_init+0x0/0x24 returned 0 after 0 usecs
[    0.157231] calling  pci_driver_init+0x0/0x2c @ 1
[    0.157713] initcall pci_driver_init+0x0/0x2c returned 0 after 0 usecs
[    0.158314] calling  backlight_class_init+0x0/0xc4 @ 1
[    0.158797] initcall backlight_class_init+0x0/0xc4 returned 0 after 0 usecs
[    0.159436] calling  amba_init+0x0/0x1c @ 1
[    0.159841] initcall amba_init+0x0/0x1c returned 0 after 0 usecs
[    0.160405] calling  rockchip_grf_init+0x0/0x1ac @ 1
[    0.162100] initcall rockchip_grf_init+0x0/0x1ac returned -19 after 0 usecs
[    0.162741] calling  rockchip_pm_domain_drv_register+0x0/0x20 @ 1
[    0.163319] initcall rockchip_pm_domain_drv_register+0x0/0x20 returned 0 after 0 usecs
[    0.164061] calling  tty_class_init+0x0/0x48 @ 1
[    0.164500] initcall tty_class_init+0x0/0x48 returned 0 after 0 usecs
[    0.165092] calling  iommu_dev_init+0x0/0x24 @ 1
[    0.165527] initcall iommu_dev_init+0x0/0x24 returned 0 after 0 usecs
[    0.166119] calling  mipi_dsi_bus_init+0x0/0x1c @ 1
[    0.166587] initcall mipi_dsi_bus_init+0x0/0x1c returned 0 after 0 usecs
[    0.167204] calling  wakeup_sources_debugfs_init+0x0/0x3c @ 1
[    0.167774] initcall wakeup_sources_debugfs_init+0x0/0x3c returned 0 after 0 usecs
[    0.168469] calling  wakeup_sources_sysfs_init+0x0/0x3c @ 1
[    0.168999] initcall wakeup_sources_sysfs_init+0x0/0x3c returned 0 after 0 usecs
[    0.169678] calling  regmap_initcall+0x0/0x18 @ 1
[    0.170167] initcall regmap_initcall+0x0/0x18 returned 0 after 0 usecs
[    0.170768] calling  sram_init+0x0/0x20 @ 1
[    0.171191] initcall sram_init+0x0/0x20 returned 0 after 0 usecs
[    0.171745] calling  syscon_init+0x0/0x20 @ 1
[    0.172163] initcall syscon_init+0x0/0x20 returned 0 after 0 usecs
[    0.172732] calling  spi_init+0x0/0x9c @ 1
[    0.173138] initcall spi_init+0x0/0x9c returned 0 after 0 usecs
[    0.173685] calling  i2c_init+0x0/0xd4 @ 1
[    0.174101] initcall i2c_init+0x0/0xd4 returned 0 after 0 usecs
[    0.174658] calling  init_menu+0x0/0x1c @ 1
[    0.175088] cpuidle: using governor menu
[    0.175453] initcall init_menu+0x0/0x1c returned 0 after 0 usecs
[    0.176005] calling  fiq_debugger_init+0x0/0x158 @ 1
[    0.176476] Registered FIQ tty driver
[    0.176836] initcall fiq_debugger_init+0x0/0x158 returned 0 after 0 usecs
[    0.177463] calling  kobject_uevent_init+0x0/0x1c @ 1
[    0.177947] initcall kobject_uevent_init+0x0/0x1c returned 0 after 0 usecs
[    0.178804] calling  debug_traps_init+0x0/0x54 @ 1
[    0.179247] initcall debug_traps_init+0x0/0x54 returned 0 after 0 usecs
[    0.179853] calling  reserve_memblock_reserved_regions+0x0/0x120 @ 1
[    0.180473] initcall reserve_memblock_reserved_regions+0x0/0x120 returned 0 after 0 usecs
[    0.181223] calling  aarch32_alloc_vdso_pages+0x0/0xd8 @ 1
[    0.181731] initcall aarch32_alloc_vdso_pages+0x0/0xd8 returned 0 after 0 usecs
[    0.182412] calling  vdso_init+0x0/0x168 @ 1
[    0.182808] initcall vdso_init+0x0/0x168 returned 0 after 0 usecs
[    0.183368] calling  arch_hw_breakpoint_init+0x0/0xf0 @ 1
[    0.183863] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.184590] initcall arch_hw_breakpoint_init+0x0/0xf0 returned 0 after 0 usecs
[    0.185254] calling  arm64_dma_init+0x0/0x98 @ 1
[    0.185790] DMA: preallocated 256 KiB pool for atomic allocations
[    0.186351] initcall arm64_dma_init+0x0/0x98 returned 0 after 3255 usecs
[    0.186967] calling  __iommu_dma_init+0x0/0x14 @ 1
[    0.187421] initcall __iommu_dma_init+0x0/0x14 returned 0 after 0 usecs
[    0.188027] calling  dma_channel_table_init+0x0/0x114 @ 1
[    0.188543] initcall dma_channel_table_init+0x0/0x114 returned 0 after 0 usecs
[    0.189217] calling  dma_bus_init+0x0/0x2c @ 1
[    0.189655] initcall dma_bus_init+0x0/0x2c returned 0 after 0 usecs
[    0.190232] calling  rockchip_debug_init+0x0/0x130 @ 1
[    0.191263] initcall rockchip_debug_init+0x0/0x130 returned 0 after 0 usecs
[    0.191904] calling  rockchip_clocks_loader_protect+0x0/0x9c @ 1
[    0.193931] initcall rockchip_clocks_loader_protect+0x0/0x9c returned 0 after 3255 usecs
[    0.194679] calling  of_platform_default_populate_init+0x0/0xc8 @ 1
[    0.195474] ramoops: dmesg-0 0x20000@0x0000000000110000
[    0.195989] ramoops: console 0x80000@0x0000000000130000
[    0.196482] ramoops: pmsg    0x50000@0x00000000001b0000
[    0.197813] console [pstore-1] enabled
[    0.198331] pstore: Registered ramoops as persistent store backend
[    0.198900] ramoops: attached 0xf0000@0x110000, ecc: 0/0
[    0.199426] probe of 110000.ramoops returned 1 after 6666 usecs
[    0.202598] probe of fdcb0000.syscon returned -517 after 0 usecs
[    0.203327] probe of fdcc0000.sram returned -517 after 0 usecs
[    0.204195] probe of fdd90000.power-management:power-controller returned -517 after 0 usecs
[    0.213276] probe of pinctrl returned -517 after 0 usecs
[    0.215610] probe of fdcb0000.syscon returned 1 after 0 usecs
[    0.216228] probe of fdcc0000.sram returned 1 after 0 usecs
[    0.217919] probe of fdd90000.power-management:power-controller returned 1 after 0 usecs
[    0.221468] rockchip-gpio fdd60000.gpio: probed gpio0 (fdd60000.gpio)
[    0.222081] probe of fdd60000.gpio returned 1 after 0 usecs
[    0.222918] rockchip-gpio fe740000.gpio: probed gpio1 (fe740000.gpio)
[    0.223553] probe of fe740000.gpio returned 1 after 3333 usecs
[    0.224408] rockchip-gpio fe750000.gpio: probed gpio2 (fe750000.gpio)
[    0.225016] probe of fe750000.gpio returned 1 after 0 usecs
[    0.225847] rockchip-gpio fe760000.gpio: probed gpio3 (fe760000.gpio)
[    0.226456] probe of fe760000.gpio returned 1 after 0 usecs
[    0.227295] rockchip-gpio fe770000.gpio: probed gpio4 (fe770000.gpio)
[    0.227903] probe of fe770000.gpio returned 1 after 0 usecs
[    0.228455] rockchip-pinctrl pinctrl: probed pinctrl
[    0.228926] probe of pinctrl returned 1 after 10000 usecs
[    0.229601] initcall of_platform_default_populate_init+0x0/0xc8 returned 0 after 32552 usecs
[    0.230630] calling  topology_init+0x0/0x9c @ 1
[    0.231294] initcall topology_init+0x0/0x9c returned 0 after 0 usecs
[    0.231883] calling  uid_cache_init+0x0/0x98 @ 1
[    0.232337] initcall uid_cache_init+0x0/0x98 returned 0 after 0 usecs
[    0.232932] calling  param_sysfs_init+0x0/0x6c @ 1
[    0.240688] initcall param_sysfs_init+0x0/0x6c returned 0 after 9765 usecs
[    0.241325] calling  user_namespace_sysctl_init+0x0/0x4c @ 1
[    0.241874] initcall user_namespace_sysctl_init+0x0/0x4c returned 0 after 0 usecs
[    0.242561] calling  proc_schedstat_init+0x0/0x38 @ 1
[    0.243037] initcall proc_schedstat_init+0x0/0x38 returned 0 after 0 usecs
[    0.243669] calling  pm_sysrq_init+0x0/0x24 @ 1
[    0.244150] initcall pm_sysrq_init+0x0/0x24 returned 0 after 0 usecs
[    0.244739] calling  create_proc_profile+0x0/0xdc @ 1
[    0.245206] initcall create_proc_profile+0x0/0xdc returned 0 after 0 usecs
[    0.245839] calling  cgroup_sysfs_init+0x0/0x24 @ 1
[    0.246302] initcall cgroup_sysfs_init+0x0/0x24 returned 0 after 0 usecs
[    0.246920] calling  cgroup_namespaces_init+0x0/0x8 @ 1
[    0.247401] initcall cgroup_namespaces_init+0x0/0x8 returned 0 after 0 usecs
[    0.248079] calling  hung_task_init+0x0/0x74 @ 1
[    0.248660] initcall hung_task_init+0x0/0x74 returned 0 after 0 usecs
[    0.249257] calling  dev_map_init+0x0/0x20 @ 1
[    0.249671] initcall dev_map_init+0x0/0x20 returned 0 after 0 usecs
[    0.250247] calling  stack_map_init+0x0/0x90 @ 1
[    0.250689] initcall stack_map_init+0x0/0x90 returned 0 after 0 usecs
[    0.251283] calling  oom_init+0x0/0x54 @ 1
[    0.251751] initcall oom_init+0x0/0x54 returned 0 after 0 usecs
[    0.252298] calling  default_bdi_init+0x0/0x4c @ 1
[    0.252916] initcall default_bdi_init+0x0/0x4c returned 0 after 0 usecs
[    0.253526] calling  cgwb_init+0x0/0x44 @ 1
[    0.253922] initcall cgwb_init+0x0/0x44 returned 0 after 0 usecs
[    0.254490] calling  percpu_enable_async+0x0/0x14 @ 1
[    0.254958] initcall percpu_enable_async+0x0/0x14 returned 0 after 0 usecs
[    0.255589] calling  kcompactd_init+0x0/0x64 @ 1
[    0.256094] initcall kcompactd_init+0x0/0x64 returned 0 after 0 usecs
[    0.256692] calling  init_user_reserve+0x0/0x2c @ 1
[    0.257144] initcall init_user_reserve+0x0/0x2c returned 0 after 0 usecs
[    0.257761] calling  init_admin_reserve+0x0/0x2c @ 1
[    0.258234] initcall init_admin_reserve+0x0/0x2c returned 0 after 0 usecs
[    0.258862] calling  init_reserve_notifier+0x0/0x8 @ 1
[    0.259336] initcall init_reserve_notifier+0x0/0x8 returned 0 after 0 usecs
[    0.259976] calling  swap_init_sysfs+0x0/0x78 @ 1
[    0.260420] initcall swap_init_sysfs+0x0/0x78 returned 0 after 0 usecs
[    0.261022] calling  swapfile_init+0x0/0x58 @ 1
[    0.261440] initcall swapfile_init+0x0/0x58 returned 0 after 0 usecs
[    0.262035] calling  ksm_init+0x0/0xf4 @ 1
[    0.262532] initcall ksm_init+0x0/0xf4 returned 0 after 0 usecs
[    0.263080] calling  mem_cgroup_init+0x0/0x128 @ 1
[    0.263533] initcall mem_cgroup_init+0x0/0x128 returned 0 after 0 usecs
[    0.264142] calling  mem_cgroup_swap_init+0x0/0x88 @ 1
[    0.264627] initcall mem_cgroup_swap_init+0x0/0x88 returned 0 after 0 usecs
[    0.265267] calling  sel_ib_pkey_init+0x0/0x40 @ 1
[    0.265726] initcall sel_ib_pkey_init+0x0/0x40 returned 0 after 0 usecs
[    0.266335] calling  crypto_wq_init+0x0/0x44 @ 1
[    0.266843] initcall crypto_wq_init+0x0/0x44 returned 0 after 0 usecs
[    0.267448] calling  cryptomgr_init+0x0/0x1c @ 1
[    0.267877] initcall cryptomgr_init+0x0/0x1c returned 0 after 0 usecs
[    0.268469] calling  cryptd_init+0x0/0x110 @ 1
[    0.268881] cryptd: max_cpu_qlen set to 1000
[    0.269277] initcall cryptd_init+0x0/0x110 returned 0 after 0 usecs
[    0.269853] calling  init_bio+0x0/0x74 @ 1
[    0.270276] initcall init_bio+0x0/0x74 returned 0 after 0 usecs
[    0.270834] calling  blk_settings_init+0x0/0x30 @ 1
[    0.271285] initcall blk_settings_init+0x0/0x30 returned 0 after 0 usecs
[    0.271901] calling  blk_ioc_init+0x0/0x38 @ 1
[    0.272320] initcall blk_ioc_init+0x0/0x38 returned 0 after 0 usecs
[    0.272898] calling  blk_softirq_init+0x0/0xb4 @ 1
[    0.273341] initcall blk_softirq_init+0x0/0xb4 returned 0 after 0 usecs
[    0.273950] calling  blk_mq_init+0x0/0x38 @ 1
[    0.274365] initcall blk_mq_init+0x0/0x38 returned 0 after 0 usecs
[    0.274937] calling  genhd_device_init+0x0/0x8c @ 1
[    0.275838] initcall genhd_device_init+0x0/0x8c returned 0 after 0 usecs
[    0.276459] calling  gpiolib_debugfs_init+0x0/0x34 @ 1
[    0.276960] initcall gpiolib_debugfs_init+0x0/0x34 returned 0 after 0 usecs
[    0.277613] calling  pwm_debugfs_init+0x0/0x34 @ 1
[    0.278065] initcall pwm_debugfs_init+0x0/0x34 returned 0 after 0 usecs
[    0.278674] calling  pwm_sysfs_init+0x0/0x24 @ 1
[    0.279116] initcall pwm_sysfs_init+0x0/0x24 returned 0 after 0 usecs
[    0.279711] calling  pci_slot_init+0x0/0x58 @ 1
[    0.280137] initcall pci_slot_init+0x0/0x58 returned 0 after 0 usecs
[    0.280722] calling  fbmem_init+0x0/0xf8 @ 1
[    0.281157] initcall fbmem_init+0x0/0xf8 returned 0 after 0 usecs
[    0.281719] calling  rk_fiqdbg_init+0x0/0x28 @ 1
[[    0.283030] console [ttyFIQ0] enabled
    0.283030] console [ttyFIQ0] enabled
[    0.283696] bootconsole [uart8250] disabled
[    0.283696] bootconsole [uart8250] disabled
[    0.284232] Registered fiq debugger ttyFIQ0
[    0.284261] probe of fiq_debugger.0 returned 1 after 0 usecs
[    0.284297] probe of fiq-debugger returned 1 after 0 usecs
[    0.284346] initcall rk_fiqdbg_init+0x0/0x28 returned 0 after 0 usecs
[    0.284362] calling  regulator_fixed_voltage_init+0x0/0x20 @ 1
[    0.284836] probe of fcs960-poweren returned 1 after 3333 usecs
[    0.285036] probe of fcs960-power returned 1 after 0 usecs
[    0.285239] probe of fcs960-vccioen returned 1 after 0 usecs
[    0.285436] probe of ab6132bs-poweren returned 1 after 0 usecs
[    0.285637] probe of ab6132bs-vccioen returned 1 after 0 usecs
[    0.285836] probe of printer-poweren returned 1 after 0 usecs
[    0.286037] probe of hub-poweren returned 1 after 0 usecs
[    0.286238] probe of vcc3v3-lcd-edp returned 1 after 0 usecs
[    0.286449] probe of vcc12v-lcd-bl returned 1 after 0 usecs
[    0.286634] probe of dc-12v returned 1 after 0 usecs
[    0.286708] vcc3v3_sys: supplied by dc_12v
[    0.286893] probe of vcc3v3-sys returned 1 after 0 usecs
[    0.286959] vcc5v0_sys: supplied by dc_12v
[    0.287128] probe of vcc5v0-sys returned 1 after 0 usecs
[    0.287184] initcall regulator_fixed_voltage_init+0x0/0x20 returned 0 after 3255 usecs
[    0.287201] calling  gpio_regulator_init+0x0/0x20 @ 1
[    0.287480] initcall gpio_regulator_init+0x0/0x20 returned 0 after 0 usecs
[    0.287497] calling  misc_init+0x0/0xec @ 1
[    0.287536] initcall misc_init+0x0/0xec returned 0 after 0 usecs
[    0.287552] calling  rk_iommu_init+0x0/0x20 @ 1
[    0.287718] rk_iommu fde4b000.iommu: version = 2
[    0.288064] probe of fde4b000.iommu returned 1 after 0 usecs
[    0.288136] rk_iommu fdea0800.iommu: version = 2
[    0.288320] probe of fdea0800.iommu returned 1 after 3333 usecs
[    0.288379] rk_iommu fded0480.iommu: version = 2
[    0.288568] probe of fded0480.iommu returned 1 after 0 usecs
[    0.288654] rk_iommu fdee0800.iommu: version = 2
[    0.288830] probe of fdee0800.iommu returned 1 after 0 usecs
[    0.288915] rk_iommu fdef0800.iommu: version = 2
[    0.289085] probe of fdef0800.iommu returned 1 after 0 usecs
[    0.289144] rk_iommu fdf40f00.iommu: version = 2
[    0.289352] probe of fdf40f00.iommu returned 1 after 0 usecs
[    0.289411] rk_iommu fdf80800.iommu: version = 2
[    0.289588] probe of fdf80800.iommu returned 1 after 0 usecs
[    0.289653] rk_iommu fdfe0800.iommu: version = 2
[    0.289835] probe of fdfe0800.iommu returned 1 after 0 usecs
[    0.289920] rk_iommu fdff1a00.iommu: version = 2
[    0.290089] probe of fdff1a00.iommu returned 1 after 0 usecs
[    0.290138] rk_iommu fe043e00.iommu: version = 2
[    0.290275] probe of fe043e00.iommu returned 1 after 0 usecs
[    0.290461] initcall rk_iommu_init+0x0/0x20 returned 0 after 3255 usecs
[    0.290481] calling  register_cpu_capacity_sysctl+0x0/0xb8 @ 1
[    0.290511] initcall register_cpu_capacity_sysctl+0x0/0xb8 returned 0 after 0 usecs
[    0.290526] calling  dma_buf_init+0x0/0x68 @ 1
[    0.290622] initcall dma_buf_init+0x0/0x68 returned 0 after 0 usecs
[    0.290640] calling  dma_heap_init+0x0/0xd8 @ 1
[    0.290684] initcall dma_heap_init+0x0/0xd8 returned 0 after 0 usecs
[    0.290700] calling  init_scsi+0x0/0x9c @ 1
[    0.290868] SCSI subsystem initialized
[    0.290886] initcall init_scsi+0x0/0x9c returned 0 after 0 usecs
[    0.290900] calling  ata_init+0x0/0x40 @ 1
[    0.290943] libata version 3.00 loaded.
[    0.290959] initcall ata_init+0x0/0x40 returned 0 after 0 usecs
[    0.290973] calling  phy_init+0x0/0x68 @ 1
[    0.291042] initcall phy_init+0x0/0x68 returned 0 after 0 usecs
[    0.291058] calling  usb_init+0x0/0x14c @ 1
[    0.291184] usbcore: registered new interface driver usbfs
[    0.291231] usbcore: registered new interface driver hub
[    0.291272] usbcore: registered new device driver usb
[    0.291288] initcall usb_init+0x0/0x14c returned 0 after 0 usecs
[    0.291303] calling  usb_udc_init+0x0/0x68 @ 1
[    0.291327] initcall usb_udc_init+0x0/0x68 returned 0 after 0 usecs
[    0.291342] calling  input_init+0x0/0x98 @ 1
[    0.291374] initcall input_init+0x0/0x98 returned 0 after 0 usecs
[    0.291389] calling  wacom_init+0x0/0x20 @ 1
[    0.291420] initcall wacom_init+0x0/0x20 returned 0 after 0 usecs
[    0.291435] calling  rtc_init+0x0/0x68 @ 1
[    0.291460] initcall rtc_init+0x0/0x68 returned 0 after 0 usecs
[    0.291476] calling  i2c_gpio_init+0x0/0x48 @ 1
[    0.291748] initcall i2c_gpio_init+0x0/0x48 returned 0 after 0 usecs
[    0.291764] calling  media_devnode_init+0x0/0x90 @ 1
[    0.291775] media: Linux media interface: v0.10
[    0.291815] initcall media_devnode_init+0x0/0x90 returned 0 after 0 usecs
[    0.291831] calling  videodev_init+0x0/0x94 @ 1
[    0.291842] videodev: Linux video capture interface: v2.00
[    0.291867] initcall videodev_init+0x0/0x94 returned 0 after 0 usecs
[    0.291881] calling  cec_devnode_init+0x0/0xbc @ 1
[    0.291926] initcall cec_devnode_init+0x0/0xbc returned 0 after 0 usecs
[    0.291943] calling  pps_init+0x0/0xc8 @ 1
[    0.291973] pps_core: LinuxPPS API ver. 1 registered
[    0.291985] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.292000] initcall pps_init+0x0/0xc8 returned 0 after 0 usecs
[    0.292013] calling  ptp_init+0x0/0xb4 @ 1
[    0.292036] PTP clock support registered
[    0.292051] initcall ptp_init+0x0/0xb4 returned 0 after 0 usecs
[    0.292065] calling  power_supply_class_init+0x0/0x54 @ 1
[    0.292090] initcall power_supply_class_init+0x0/0x54 returned 0 after 0 usecs
[    0.292105] calling  hwmon_init+0x0/0x48 @ 1
[    0.292129] initcall hwmon_init+0x0/0x48 returned 0 after 0 usecs
[    0.292144] calling  mmc_init+0x0/0x48 @ 1
[    0.292198] initcall mmc_init+0x0/0x48 returned 0 after 0 usecs
[    0.292214] calling  leds_init+0x0/0x54 @ 1
[    0.292238] initcall leds_init+0x0/0x54 returned 0 after 0 usecs
[    0.292253] calling  scmi_driver_init+0x0/0x38 @ 1
[    0.292408] arm-scmi firmware:scmi: SCMI Protocol v2.0 'rockchip:' Firmware version 0x0
[    0.292497] probe of firmware:scmi returned 1 after 0 usecs
[    0.292716] initcall scmi_driver_init+0x0/0x38 returned 0 after 0 usecs
[    0.292735] calling  ion_device_create+0x0/0x1b0 @ 1
[    0.292953] initcall ion_device_create+0x0/0x1b0 returned 0 after 0 usecs
[    0.292972] calling  rk3368_mbox_init+0x0/0x20 @ 1
[    0.293156] initcall rk3368_mbox_init+0x0/0x20 returned 0 after 0 usecs
[    0.293173] calling  rockchip_mbox_scpi_init+0x0/0x20 @ 1
[    0.293323] initcall rockchip_mbox_scpi_init+0x0/0x20 returned 0 after 0 usecs
[    0.293339] calling  devfreq_init+0x0/0xc8 @ 1
[    0.293498] initcall devfreq_init+0x0/0xc8 returned 0 after 0 usecs
[    0.293516] calling  devfreq_event_init+0x0/0x70 @ 1
[    0.293582] initcall devfreq_event_init+0x0/0x70 returned 0 after 0 usecs
[    0.293601] calling  devfreq_simple_ondemand_init+0x0/0x1c @ 1
[    0.293616] initcall devfreq_simple_ondemand_init+0x0/0x1c returned 0 after 0 usecs
[    0.293630] calling  devfreq_performance_init+0x0/0x1c @ 1
[    0.293643] initcall devfreq_performance_init+0x0/0x1c returned 0 after 0 usecs
[    0.293656] calling  devfreq_powersave_init+0x0/0x1c @ 1
[    0.293668] initcall devfreq_powersave_init+0x0/0x1c returned 0 after 0 usecs
[    0.293680] calling  devfreq_userspace_init+0x0/0x1c @ 1
[    0.293693] initcall devfreq_userspace_init+0x0/0x1c returned 0 after 0 usecs
[    0.293706] calling  iio_init+0x0/0x9c @ 1
[    0.293755] initcall iio_init+0x0/0x9c returned 0 after 0 usecs
[    0.293773] calling  arm_pmu_hp_init+0x0/0x60 @ 1
[    0.293789] initcall arm_pmu_hp_init+0x0/0x60 returned 0 after 0 usecs
[    0.293801] calling  ras_init+0x0/0x18 @ 1
[    0.293826] initcall ras_init+0x0/0x18 returned 0 after 0 usecs
[    0.293841] calling  nvmem_init+0x0/0x1c @ 1
[    0.293876] initcall nvmem_init+0x0/0x1c returned 0 after 0 usecs
[    0.293891] calling  rockchip_efuse_module_init+0x0/0x28 @ 1
[    0.294354] initcall rockchip_efuse_module_init+0x0/0x28 returned -19 after 0 usecs
[    0.294370] calling  rockchip_otp_module_init+0x0/0x28 @ 1
[    0.294722] probe of fe38c000.otp returned 1 after 0 usecs
[    0.294809] initcall rockchip_otp_module_init+0x0/0x28 returned 0 after 0 usecs
[    0.294824] calling  tee_init+0x0/0xac @ 1
[    0.294853] initcall tee_init+0x0/0xac returned 0 after 0 usecs
[    0.294869] calling  init_soundcore+0x0/0x48 @ 1
[    0.294894] initcall init_soundcore+0x0/0x48 returned 0 after 0 usecs
[    0.294908] calling  alsa_sound_init+0x0/0xa8 @ 1
[    0.294940] Advanced Linux Sound Architecture Driver Initialized.
[    0.294954] initcall alsa_sound_init+0x0/0xa8 returned 0 after 0 usecs
[    0.294969] calling  proto_init+0x0/0x1c @ 1
[    0.294988] initcall proto_init+0x0/0x1c returned 0 after 0 usecs
[    0.295002] calling  net_dev_init+0x0/0x290 @ 1
[    0.295275] initcall net_dev_init+0x0/0x290 returned 0 after 0 usecs
[    0.295292] calling  neigh_init+0x0/0xa0 @ 1
[    0.295310] initcall neigh_init+0x0/0xa0 returned 0 after 0 usecs
[    0.295324] calling  fib_notifier_init+0x0/0x1c @ 1
[    0.295338] initcall fib_notifier_init+0x0/0x1c returned 0 after 0 usecs
[    0.295351] calling  fib_rules_init+0x0/0xd4 @ 1
[    0.295373] initcall fib_rules_init+0x0/0xd4 returned 0 after 0 usecs
[    0.295388] calling  pktsched_init+0x0/0x134 @ 1
[    0.295411] initcall pktsched_init+0x0/0x134 returned 0 after 0 usecs
[    0.295425] calling  tc_filter_init+0x0/0x11c @ 1
[    0.295453] initcall tc_filter_init+0x0/0x11c returned 0 after 0 usecs
[    0.295468] calling  tc_action_init+0x0/0x80 @ 1
[    0.295490] initcall tc_action_init+0x0/0x80 returned 0 after 0 usecs
[    0.295504] calling  genl_init+0x0/0x40 @ 1
[    0.295555] initcall genl_init+0x0/0x40 returned 0 after 0 usecs
[    0.295572] calling  bt_init+0x0/0xc0 @ 1
[    0.295584] Bluetooth: Core ver 2.22
[    0.295621] NET: Registered protocol family 31
[    0.295634] Bluetooth: HCI device and connection manager initialized
[    0.295650] Bluetooth: HCI socket layer initialized
[    0.295664] Bluetooth: L2CAP socket layer initialized
[    0.295694] Bluetooth: SCO socket layer initialized
[    0.295717] initcall bt_init+0x0/0xc0 returned 0 after 0 usecs
[    0.295733] calling  wireless_nlevent_init+0x0/0x50 @ 1
[    0.295749] initcall wireless_nlevent_init+0x0/0x50 returned 0 after 0 usecs
[    0.295762] calling  ieee80211_init+0x0/0x48 @ 1
[    0.295782] initcall ieee80211_init+0x0/0x48 returned 0 after 0 usecs
[    0.295791] calling  rfkill_init+0x0/0x12c @ 1
[    0.295945] initcall rfkill_init+0x0/0x12c returned 0 after 0 usecs
[    0.295989] calling  scmi_clocks_driver_init+0x0/0x28 @ 1
[    0.297000] probe of scmi_dev.1 returned 1 after 0 usecs
[    0.297084] initcall scmi_clocks_driver_init+0x0/0x28 returned 0 after 0 usecs
[    0.297101] calling  rockchip_cpuinfo_init+0x0/0x20 @ 1
[    0.297288] rockchip-cpuinfo cpuinfo: SoC            : 35663000
[    0.297305] rockchip-cpuinfo cpuinfo: Serial         : 67361ff290394a56
[    0.297335] probe of cpuinfo returned 1 after 0 usecs
[    0.297614] initcall rockchip_cpuinfo_init+0x0/0x20 returned 0 after 0 usecs
[    0.297630] calling  xz3216_module_init+0x0/0x48 @ 1
[    0.297663] initcall xz3216_module_init+0x0/0x48 returned 0 after 0 usecs
[    0.297679] calling  watchdog_init+0x0/0x24 @ 1
[    0.297830] initcall watchdog_init+0x0/0x24 returned 0 after 0 usecs
[    0.298070] calling  create_debug_debugfs_entry+0x0/0x30 @ 1
[    0.298108] initcall create_debug_debugfs_entry+0x0/0x30 returned 0 after 0 usecs
[    0.298124] calling  sugov_register+0x0/0x1c @ 1
[    0.298138] initcall sugov_register+0x0/0x1c returned 0 after 0 usecs
[    0.298174] calling  clocksource_done_booting+0x0/0x54 @ 1
[    0.298226] clocksource: Switched to clocksource arch_sys_counter
[    0.298242] initcall clocksource_done_booting+0x0/0x54 returned 0 after 23 usecs
[    0.298257] calling  tracer_init_tracefs+0x0/0x20c @ 1
[    0.344679] initcall tracer_init_tracefs+0x0/0x20c returned 0 after 45308 usecs
[    0.344712] calling  init_trace_printk_function_export+0x0/0x40 @ 1
[    0.344736] initcall init_trace_printk_function_export+0x0/0x40 returned 0 after 7 usecs
[    0.344750] calling  init_uprobe_trace+0x0/0x6c @ 1
[    0.344774] initcall init_uprobe_trace+0x0/0x6c returned 0 after 10 usecs
[    0.344783] calling  bpf_init+0x0/0x5c @ 1
[    0.344809] initcall bpf_init+0x0/0x5c returned 0 after 17 usecs
[    0.344825] calling  init_pipe_fs+0x0/0x68 @ 1
[    0.344880] initcall init_pipe_fs+0x0/0x68 returned 0 after 38 usecs
[    0.344912] calling  cgroup_writeback_init+0x0/0x44 @ 1
[    0.344940] initcall cgroup_writeback_init+0x0/0x44 returned 0 after 11 usecs
[    0.344955] calling  inotify_user_setup+0x0/0x58 @ 1
[    0.344984] initcall inotify_user_setup+0x0/0x58 returned 0 after 15 usecs
[    0.344997] calling  eventpoll_init+0x0/0xf8 @ 1
[    0.345026] initcall eventpoll_init+0x0/0xf8 returned 0 after 15 usecs
[    0.345034] calling  anon_inode_init+0x0/0x6c @ 1
[    0.345069] initcall anon_inode_init+0x0/0x6c returned 0 after 24 usecs
[    0.345085] calling  proc_locks_init+0x0/0x38 @ 1
[    0.345106] initcall proc_locks_init+0x0/0x38 returned 0 after 7 usecs
[    0.345120] calling  dquot_init+0x0/0x138 @ 1
[    0.345131] VFS: Disk quotas dquot_6.6.0
[    0.345186] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.345203] initcall dquot_init+0x0/0x138 returned 0 after 68 usecs
[    0.345216] calling  quota_init+0x0/0x34 @ 1
[    0.345256] initcall quota_init+0x0/0x34 returned 0 after 25 usecs
[    0.345265] calling  proc_cmdline_init+0x0/0x34 @ 1
[    0.345277] initcall proc_cmdline_init+0x0/0x34 returned 0 after 4 usecs
[    0.345291] calling  proc_consoles_init+0x0/0x38 @ 1
[    0.345307] initcall proc_consoles_init+0x0/0x38 returned 0 after 2 usecs
[    0.345321] calling  proc_cpuinfo_init+0x0/0x30 @ 1
[    0.345336] initcall proc_cpuinfo_init+0x0/0x30 returned 0 after 2 usecs
[    0.345349] calling  proc_devices_init+0x0/0x38 @ 1
[    0.345364] initcall proc_devices_init+0x0/0x38 returned 0 after 2 usecs
[    0.345377] calling  proc_interrupts_init+0x0/0x38 @ 1
[    0.345392] initcall proc_interrupts_init+0x0/0x38 returned 0 after 2 usecs
[    0.345405] calling  proc_loadavg_init+0x0/0x34 @ 1
[    0.345420] initcall proc_loadavg_init+0x0/0x34 returned 0 after 2 usecs
[    0.345432] calling  proc_meminfo_init+0x0/0x34 @ 1
[    0.345446] initcall proc_meminfo_init+0x0/0x34 returned 0 after 2 usecs
[    0.345459] calling  proc_stat_init+0x0/0x30 @ 1
[    0.345473] initcall proc_stat_init+0x0/0x30 returned 0 after 2 usecs
[    0.345486] calling  proc_uptime_init+0x0/0x34 @ 1
[    0.345500] initcall proc_uptime_init+0x0/0x34 returned 0 after 2 usecs
[    0.345508] calling  proc_version_init+0x0/0x34 @ 1
[    0.345517] initcall proc_version_init+0x0/0x34 returned 0 after 1 usecs
[    0.345529] calling  proc_softirqs_init+0x0/0x34 @ 1
[    0.345543] initcall proc_softirqs_init+0x0/0x34 returned 0 after 2 usecs
[    0.345555] calling  proc_kmsg_init+0x0/0x30 @ 1
[    0.345570] initcall proc_kmsg_init+0x0/0x30 returned 0 after 2 usecs
[    0.345582] calling  proc_page_init+0x0/0x68 @ 1
[    0.345600] initcall proc_page_init+0x0/0x68 returned 0 after 4 usecs
[    0.345615] calling  init_ramfs_fs+0x0/0x54 @ 1
[    0.345630] initcall init_ramfs_fs+0x0/0x54 returned 0 after 2 usecs
[    0.345643] calling  blk_scsi_ioctl_init+0x0/0x9c @ 1
[    0.345655] initcall blk_scsi_ioctl_init+0x0/0x9c returned 0 after 0 usecs
[    0.345667] calling  dynamic_debug_init_control+0x0/0x94 @ 1
[    0.345714] initcall dynamic_debug_init_control+0x0/0x94 returned 0 after 31 usecs
[    0.345731] calling  chr_dev_init+0x0/0xd4 @ 1
[    0.346481] initcall chr_dev_init+0x0/0xd4 returned 0 after 721 usecs
[    0.346500] calling  firmware_class_init+0x0/0x40 @ 1
[    0.346531] initcall firmware_class_init+0x0/0x40 returned 0 after 16 usecs
[    0.346548] calling  thermal_init+0x0/0xe0 @ 1
[    0.346782] thermal thermal_zone1: power_allocator: sustainable_power will be estimated
[    0.346804] initcall thermal_init+0x0/0xe0 returned 0 after 234 usecs
[    0.346819] calling  cpufreq_gov_performance_init+0x0/0x1c @ 1
[    0.346834] initcall cpufreq_gov_performance_init+0x0/0x1c returned 0 after 1 usecs
[    0.346847] calling  cpufreq_interactive_gov_init+0x0/0x194 @ 1
[    0.347008] initcall cpufreq_interactive_gov_init+0x0/0x194 returned 0 after 141 usecs
[    0.347025] calling  sysctl_core_init+0x0/0x38 @ 1
[    0.347076] initcall sysctl_core_init+0x0/0x38 returned 0 after 34 usecs
[    0.347091] calling  eth_offload_init+0x0/0x20 @ 1
[    0.347106] initcall eth_offload_init+0x0/0x20 returned 0 after 1 usecs
[    0.347118] calling  ipv4_offload_init+0x0/0x8c @ 1
[    0.347132] initcall ipv4_offload_init+0x0/0x8c returned 0 after 1 usecs
[    0.347143] calling  inet_init+0x0/0x234 @ 1
[    0.347208] NET: Registered protocol family 2
[    0.347379] IP idents hash table entries: 65536 (order: 7, 524288 bytes)
[    0.348745] tcp_listen_portaddr_hash hash table entries: 2048 (order: 3, 32768 bytes)
[    0.348788] TCP established hash table entries: 32768 (order: 6, 262144 bytes)
[    0.348940] TCP bind hash table entries: 32768 (order: 7, 524288 bytes)
[    0.349292] TCP: Hash tables configured (established 32768 bind 32768)
[    0.349392] UDP hash table entries: 2048 (order: 4, 65536 bytes)
[    0.349451] UDP-Lite hash table entries: 2048 (order: 4, 65536 bytes)
[    0.349577] initcall inet_init+0x0/0x234 returned 0 after 2360 usecs
[    0.349596] calling  af_unix_init+0x0/0x64 @ 1
[    0.349612] NET: Registered protocol family 1
[    0.349637] initcall af_unix_init+0x0/0x64 returned 0 after 25 usecs
[    0.349653] calling  ipv6_offload_init+0x0/0x90 @ 1
[    0.349669] initcall ipv6_offload_init+0x0/0x90 returned 0 after 2 usecs
[    0.349681] calling  cfg80211_init+0x0/0xec @ 1
[    0.350013] initcall cfg80211_init+0x0/0xec returned 0 after 307 usecs
[    0.350034] calling  rk805_pinctrl_driver_register+0x0/0x20 @ 1
[    0.350235] initcall rk805_pinctrl_driver_register+0x0/0x20 returned 0 after 182 usecs
[    0.350255] calling  pci_apply_final_quirks+0x0/0x16c @ 1
[    0.350274] PCI: CLS 0 bytes, default 64
[    0.350283] initcall pci_apply_final_quirks+0x0/0x16c returned 0 after 9 usecs
[    0.350293] calling  rk817_battery_init+0x0/0x20 @ 1
[    0.350542] initcall rk817_battery_init+0x0/0x20 returned 0 after 228 usecs
[    0.350560] calling  rk817_charge_init+0x0/0x20 @ 1
[    0.350712] initcall rk817_charge_init+0x0/0x20 returned 0 after 133 usecs
[    0.350728] calling  battery_init+0x0/0x20 @ 1
[    0.350866] initcall battery_init+0x0/0x20 returned 0 after 120 usecs
[    0.351101] calling  register_kernel_offset_dumper+0x0/0x28 @ 1
[    0.351118] initcall register_kernel_offset_dumper+0x0/0x28 returned 0 after 1 usecs
[    0.351132] calling  cpuinfo_regs_init+0x0/0xe4 @ 1
[    0.351294] initcall cpuinfo_regs_init+0x0/0xe4 returned 0 after 142 usecs
[    0.351311] calling  register_cpu_hwcaps_dumper+0x0/0x28 @ 1
[    0.351327] initcall register_cpu_hwcaps_dumper+0x0/0x28 returned 0 after 0 usecs
[    0.351341] calling  armv8_pmu_driver_init+0x0/0x20 @ 1
[    0.351696] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 counters available
[    0.351736] probe of arm-pmu returned 1 after 357 usecs
[    0.352037] initcall armv8_pmu_driver_init+0x0/0x20 returned 0 after 664 usecs
[    0.352055] calling  arch_init_uprobes+0x0/0x2c @ 1
[    0.352070] initcall arch_init_uprobes+0x0/0x2c returned 0 after 1 usecs
[    0.352084] calling  register_mem_limit_dumper+0x0/0x28 @ 1
[    0.352099] initcall register_mem_limit_dumper+0x0/0x28 returned 0 after 1 usecs
[    0.352112] calling  cpu_feature_match_SHA1_init+0x0/0x30 @ 1
[    0.352136] initcall cpu_feature_match_SHA1_init+0x0/0x30 returned 0 after 9 usecs
[    0.352150] calling  cpu_feature_match_SHA2_init+0x0/0x34 @ 1
[    0.352172] initcall cpu_feature_match_SHA2_init+0x0/0x34 returned 0 after 7 usecs
[    0.352183] calling  ghash_ce_mod_init+0x0/0x94 @ 1
[    0.352198] initcall ghash_ce_mod_init+0x0/0x94 returned 0 after 6 usecs
[    0.352215] calling  crc32_pmull_mod_init+0x0/0x94 @ 1
[    0.352237] initcall crc32_pmull_mod_init+0x0/0x94 returned 0 after 7 usecs
[    0.352252] calling  cpu_feature_match_AES_init+0x0/0x30 @ 1
[    0.352270] initcall cpu_feature_match_AES_init+0x0/0x30 returned 0 after 5 usecs
[    0.352284] calling  aes_mod_init+0x0/0x30 @ 1
[    0.352303] initcall aes_mod_init+0x0/0x30 returned 0 after 4 usecs
[    0.352317] calling  cpu_feature_match_AES_init+0x0/0x28 @ 1
[    0.352399] initcall cpu_feature_match_AES_init+0x0/0x28 returned 0 after 65 usecs
[    0.352415] calling  sha256_mod_init+0x0/0x70 @ 1
[    0.352442] initcall sha256_mod_init+0x0/0x70 returned 0 after 17 usecs
[    0.352457] calling  aes_init+0x0/0x1c @ 1
[    0.352477] initcall aes_init+0x0/0x1c returned 0 after 5 usecs
[    0.352491] calling  proc_execdomains_init+0x0/0x34 @ 1
[    0.352510] initcall proc_execdomains_init+0x0/0x34 returned 0 after 5 usecs
[    0.352524] calling  register_warn_debugfs+0x0/0x34 @ 1
[    0.352562] initcall register_warn_debugfs+0x0/0x34 returned 0 after 22 usecs
[    0.352576] calling  cpuhp_sysfs_init+0x0/0xac @ 1
[    0.352622] initcall cpuhp_sysfs_init+0x0/0xac returned 0 after 29 usecs
[    0.352637] calling  ioresources_init+0x0/0x6c @ 1
[    0.352658] initcall ioresources_init+0x0/0x6c returned 0 after 6 usecs
[    0.352667] calling  init_sched_debug_procfs+0x0/0x40 @ 1
[    0.352685] initcall init_sched_debug_procfs+0x0/0x40 returned 0 after 2 usecs
[    0.352698] calling  psi_proc_init+0x0/0x78 @ 1
[    0.352718] initcall psi_proc_init+0x0/0x78 returned 0 after 6 usecs
[    0.352731] calling  irq_gc_init_ops+0x0/0x20 @ 1
[    0.352745] initcall irq_gc_init_ops+0x0/0x20 returned 0 after 1 usecs
[    0.352757] calling  irq_pm_init_ops+0x0/0x20 @ 1
[    0.352770] initcall irq_pm_init_ops+0x0/0x20 returned 0 after 0 usecs
[    0.352783] calling  timekeeping_init_ops+0x0/0x20 @ 1
[    0.352796] initcall timekeeping_init_ops+0x0/0x20 returned 0 after 0 usecs
[    0.352808] calling  init_clocksource_sysfs+0x0/0x30 @ 1
[    0.352920] initcall init_clocksource_sysfs+0x0/0x30 returned 0 after 93 usecs
[    0.352938] calling  init_timer_list_procfs+0x0/0x40 @ 1
[    0.352957] initcall init_timer_list_procfs+0x0/0x40 returned 0 after 3 usecs
[    0.352971] calling  alarmtimer_init+0x0/0x128 @ 1
[    0.353155] probe of alarmtimer returned 1 after 23 usecs
[    0.353178] initcall alarmtimer_init+0x0/0x128 returned 0 after 186 usecs
[    0.353194] calling  init_posix_timers+0x0/0x38 @ 1
[    0.353233] initcall init_posix_timers+0x0/0x38 returned 0 after 24 usecs
[    0.353248] calling  clockevents_init_sysfs+0x0/0x2c @ 1
[    0.353478] initcall clockevents_init_sysfs+0x0/0x2c returned 0 after 209 usecs
[    0.353496] calling  sched_clock_syscore_init+0x0/0x20 @ 1
[    0.353511] initcall sched_clock_syscore_init+0x0/0x20 returned 0 after 1 usecs
[    0.353525] calling  proc_modules_init+0x0/0x30 @ 1
[    0.353543] initcall proc_modules_init+0x0/0x30 returned 0 after 3 usecs
[    0.353557] calling  kallsyms_init+0x0/0x30 @ 1
[    0.353574] initcall kallsyms_init+0x0/0x30 returned 0 after 2 usecs
[    0.353587] calling  ikconfig_init+0x0/0x44 @ 1
[    0.353602] initcall ikconfig_init+0x0/0x44 returned 0 after 2 usecs
[    0.353611] calling  ikheaders_init+0x0/0x3c @ 1
[    0.353625] initcall ikheaders_init+0x0/0x3c returned 0 after 5 usecs
[    0.353641] calling  seccomp_sysctl_init+0x0/0x3c @ 1
[    0.353668] initcall seccomp_sysctl_init+0x0/0x3c returned 0 after 13 usecs
[    0.353682] calling  utsname_sysctl_init+0x0/0x20 @ 1
[    0.353709] initcall utsname_sysctl_init+0x0/0x20 returned 0 after 13 usecs
[    0.353722] calling  init_tracepoints+0x0/0x40 @ 1
[    0.353737] initcall init_tracepoints+0x0/0x40 returned 0 after 1 usecs
[    0.353751] calling  perf_event_sysfs_init+0x0/0xc0 @ 1
[    0.354013] initcall perf_event_sysfs_init+0x0/0xc0 returned 0 after 243 usecs
[    0.354030] calling  init_uprobes+0x0/0x8c @ 1
[    0.354049] initcall init_uprobes+0x0/0x8c returned 0 after 5 usecs
[    0.354063] calling  system_trusted_keyring_init+0x0/0x68 @ 1
[    0.354071] Initialise system trusted keyrings
[    0.354093] initcall system_trusted_keyring_init+0x0/0x68 returned 0 after 19 usecs
[    0.354108] calling  kswapd_init+0x0/0x5c @ 1
[    0.354248] initcall kswapd_init+0x0/0x5c returned 0 after 120 usecs
[    0.354266] calling  extfrag_debug_init+0x0/0x8c @ 1
[    0.354322] initcall extfrag_debug_init+0x0/0x8c returned 0 after 39 usecs
[    0.354333] calling  mm_compute_batch_init+0x0/0x18 @ 1
[    0.354348] initcall mm_compute_batch_init+0x0/0x18 returned 0 after 0 usecs
[    0.354362] calling  workingset_init+0x0/0xb8 @ 1
[    0.354374] workingset: timestamp_bits=45 max_order=20 bucket_order=0
[    0.354395] initcall workingset_init+0x0/0xb8 returned 0 after 18 usecs
[    0.354408] calling  proc_vmalloc_init+0x0/0x38 @ 1
[    0.354428] initcall proc_vmalloc_init+0x0/0x38 returned 0 after 6 usecs
[    0.354443] calling  memblock_init_debugfs+0x0/0x8c @ 1
[    0.354473] initcall memblock_init_debugfs+0x0/0x8c returned 0 after 15 usecs
[    0.354489] calling  procswaps_init+0x0/0x30 @ 1
[    0.354505] initcall procswaps_init+0x0/0x30 returned 0 after 3 usecs
[    0.354519] calling  slab_sysfs_init+0x0/0x190 @ 1
[    0.357247] initcall slab_sysfs_init+0x0/0x190 returned 0 after 2649 usecs
[    0.357266] calling  zs_init+0x0/0x7c @ 1
[    0.357323] initcall zs_init+0x0/0x7c returned 0 after 41 usecs
[    0.357340] calling  fcntl_init+0x0/0x38 @ 1
[    0.357364] initcall fcntl_init+0x0/0x38 returned 0 after 9 usecs
[    0.357380] calling  proc_filesystems_init+0x0/0x34 @ 1
[    0.357394] initcall proc_filesystems_init+0x0/0x34 returned 0 after 4 usecs
[    0.357403] calling  start_dirtytime_writeback+0x0/0x3c @ 1
[    0.357414] initcall start_dirtytime_writeback+0x0/0x3c returned 0 after 3 usecs
[    0.357427] calling  blkdev_init+0x0/0x28 @ 1
[    0.357518] initcall blkdev_init+0x0/0x28 returned 0 after 74 usecs
[    0.357535] calling  dio_init+0x0/0x38 @ 1
[    0.357597] initcall dio_init+0x0/0x38 returned 0 after 46 usecs
[    0.357614] calling  dnotify_init+0x0/0x84 @ 1
[    0.357686] initcall dnotify_init+0x0/0x84 returned 0 after 56 usecs
[    0.357702] calling  aio_setup+0x0/0x90 @ 1
[    0.357795] initcall aio_setup+0x0/0x90 returned 0 after 76 usecs
[    0.357813] calling  init_sys32_ioctl+0x0/0x34 @ 1
[    0.357921] initcall init_sys32_ioctl+0x0/0x34 returned 0 after 91 usecs
[    0.357934] calling  mbcache_init+0x0/0x44 @ 1
[    0.357956] initcall mbcache_init+0x0/0x44 returned 0 after 8 usecs
[    0.357971] calling  init_v2_quota_format+0x0/0x2c @ 1
[    0.357985] initcall init_v2_quota_format+0x0/0x2c returned 0 after 1 usecs
[    0.357997] calling  init_devpts_fs+0x0/0x3c @ 1
[    0.358034] initcall init_devpts_fs+0x0/0x3c returned 0 after 23 usecs
[    0.358050] calling  ext4_init_fs+0x0/0x1a8 @ 1
[    0.358347] initcall ext4_init_fs+0x0/0x1a8 returned 0 after 275 usecs
[    0.358358] calling  journal_init+0x0/0x48 @ 1
[    0.358565] initcall journal_init+0x0/0x48 returned 0 after 184 usecs
[    0.358578] calling  init_fat_fs+0x0/0x54 @ 1
[    0.358665] initcall init_fat_fs+0x0/0x54 returned 0 after 74 usecs
[    0.358682] calling  init_vfat_fs+0x0/0x1c @ 1
[    0.358700] initcall init_vfat_fs+0x0/0x1c returned 0 after 3 usecs
[    0.358713] calling  init_msdos_fs+0x0/0x1c @ 1
[    0.358728] initcall init_msdos_fs+0x0/0x1c returned 0 after 1 usecs
[    0.358742] calling  init_iso9660_fs+0x0/0x80 @ 1
[    0.358835] initcall init_iso9660_fs+0x0/0x80 returned 0 after 76 usecs
[    0.358852] calling  init_nls_cp437+0x0/0x20 @ 1
[    0.358868] initcall init_nls_cp437+0x0/0x20 returned 0 after 1 usecs
[    0.358881] calling  init_nls_ascii+0x0/0x20 @ 1
[    0.358894] initcall init_nls_ascii+0x0/0x20 returned 0 after 0 usecs
[    0.358907] calling  init_nls_iso8859_1+0x0/0x20 @ 1
[    0.358920] initcall init_nls_iso8859_1+0x0/0x20 returned 0 after 0 usecs
[    0.358932] calling  init_nls_utf8+0x0/0x3c @ 1
[    0.358945] initcall init_nls_utf8+0x0/0x3c returned 0 after 1 usecs
[    0.358958] calling  init_test_ucd+0x0/0x94c @ 1
[    0.359060] utf8_selftest: All 154 tests passed
[    0.359070] initcall init_test_ucd+0x0/0x94c returned 0 after 95 usecs
[    0.359084] calling  fuse_init+0x0/0x160 @ 1
[    0.359094] fuse init (API version 7.27)
[    0.359353] initcall fuse_init+0x0/0x160 returned 0 after 248 usecs
[    0.359371] calling  ovl_init+0x0/0x6c @ 1
[    0.359433] initcall ovl_init+0x0/0x6c returned 0 after 46 usecs
[    0.359450] calling  init_udf_fs+0x0/0x70 @ 1
[    0.359506] initcall init_udf_fs+0x0/0x70 returned 0 after 40 usecs
[    0.359524] calling  init_f2fs_fs+0x0/0x134 @ 1
[    0.359925] initcall init_f2fs_fs+0x0/0x134 returned 0 after 380 usecs
[    0.359943] calling  key_proc_init+0x0/0x7c @ 1
[    0.359963] initcall key_proc_init+0x0/0x7c returned 0 after 6 usecs
[    0.359978] calling  selinux_nf_ip_init+0x0/0x5c @ 1
[    0.360030] initcall selinux_nf_ip_init+0x0/0x5c returned 0 after 39 usecs
[    0.360044] calling  init_sel_fs+0x0/0x130 @ 1
[    0.360258] initcall init_sel_fs+0x0/0x130 returned 0 after 194 usecs
[    0.360275] calling  selnl_init+0x0/0x80 @ 1
[    0.360318] initcall selnl_init+0x0/0x80 returned 0 after 28 usecs
[    0.360333] calling  sel_netif_init+0x0/0x50 @ 1
[    0.360351] initcall sel_netif_init+0x0/0x50 returned 0 after 5 usecs
[    0.360364] calling  sel_netnode_init+0x0/0x40 @ 1
[    0.360380] initcall sel_netnode_init+0x0/0x40 returned 0 after 3 usecs
[    0.360392] calling  sel_netport_init+0x0/0x40 @ 1
[    0.360407] initcall sel_netport_init+0x0/0x40 returned 0 after 3 usecs
[    0.360419] calling  aurule_init+0x0/0x34 @ 1
[    0.360431] initcall aurule_init+0x0/0x34 returned 0 after 1 usecs
[    0.360443] calling  tee_core_init+0x0/0x2c @ 1
[    0.360454]
[    0.360454] TEE Core Framework initialization (ver 1:0.1)
[    0.360478] initcall tee_core_init+0x0/0x2c returned 0 after 21 usecs
[    0.360487] calling  tee_tz_init+0x0/0x88 @ 1
[    0.360492] TEE armv7 Driver initialization
[    0.360909] tz_tee_probe: name="armv7sec", id=0, pdev_name="armv7sec.0"
[    0.360928] TEE core: Alloc the misc device "opteearmtz00" (id=0)
[    0.361085] TEE Core: Register the misc device "opteearmtz00" (id=0,minor=62)
[    0.361349] probe of armv7sec.0 returned 1 after 459 usecs
[    0.361371] initcall tee_tz_init+0x0/0x88 returned 0 after 854 usecs
[    0.361385] calling  crypto_algapi_init+0x0/0x18 @ 1
[    0.361405] initcall crypto_algapi_init+0x0/0x18 returned 0 after 5 usecs
[    0.361418] calling  seqiv_module_init+0x0/0x1c @ 1
[    0.361426] initcall seqiv_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361433] calling  echainiv_module_init+0x0/0x1c @ 1
[    0.361440] initcall echainiv_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361455] calling  rsa_init+0x0/0x50 @ 1
[    0.361484] initcall rsa_init+0x0/0x50 returned 0 after 16 usecs
[    0.361498] calling  crypto_cmac_module_init+0x0/0x1c @ 1
[    0.361511] initcall crypto_cmac_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361524] calling  hmac_module_init+0x0/0x1c @ 1
[    0.361538] initcall hmac_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361584] calling  crypto_xcbc_module_init+0x0/0x1c @ 1
[    0.361601] initcall crypto_xcbc_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361613] calling  crypto_null_mod_init+0x0/0x64 @ 1
[    0.361650] initcall crypto_null_mod_init+0x0/0x64 returned 0 after 21 usecs
[    0.361658] calling  md5_mod_init+0x0/0x1c @ 1
[    0.361672] initcall md5_mod_init+0x0/0x1c returned 0 after 5 usecs
[    0.361679] calling  sha1_generic_mod_init+0x0/0x1c @ 1
[    0.361700] initcall sha1_generic_mod_init+0x0/0x1c returned 0 after 6 usecs
[    0.361713] calling  sha256_generic_mod_init+0x0/0x20 @ 1
[    0.361737] initcall sha256_generic_mod_init+0x0/0x20 returned 0 after 11 usecs
[    0.361750] calling  sha512_generic_mod_init+0x0/0x20 @ 1
[    0.361776] initcall sha512_generic_mod_init+0x0/0x20 returned 0 after 11 usecs
[    0.361789] calling  sm3_generic_mod_init+0x0/0x1c @ 1
[    0.361810] initcall sm3_generic_mod_init+0x0/0x1c returned 0 after 6 usecs
[    0.361823] calling  crypto_ecb_module_init+0x0/0x1c @ 1
[    0.361836] initcall crypto_ecb_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361849] calling  crypto_cbc_module_init+0x0/0x1c @ 1
[    0.361862] initcall crypto_cbc_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361874] calling  crypto_cfb_module_init+0x0/0x1c @ 1
[    0.361886] initcall crypto_cfb_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361895] calling  crypto_cts_module_init+0x0/0x1c @ 1
[    0.361902] initcall crypto_cts_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361909] calling  crypto_module_init+0x0/0x1c @ 1
[    0.361917] initcall crypto_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.361930] calling  crypto_ctr_module_init+0x0/0x50 @ 1
[    0.361943] initcall crypto_ctr_module_init+0x0/0x50 returned 0 after 0 usecs
[    0.361955] calling  crypto_gcm_module_init+0x0/0xd4 @ 1
[    0.361969] initcall crypto_gcm_module_init+0x0/0xd4 returned 0 after 2 usecs
[    0.361982] calling  crypto_ccm_module_init+0x0/0x90 @ 1
[    0.361995] initcall crypto_ccm_module_init+0x0/0x90 returned 0 after 1 usecs
[    0.362008] calling  chacha20poly1305_module_init+0x0/0x50 @ 1
[    0.362021] initcall chacha20poly1305_module_init+0x0/0x50 returned 0 after 1 usecs
[    0.362034] calling  des_generic_mod_init+0x0/0x20 @ 1
[    0.362059] initcall des_generic_mod_init+0x0/0x20 returned 0 after 11 usecs
[    0.362072] calling  twofish_mod_init+0x0/0x1c @ 1
[    0.362093] initcall twofish_mod_init+0x0/0x1c returned 0 after 7 usecs
[    0.362105] calling  aes_init+0x0/0x1c @ 1
[    0.362125] initcall aes_init+0x0/0x1c returned 0 after 6 usecs
[    0.362135] calling  sm4_init+0x0/0x1c @ 1
[    0.362149] initcall sm4_init+0x0/0x1c returned 0 after 6 usecs
[    0.362165] calling  arc4_init+0x0/0x20 @ 1
[    0.362192] initcall arc4_init+0x0/0x20 returned 0 after 12 usecs
[    0.362205] calling  chacha_generic_mod_init+0x0/0x20 @ 1
[    0.362238] initcall chacha_generic_mod_init+0x0/0x20 returned 0 after 18 usecs
[    0.362252] calling  poly1305_mod_init+0x0/0x1c @ 1
[    0.362273] initcall poly1305_mod_init+0x0/0x1c returned 0 after 7 usecs
[    0.362286] calling  deflate_mod_init+0x0/0x54 @ 1
[    0.362318] initcall deflate_mod_init+0x0/0x54 returned 0 after 18 usecs
[    0.362331] calling  crc32c_mod_init+0x0/0x1c @ 1
[    0.362353] initcall crc32c_mod_init+0x0/0x1c returned 0 after 7 usecs
[    0.362368] calling  crc32_mod_init+0x0/0x1c @ 1
[    0.362384] initcall crc32_mod_init+0x0/0x1c returned 0 after 8 usecs
[    0.362400] calling  crypto_authenc_module_init+0x0/0x1c @ 1
[    0.362414] initcall crypto_authenc_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.362426] calling  crypto_authenc_esn_module_init+0x0/0x1c @ 1
[    0.362439] initcall crypto_authenc_esn_module_init+0x0/0x1c returned 0 after 0 usecs
[    0.362451] calling  lzo_mod_init+0x0/0x50 @ 1
[    0.362479] initcall lzo_mod_init+0x0/0x50 returned 0 after 14 usecs
[    0.362492] calling  lz4_mod_init+0x0/0x50 @ 1
[    0.362520] initcall lz4_mod_init+0x0/0x50 returned 0 after 13 usecs
[    0.362533] calling  prng_mod_init+0x0/0x20 @ 1
[    0.362555] initcall prng_mod_init+0x0/0x20 returned 0 after 8 usecs
[    0.362569] calling  drbg_init+0x0/0x1e4 @ 1
[    0.362634] initcall drbg_init+0x0/0x1e4 returned 0 after 50 usecs
[    0.362648] calling  jent_mod_init+0x0/0x3c @ 1
[    0.363276] initcall jent_mod_init+0x0/0x3c returned 0 after 599 usecs
[    0.363291] calling  ghash_mod_init+0x0/0x1c @ 1
[    0.363314] initcall ghash_mod_init+0x0/0x1c returned 0 after 9 usecs
[    0.363323] calling  zstd_mod_init+0x0/0x50 @ 1
[    0.363347] initcall zstd_mod_init+0x0/0x50 returned 0 after 15 usecs
[    0.363362] calling  crypto_ofb_module_init+0x0/0x1c @ 1
[    0.363376] initcall crypto_ofb_module_init+0x0/0x1c returned 0 after 1 usecs
[    0.363390] calling  ecdh_init+0x0/0x1c @ 1
[    0.363413] initcall ecdh_init+0x0/0x1c returned 0 after 10 usecs
[    0.363427] calling  asymmetric_key_init+0x0/0x1c @ 1
[    0.363440] Key type asymmetric registered
[    0.363453] initcall asymmetric_key_init+0x0/0x1c returned 0 after 11 usecs
[    0.363465] calling  x509_key_init+0x0/0x1c @ 1
[    0.363476] Asymmetric key parser 'x509' registered
[    0.363488] initcall x509_key_init+0x0/0x1c returned 0 after 10 usecs
[    0.363502] calling  proc_genhd_init+0x0/0x5c @ 1
[    0.363521] initcall proc_genhd_init+0x0/0x5c returned 0 after 6 usecs
[    0.363534] calling  bsg_init+0x0/0x12c @ 1
[    0.363564] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 242)
[    0.363580] initcall bsg_init+0x0/0x12c returned 0 after 32 usecs
[    0.363592] calling  noop_init+0x0/0x1c @ 1
[    0.363604] io scheduler noop registered
[    0.363616] initcall noop_init+0x0/0x1c returned 0 after 11 usecs
[    0.363628] calling  cfq_init+0x0/0x88 @ 1
[    0.363743] io scheduler cfq registered (default)
[    0.363761] initcall cfq_init+0x0/0x88 returned 0 after 116 usecs
[    0.363777] calling  deadline_init+0x0/0x1c @ 1
[    0.363784] io scheduler mq-deadline registered
[    0.363792] initcall deadline_init+0x0/0x1c returned 0 after 5 usecs
[    0.363798] calling  kyber_init+0x0/0x1c @ 1
[    0.363804] io scheduler kyber registered
[    0.363816] initcall kyber_init+0x0/0x1c returned 0 after 10 usecs
[    0.363829] calling  bfq_init+0x0/0x9c @ 1
[    0.363911] io scheduler bfq registered
[    0.363929] initcall bfq_init+0x0/0x9c returned 0 after 83 usecs
[    0.363942] calling  libcrc32c_mod_init+0x0/0x38 @ 1
[    0.363965] initcall libcrc32c_mod_init+0x0/0x38 returned 0 after 8 usecs
[    0.363978] calling  init_kmp+0x0/0x1c @ 1
[    0.363992] initcall init_kmp+0x0/0x1c returned 0 after 1 usecs
[    0.364004] calling  init_bm+0x0/0x1c @ 1
[    0.364016] initcall init_bm+0x0/0x1c returned 0 after 0 usecs
[    0.364023] calling  init_fsm+0x0/0x1c @ 1
[    0.364031] initcall init_fsm+0x0/0x1c returned 0 after 0 usecs
[    0.364038] calling  percpu_counter_startup+0x0/0x8c @ 1
[    0.364151] initcall percpu_counter_startup+0x0/0x8c returned 0 after 95 usecs
[    0.364167] calling  audit_classes_init+0x0/0xb4 @ 1
[    0.364189] initcall audit_classes_init+0x0/0xb4 returned 0 after 7 usecs
[    0.364203] calling  sg_pool_init+0x0/0xf4 @ 1
[    0.364267] initcall sg_pool_init+0x0/0xf4 returned 0 after 48 usecs
[    0.364277] calling  phy_core_init+0x0/0x68 @ 1
[    0.364306] initcall phy_core_init+0x0/0x68 returned 0 after 13 usecs
[    0.364321] calling  rockchip_csi2_dphy_hw_driver_init+0x0/0x20 @ 1
[    0.364851] probe of csi2-dphy0 returned 1 after 79 usecs
[    0.364965] rockchip-csi2-dphy-hw fe870000.csi2-dphy-hw: csi2 dphy hw probe successfully!
[    0.364990] probe of fe870000.csi2-dphy-hw returned 1 after 438 usecs
[    0.365047] initcall rockchip_csi2_dphy_hw_driver_init+0x0/0x20 returned 0 after 692 usecs
[    0.365063] calling  rockchip_emmc_driver_init+0x0/0x20 @ 1
[    0.365228] initcall rockchip_emmc_driver_init+0x0/0x20 returned 0 after 145 usecs
[    0.365246] calling  inno_hdmi_phy_driver_init+0x0/0x20 @ 1
[    0.365422] initcall inno_hdmi_phy_driver_init+0x0/0x20 returned 0 after 156 usecs
[    0.365439] calling  inno_mipi_dphy_driver_init+0x0/0x20 @ 1
[    0.365611] initcall inno_mipi_dphy_driver_init+0x0/0x20 returned 0 after 156 usecs
[    0.365628] calling  rockchip_usb2phy_driver_init+0x0/0x20 @ 1
[    0.366229] rockchip-usb2phy fe8a0000.usb2-phy: no reset gpio
[    0.366251] rockchip-usb2phy fe8a0000.usb2-phy: no reset1 gpio
[    0.366354] phy phy-fe8a0000.usb2-phy.0: No vbus specified for otg port
[    0.367170] probe of fe8a0000.usb2-phy returned 1 after 1190 usecs
[    0.367443] extcon extcon1: failed to create extcon usb2-phy link
[    0.367497] rockchip-usb2phy fe8b0000.usb2-phy: usb-hub reset gpio
[    0.387540] rockchip-usb2phy fe8b0000.usb2-phy: usb-hub1 reset1 gpio
[    0.407707] phy phy-fe8b0000.usb2-phy.2: No vbus specified for otg port
[    0.408404] probe of fe8b0000.usb2-phy returned 1 after 41200 usecs
[    0.408552] initcall rockchip_usb2phy_driver_init+0x0/0x20 returned 0 after 41895 usecs
[    0.408570] calling  rockchip_u3phy_driver_init+0x0/0x20 @ 1
[    0.408864] initcall rockchip_u3phy_driver_init+0x0/0x20 returned 0 after 270 usecs
[    0.408882] calling  inno_video_phy_driver_init+0x0/0x20 @ 1
[    0.409791] probe of fe850000.video-phy returned 1 after 671 usecs
[    0.409902] initcall inno_video_phy_driver_init+0x0/0x20 returned 0 after 979 usecs
[    0.409920] calling  rockchip_isp_mipidphy_driver_init+0x0/0x20 @ 1
[    0.410304] initcall rockchip_isp_mipidphy_driver_init+0x0/0x20 returned 0 after 359 usecs
[    0.410322] calling  rockchip_combphy_driver_init+0x0/0x20 @ 1
[    0.410865] probe of fe840000.phy returned 1 after 415 usecs
[    0.410939] initcall rockchip_combphy_driver_init+0x0/0x20 returned 0 after 586 usecs
[    0.410957] calling  rockchip_edp_phy_driver_init+0x0/0x20 @ 1
[    0.411122] probe of fdcb0000.syscon:edp-phy returned 1 after 106 usecs
[    0.411276] initcall rockchip_edp_phy_driver_init+0x0/0x20 returned 0 after 296 usecs
[    0.411294] calling  rockchip_pcie_driver_init+0x0/0x20 @ 1
[    0.411455] initcall rockchip_pcie_driver_init+0x0/0x20 returned 0 after 142 usecs
[    0.411472] calling  rockchip_p3phy_driver_init+0x0/0x20 @ 1
[    0.411652] initcall rockchip_p3phy_driver_init+0x0/0x20 returned 0 after 158 usecs
[    0.411670] calling  rockchip_typec_phy_driver_init+0x0/0x20 @ 1
[    0.411819] initcall rockchip_typec_phy_driver_init+0x0/0x20 returned 0 after 129 usecs
[    0.411836] calling  rockchip_usb_driver_init+0x0/0x20 @ 1
[    0.412043] initcall rockchip_usb_driver_init+0x0/0x20 returned 0 after 187 usecs
[    0.412060] calling  rk628_pinctrl_driver_init+0x0/0x20 @ 1
[    0.412209] initcall rk628_pinctrl_driver_init+0x0/0x20 returned 0 after 129 usecs
[    0.412226] calling  rockchip_pwm_driver_init+0x0/0x20 @ 1
[    0.412470] probe of fdd70010.pwm returned 1 after 173 usecs
[    0.412658] initcall rockchip_pwm_driver_init+0x0/0x20 returned 0 after 405 usecs
[    0.412675] calling  pci_proc_init+0x0/0x9c @ 1
[    0.412700] initcall pci_proc_init+0x0/0x9c returned 0 after 10 usecs
[    0.412715] calling  pcie_portdrv_init+0x0/0x44 @ 1
[    0.412819] initcall pcie_portdrv_init+0x0/0x44 returned 0 after 85 usecs
[    0.412829] calling  rockchip_pcie_driver_init+0x0/0x20 @ 1
[    0.412977] initcall rockchip_pcie_driver_init+0x0/0x20 returned 0 after 134 usecs
[    0.412995] calling  rk_plat_pcie_driver_init+0x0/0x28 @ 1
[    0.413249] initcall rk_plat_pcie_driver_init+0x0/0x28 returned -19 after 231 usecs
[    0.413267] calling  pwm_backlight_driver_init+0x0/0x20 @ 1
[    0.413501] pwm-backlight backlight: Linked as a consumer to regulator.9
[    0.413630] probe of backlight returned 1 after 252 usecs
[    0.413678] initcall pwm_backlight_driver_init+0x0/0x20 returned 0 after 386 usecs
[    0.413695] calling  iep_init+0x0/0x80 @ 1
[    0.413849] iep: Module initialized.
[    0.413868] initcall iep_init+0x0/0x80 returned 0 after 154 usecs
[    0.413884] calling  mpp_service_driver_init+0x0/0x20 @ 1
[    0.413935] mpp_service mpp-srv: d9b886daa762 author: Yandong Lin 2022-10-28 video: rockchip: mpp: fix the decoding buf is released issue
[    0.413951] mpp_service mpp-srv: probe start
[    0.415102] iommu: Adding device fdf40000.rkvenc to group 5
[    0.415137] mpp_rkvenc fdf40000.rkvenc: Linked as a consumer to fdf40f00.iommu
[    0.415295] mpp_rkvenc fdf40000.rkvenc: probing start
[    0.415520] mpp_rkvenc fdf40000.rkvenc: venc regulator not ready, retry
[    0.415538] rkvenc_init:1199: failed to add venc devfreq
[    0.415784] probe_failed
[    0.415799] pinctrl_bind_failed
[    0.415828] probe of fdf40000.rkvenc returned 0 after 808 usecs
[    0.416450] iommu: Adding device fdea0400.vdpu to group 1
[    0.416479] mpp_vdpu2 fdea0400.vdpu: Linked as a consumer to fdea0800.iommu
[    0.416597] mpp_vdpu2 fdea0400.vdpu: probe device
[    0.416941] mpp_vdpu2 fdea0400.vdpu: probing finish
[    0.417002] probe of fdea0400.vdpu returned 1 after 598 usecs
[    0.417307] iommu: Adding device fdee0000.vepu to group 3
[    0.417336] mpp_vepu2 fdee0000.vepu: Linked as a consumer to fdee0800.iommu
[    0.417467] mpp_vepu2 fdee0000.vepu: probe device
[    0.417801] mpp_vepu2 fdee0000.vepu: probing finish
[    0.417855] probe of fdee0000.vepu returned 1 after 596 usecs
[    0.418165] iommu: Adding device fdef0000.iep to group 4
[    0.418192] mpp-iep2 fdef0000.iep: Linked as a consumer to fdef0800.iommu
[    0.418327] mpp-iep2 fdef0000.iep: probe device
[    0.418572] mpp-iep2 fdef0000.iep: allocate roi buffer failed
[    0.418730] mpp-iep2 fdef0000.iep: probing finish
[    0.418784] probe of fdef0000.iep returned 1 after 667 usecs
[    0.419075] iommu: Adding device fded0000.jpegd to group 2
[    0.419102] mpp_jpgdec fded0000.jpegd: Linked as a consumer to fded0480.iommu
[    0.419200] mpp_jpgdec fded0000.jpegd: probe device
[    0.419517] mpp_jpgdec fded0000.jpegd: probing finish
[    0.419566] probe of fded0000.jpegd returned 1 after 539 usecs
[    0.419887] iommu: Adding device fdf80200.rkvdec to group 6
[    0.419914] mpp_rkvdec2 fdf80200.rkvdec: Linked as a consumer to fdf80800.iommu
[    0.420080] mpp_rkvdec2 fdf80200.rkvdec: probing start
[    0.420112] mpp_rkvdec2 fdf80200.rkvdec: 16 task capacity link mode detected
[    0.420333] mpp_rkvdec2 fdf80200.rkvdec: shared_niu_a is not found!
[    0.420350] rkvdec2_init:925: No niu aclk reset resource define
[    0.420365] mpp_rkvdec2 fdf80200.rkvdec: shared_niu_h is not found!
[    0.420375] rkvdec2_init:928: No niu hclk reset resource define
[    0.420420] mpp_rkvdec2 fdf80200.rkvdec: vdec regulator not ready, retry
[    0.420434] rkvdec2_init:942: failed to add vdec devfreq
[    0.420591] mpp_rkvdec2 fdf80200.rkvdec: probe sub driver failed
[    0.420630] probe_failed
[    0.420644] pinctrl_bind_failed
[    0.420675] probe of fdf80200.rkvdec returned 0 after 841 usecs
[    0.421211] mpp_service mpp-srv: probe success
[    0.421246] probe of mpp-srv returned 1 after 7332 usecs
[    0.421414] initcall mpp_service_driver_init+0x0/0x20 returned 0 after 7333 usecs
[    0.421434] calling  of_fixed_factor_clk_driver_init+0x0/0x20 @ 1
[    0.421633] initcall of_fixed_factor_clk_driver_init+0x0/0x20 returned 0 after 181 usecs
[    0.421652] calling  of_fixed_clk_driver_init+0x0/0x20 @ 1
[    0.421816] initcall of_fixed_clk_driver_init+0x0/0x20 returned 0 after 143 usecs
[    0.421833] calling  gpio_clk_driver_init+0x0/0x20 @ 1
[    0.422011] initcall gpio_clk_driver_init+0x0/0x20 returned 0 after 158 usecs
[    0.422028] calling  clk_pwm_driver_init+0x0/0x20 @ 1
[    0.422178] initcall clk_pwm_driver_init+0x0/0x20 returned 0 after 130 usecs
[    0.422195] calling  rk808_clkout_driver_init+0x0/0x20 @ 1
[    0.422287] initcall rk808_clkout_driver_init+0x0/0x20 returned 0 after 73 usecs
[    0.422304] calling  rockchip_clock_pvtm_driver_init+0x0/0x20 @ 1
[    0.422464] initcall rockchip_clock_pvtm_driver_init+0x0/0x20 returned 0 after 139 usecs
[    0.422480] calling  clk_rk3568_driver_init+0x0/0x28 @ 1
[    0.422679] initcall clk_rk3568_driver_init+0x0/0x28 returned -19 after 177 usecs
[    0.422695] calling  rk618_cru_driver_init+0x0/0x20 @ 1
[    0.422846] initcall rk618_cru_driver_init+0x0/0x20 returned 0 after 132 usecs
[    0.422862] calling  rk628_cru_driver_init+0x0/0x20 @ 1
[    0.423008] initcall rk628_cru_driver_init+0x0/0x20 returned 0 after 131 usecs
[    0.423023] calling  pl330_driver_init+0x0/0x1c @ 1
[    0.424418] dma-pl330 fe530000.dmac: Loaded driver for PL330 DMAC-241330
[    0.424438] dma-pl330 fe530000.dmac:         DBUFF-128x8bytes Num_Chans-8 Num_Peri-32 Num_Events-16
[    0.424475] probe of fe530000.dmac returned 1 after 1428 usecs
[    0.425914] dma-pl330 fe550000.dmac: Loaded driver for PL330 DMAC-241330
[    0.425933] dma-pl330 fe550000.dmac:         DBUFF-128x8bytes Num_Chans-8 Num_Peri-32 Num_Events-16
[    0.425969] probe of fe550000.dmac returned 1 after 1447 usecs
[    0.426020] initcall pl330_driver_init+0x0/0x1c returned 0 after 2908 usecs
[    0.426038] calling  rockchip_pvtm_driver_init+0x0/0x20 @ 1
[    0.426234] probe of fde00000.pvtm returned 1 after 64 usecs
[    0.426320] probe of fde80000.pvtm returned 1 after 53 usecs
[    0.426392] probe of fde90000.pvtm returned 1 after 51 usecs
[    0.426707] initcall rockchip_pvtm_driver_init+0x0/0x20 returned 0 after 637 usecs
[    0.426724] calling  rockchip_system_monitor_driver_init+0x0/0x20 @ 1
[    0.426812] rockchip-system-monitor rockchip-system-monitor: system monitor probe
[    0.426843] probe of rockchip-system-monitor returned 1 after 70 usecs
[    0.427045] initcall rockchip_system_monitor_driver_init+0x0/0x20 returned 0 after 298 usecs
[    0.427062] calling  act8865_pmic_driver_init+0x0/0x20 @ 1
[    0.427095] initcall act8865_pmic_driver_init+0x0/0x20 returned 0 after 19 usecs
[    0.427111] calling  fan53555_regulator_driver_init+0x0/0x20 @ 1
[    0.427140] initcall fan53555_regulator_driver_init+0x0/0x20 returned 0 after 14 usecs
[    0.427149] calling  lp8752_i2c_driver_init+0x0/0x20 @ 1
[    0.427170] initcall lp8752_i2c_driver_init+0x0/0x20 returned 0 after 13 usecs
[    0.427186] calling  mp8865_driver_init+0x0/0x20 @ 1
[    0.427215] initcall mp8865_driver_init+0x0/0x20 returned 0 after 14 usecs
[    0.427230] calling  pwm_regulator_driver_init+0x0/0x20 @ 1
[    0.427429] initcall pwm_regulator_driver_init+0x0/0x20 returned 0 after 180 usecs
[    0.427445] calling  rk808_regulator_driver_init+0x0/0x20 @ 1
[    0.427554] initcall rk808_regulator_driver_init+0x0/0x20 returned 0 after 92 usecs
[    0.427569] calling  tps65132_i2c_driver_init+0x0/0x20 @ 1
[    0.427604] initcall tps65132_i2c_driver_init+0x0/0x20 returned 0 after 20 usecs
[    0.427619] calling  DIO5632_i2c_driver_init+0x0/0x20 @ 1
[    0.427650] initcall DIO5632_i2c_driver_init+0x0/0x20 returned 0 after 21 usecs
[    0.427665] calling  scmi_reset_driver_init+0x0/0x28 @ 1
[    0.427735] initcall scmi_reset_driver_init+0x0/0x28 returned 0 after 54 usecs
[    0.427750] calling  n_null_init+0x0/0x28 @ 1
[    0.427764] initcall n_null_init+0x0/0x28 returned 0 after 0 usecs
[    0.427777] calling  pty_init+0x0/0x18 @ 1
[    0.427937] initcall pty_init+0x0/0x18 returned 0 after 141 usecs
[    0.427953] calling  sysrq_init+0x0/0x90 @ 1
[    0.428075] initcall sysrq_init+0x0/0x90 returned 0 after 105 usecs
[    0.428091] calling  serial8250_init+0x0/0xe4 @ 1
[    0.428098] Serial: 8250/16550 driver, 10 ports, IRQ sharing disabled
[    0.428364] probe of serial8250 returned 1 after 26 usecs
[    0.428395] initcall serial8250_init+0x0/0xe4 returned 0 after 287 usecs
[    0.428411] calling  dw8250_platform_driver_init+0x0/0x20 @ 1
[    0.428792] fe680000.serial: ttyS4 at MMIO 0xfe680000 (irq = 62, base_baud = 1500000) is a 16550A
[    0.428992] probe of fe680000.serial returned 1 after 392 usecs
[    0.429198] fe6b0000.serial: ttyS7 at MMIO 0xfe6b0000 (irq = 63, base_baud = 1500000) is a 16550A
[    0.429372] probe of fe6b0000.serial returned 1 after 329 usecs
[    0.429496] initcall dw8250_platform_driver_init+0x0/0x20 returned 0 after 1043 usecs
[    0.429514] calling  hwrng_modinit+0x0/0x9c @ 1
[    0.429627] initcall hwrng_modinit+0x0/0x9c returned 0 after 95 usecs
[    0.429644] calling  rk_rng_driver_init+0x0/0x20 @ 1
[    0.430290] probe of fe388000.rng returned 1 after 446 usecs
[    0.430407] initcall rk_rng_driver_init+0x0/0x20 returned 0 after 729 usecs
[    0.430423] calling  hello_init+0x0/0xe8 @ 1
[    0.430434] drivers/char/hello_driver.c hello_init line 70
[    0.430583] initcall hello_init+0x0/0xe8 returned 0 after 142 usecs
[    0.430601] calling  drm_kms_helper_init+0x0/0x18 @ 1
[    0.430615] initcall drm_kms_helper_init+0x0/0x18 returned 0 after 0 usecs
[    0.430628] calling  drm_core_init+0x0/0xdc @ 1
[    0.430680] initcall drm_core_init+0x0/0xdc returned 0 after 36 usecs
[    0.430696] calling  rockchip_drm_init+0x0/0xdc @ 1
[    0.430731] random: fast init done
[    0.431236] random: crng init done
[    0.431250] iommu: Adding device fe040000.vop to group 9
[    0.431281] rockchip-vop2 fe040000.vop: Linked as a consumer to fe043e00.iommu
[    0.431460] probe of fe040000.vop returned 1 after 271 usecs
[    0.432140] probe_failed
[    0.432156] pinctrl_bind_failed
[    0.432179] probe of fe0c0000.edp returned 0 after 128 usecs
[    0.434307] rockchip-drm display-subsystem: Linked as a consumer to fe040000.vop
[    0.434700] rockchip-drm display-subsystem: Linked as a consumer to fe0c0000.edp
[    0.436180] probe of display-subsystem returned 1 after 2228 usecs
[    0.436318] initcall rockchip_drm_init+0x0/0xdc returned 0 after 5473 usecs
[    0.436335] calling  rk618_scaler_driver_init+0x0/0x20 @ 1
[    0.436484] initcall rk618_scaler_driver_init+0x0/0x20 returned 0 after 129 usecs
[    0.436503] calling  rk618_vif_driver_init+0x0/0x20 @ 1
[    0.436654] initcall rk618_vif_driver_init+0x0/0x20 returned 0 after 131 usecs
[    0.436670] calling  rk618_lvds_driver_init+0x0/0x20 @ 1
[    0.436818] initcall rk618_lvds_driver_init+0x0/0x20 returned 0 after 128 usecs
[    0.436834] calling  rk618_rgb_driver_init+0x0/0x20 @ 1
[    0.436981] initcall rk618_rgb_driver_init+0x0/0x20 returned 0 after 127 usecs
[    0.436998] calling  rk618_hdmi_driver_init+0x0/0x20 @ 1
[    0.437144] initcall rk618_hdmi_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.437160] calling  rk618_dsi_driver_init+0x0/0x20 @ 1
[    0.437303] initcall rk618_dsi_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.437320] calling  rk628_combrxphy_driver_init+0x0/0x20 @ 1
[    0.437464] initcall rk628_combrxphy_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.437481] calling  rk628_combtxphy_driver_init+0x0/0x20 @ 1
[    0.437626] initcall rk628_combtxphy_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.437642] calling  rk628_dsi_driver_init+0x0/0x20 @ 1
[    0.437823] initcall rk628_dsi_driver_init+0x0/0x20 returned 0 after 161 usecs
[    0.437839] calling  rk628_gvi_driver_init+0x0/0x20 @ 1
[    0.437985] initcall rk628_gvi_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.438002] calling  rk628_lvds_driver_init+0x0/0x20 @ 1
[    0.438146] initcall rk628_lvds_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.438158] calling  rk628_post_process_driver_init+0x0/0x20 @ 1
[    0.438325] initcall rk628_post_process_driver_init+0x0/0x20 returned 0 after 146 usecs
[    0.438342] calling  rk628_rgb_driver_init+0x0/0x20 @ 1
[    0.438602] initcall rk628_rgb_driver_init+0x0/0x20 returned 0 after 237 usecs
[    0.438613] calling  rk628_hdmi_driver_init+0x0/0x20 @ 1
[    0.438752] initcall rk628_hdmi_driver_init+0x0/0x20 returned 0 after 125 usecs
[    0.438769] calling  rk628_hdmirx_driver_init+0x0/0x20 @ 1
[    0.438913] initcall rk628_hdmirx_driver_init+0x0/0x20 returned 0 after 126 usecs
[    0.438930] calling  panel_simple_init+0x0/0x38 @ 1
[    0.440586] panel-simple edp-panel: Linked as a consumer to regulator.8
[    0.440621] panel-simple edp-panel: edp-panel supply vsp not found, using dummy regulator
[    0.440673] panel-simple edp-panel: Linked as a consumer to regulator.0
[    0.440698] panel-simple edp-panel: edp-panel supply vsn not found, using dummy regulator
[    0.440790] probe of edp-panel returned 1 after 322 usecs
[    0.441029] initcall panel_simple_init+0x0/0x38 returned 0 after 2032 usecs
[    0.441046] calling  rk630_tve_driver_init+0x0/0x20 @ 1
[    0.441206] initcall rk630_tve_driver_init+0x0/0x20 returned 0 after 142 usecs
[    0.441222] calling  rk1000_driver_init+0x0/0x20 @ 1
[    0.441260] initcall rk1000_driver_init+0x0/0x20 returned 0 after 23 usecs
[    0.441275] calling  sii902x_driver_init+0x0/0x20 @ 1
[    0.441306] initcall sii902x_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.441321] calling  dw_hdmi_hdcp_driver_init+0x0/0x20 @ 1
[    0.441411] initcall dw_hdmi_hdcp_driver_init+0x0/0x20 returned 0 after 72 usecs
[    0.441426] calling  snd_dw_hdmi_driver_init+0x0/0x20 @ 1
[    0.441511] initcall snd_dw_hdmi_driver_init+0x0/0x20 returned 0 after 67 usecs
[    0.441527] calling  dw_hdmi_cec_driver_init+0x0/0x20 @ 1
[    0.441637] initcall dw_hdmi_cec_driver_init+0x0/0x20 returned 0 after 92 usecs
[    0.441654] calling  kbase_platform_driver_init+0x0/0x20 @ 1
[    0.441823] initcall kbase_platform_driver_init+0x0/0x20 returned 0 after 149 usecs
[    0.441839] calling  kbase_platform_driver_init+0x0/0x20 @ 1
[    0.442002] initcall kbase_platform_driver_init+0x0/0x20 returned 0 after 143 usecs
[    0.442022] calling  topology_sysfs_init+0x0/0x38 @ 1
[    0.442033] mali fde60000.gpu: Kernel DDK version g7p1-01bet0
[    0.442111] initcall topology_sysfs_init+0x0/0x38 returned 0 after 59 usecs
[    0.442119] mali fde60000.gpu: Device initialization Deferred
[    0.442130] calling  cacheinfo_sysfs_init+0x0/0x38 @ 1
[    0.442169] probe_failed
[    0.442179] cacheinfo: Unable to detect cache hierarchy for CPU 0
[    0.442188] pinctrl_bind_failed
[    0.442201] initcall cacheinfo_sysfs_init+0x0/0x38 returned -2 after 47 usecs
[    0.442208] probe of fde60000.gpu returned 0 after 294 usecs
[    0.442223] calling  brd_init+0x0/0x1d8 @ 1
[    0.447402] brd: module loaded
[    0.447438] initcall brd_init+0x0/0x1d8 returned 0 after 5072 usecs
[    0.447449] calling  loop_init+0x0/0x170 @ 1
[    0.457568] loop: module loaded
[    0.457599] initcall loop_init+0x0/0x170 returned 0 after 9895 usecs
[    0.457617] calling  zram_init+0x0/0x124 @ 1
[    0.457949] zram: Added device: zram0
[    0.457971] initcall zram_init+0x0/0x124 returned 0 after 329 usecs
[    0.457986] calling  at24_init+0x0/0x54 @ 1
[    0.458027] initcall at24_init+0x0/0x54 returned 0 after 26 usecs
[    0.458039] calling  rk618_driver_init+0x0/0x20 @ 1
[    0.458066] initcall rk618_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.458083] calling  rk628_i2c_driver_init+0x0/0x20 @ 1
[    0.458114] initcall rk628_i2c_driver_init+0x0/0x20 returned 0 after 15 usecs
[    0.458129] calling  rk630_i2c_driver_init+0x0/0x20 @ 1
[    0.458160] initcall rk630_i2c_driver_init+0x0/0x20 returned 0 after 14 usecs
[    0.458175] calling  rk808_i2c_driver_init+0x0/0x20 @ 1
[    0.458205] initcall rk808_i2c_driver_init+0x0/0x20 returned 0 after 14 usecs
[    0.458255] calling  rk1000_driver_init+0x0/0x20 @ 1
[    0.458289] initcall rk1000_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.458306] calling  fusb30x_driver_init+0x0/0x20 @ 1
[    0.458339] initcall fusb30x_driver_init+0x0/0x20 returned 0 after 18 usecs
[    0.458356] calling  deferred_freelist_init+0x0/0xe4 @ 1
[    0.458542] initcall deferred_freelist_init+0x0/0xe4 returned 0 after 167 usecs
[    0.458558] calling  dmabuf_page_pool_init_shrinker+0x0/0x1c @ 1
[    0.458572] initcall dmabuf_page_pool_init_shrinker+0x0/0x1c returned 0 after 1 usecs
[    0.458584] calling  system_heap_create+0x0/0x444 @ 1
[    0.458596] system_heap: orders[0] = 6
[    0.458606] system_heap: orders[1] = 4
[    0.458616] system_heap: orders[2] = 0
[    0.459031] initcall system_heap_create+0x0/0x444 returned 0 after 421 usecs
[    0.459049] calling  add_default_cma_heap+0x0/0x234 @ 1
[    0.459225] initcall add_default_cma_heap+0x0/0x234 returned 0 after 157 usecs
[    0.459237] calling  sw_sync_dev_init+0x0/0x1c @ 1
[    0.459339] initcall sw_sync_dev_init+0x0/0x1c returned 0 after 89 usecs
[    0.459356] calling  init_sd+0x0/0x204 @ 1
[    0.459442] initcall init_sd+0x0/0x204 returned 0 after 68 usecs
[    0.459458] calling  init_sg+0x0/0x1e4 @ 1
[    0.459501] initcall init_sg+0x0/0x1e4 returned 0 after 30 usecs
[    0.459517] calling  init_ch_module+0x0/0xd0 @ 1
[    0.459528] SCSI Media Changer driver v0.25
[    0.459570] initcall init_ch_module+0x0/0xd0 returned 0 after 37 usecs
[    0.459586] calling  nvme_core_init+0x0/0x174 @ 1
[    0.460054] initcall nvme_core_init+0x0/0x174 returned 0 after 440 usecs
[    0.460072] calling  nvme_init+0x0/0x28 @ 1
[    0.460122] initcall nvme_init+0x0/0x28 returned 0 after 33 usecs
[    0.460138] calling  ahci_pci_driver_init+0x0/0x28 @ 1
[    0.460180] initcall ahci_pci_driver_init+0x0/0x28 returned 0 after 26 usecs
[    0.460191] calling  ahci_driver_init+0x0/0x20 @ 1
[    0.460632] initcall ahci_driver_init+0x0/0x20 returned 0 after 420 usecs
[    0.460649] calling  spidev_init+0x0/0xc8 @ 1
[    0.460697] initcall spidev_init+0x0/0xc8 returned 0 after 32 usecs
[    0.460715] calling  rockchip_spi_driver_init+0x0/0x20 @ 1
[    0.461250] initcall rockchip_spi_driver_init+0x0/0x20 returned 0 after 506 usecs
[    0.461267] calling  dummy_init_module+0x0/0x9c @ 1
[    0.461620] initcall dummy_init_module+0x0/0x9c returned 0 after 329 usecs
[    0.461632] calling  net_olddevs_init+0x0/0x34 @ 1
[    0.461649] initcall net_olddevs_init+0x0/0x34 returned 0 after 7 usecs
[    0.461664] calling  fixed_mdio_bus_init+0x0/0x118 @ 1
[    0.461870] initcall fixed_mdio_bus_init+0x0/0x118 returned 0 after 186 usecs
[    0.461880] calling  phy_module_init+0x0/0x24 @ 1
[    0.462009] initcall phy_module_init+0x0/0x24 returned 0 after 109 usecs
[    0.462024] calling  phy_module_init+0x0/0x24 @ 1
[    0.462053] initcall phy_module_init+0x0/0x24 returned 0 after 15 usecs
[    0.462067] calling  phy_module_init+0x0/0x24 @ 1
[    0.462096] initcall phy_module_init+0x0/0x24 returned 0 after 14 usecs
[    0.462104] calling  tun_init+0x0/0xc0 @ 1
[    0.462110] tun: Universal TUN/TAP device driver, 1.6
[    0.462260] initcall tun_init+0x0/0xc0 returned 0 after 143 usecs
[    0.462277] calling  veth_init+0x0/0x1c @ 1
[    0.462291] initcall veth_init+0x0/0x1c returned 0 after 1 usecs
[    0.462303] calling  stmmac_init+0x0/0x64 @ 1
[    0.462332] initcall stmmac_init+0x0/0x64 returned 0 after 15 usecs
[    0.462340] calling  rk_gmac_dwmac_driver_init+0x0/0x20 @ 1
[    0.463335] rk_gmac-dwmac fe010000.ethernet: no regulator found
[    0.463355] rk_gmac-dwmac fe010000.ethernet: clock input or output? (input).
[    0.463370] rk_gmac-dwmac fe010000.ethernet: TX delay(0x46).
[    0.463382] rk_gmac-dwmac fe010000.ethernet: RX delay(0x21).
[    0.463398] rk_gmac-dwmac fe010000.ethernet: integrated PHY? (no).
[    0.463439] rk_gmac-dwmac fe010000.ethernet: clock input from PHY
[    0.463675] rk_gmac-dwmac fe010000.ethernet: init for RGMII
[    0.463875] rk_gmac-dwmac fe010000.ethernet: User ID: 0x30, Synopsys ID: 0x51
[    0.463892] rk_gmac-dwmac fe010000.ethernet:         DWMAC4/5
[    0.463907] rk_gmac-dwmac fe010000.ethernet: DMA HW capability register supported
[    0.463919] rk_gmac-dwmac fe010000.ethernet: RX Checksum Offload Engine supported
[    0.463930] rk_gmac-dwmac fe010000.ethernet: TX Checksum insertion supported
[    0.463941] rk_gmac-dwmac fe010000.ethernet: Wake-Up On Lan supported
[    0.463971] rk_gmac-dwmac fe010000.ethernet: TSO supported
[    0.463985] rk_gmac-dwmac fe010000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    0.463998] rk_gmac-dwmac fe010000.ethernet: TSO feature enabled
[    0.595281] probe of stmmac-1:01 returned 1 after 33 usecs
[    0.595637] probe of fe010000.ethernet returned 1 after 133102 usecs
[    0.595904] initcall rk_gmac_dwmac_driver_init+0x0/0x20 returned 0 after 130420 usecs
[    0.595921] calling  ppp_init+0x0/0x128 @ 1
[    0.595933] PPP generic driver version 2.4.2
[    0.596084] initcall ppp_init+0x0/0x128 returned 0 after 143 usecs
[    0.596100] calling  ppp_async_init+0x0/0x48 @ 1
[    0.596115] initcall ppp_async_init+0x0/0x48 returned 0 after 1 usecs
[    0.596128] calling  bsdcomp_init+0x0/0x40 @ 1
[    0.596139] PPP BSD Compression module registered
[    0.596150] initcall bsdcomp_init+0x0/0x40 returned 0 after 10 usecs
[    0.596162] calling  deflate_init+0x0/0x60 @ 1
[    0.596173] PPP Deflate Compression module registered
[    0.596184] initcall deflate_init+0x0/0x60 returned 0 after 10 usecs
[    0.596196] calling  ppp_mppe_init+0x0/0xd0 @ 1
[    0.596229] PPP MPPE Compression module registered
[    0.596243] initcall ppp_mppe_init+0x0/0xd0 returned 0 after 32 usecs
[    0.596254] calling  ppp_sync_init+0x0/0x48 @ 1
[    0.596266] initcall ppp_sync_init+0x0/0x48 returned 0 after 0 usecs
[    0.596278] calling  pppox_init+0x0/0x1c @ 1
[    0.596289] NET: Registered protocol family 24
[    0.596296] initcall pppox_init+0x0/0x1c returned 0 after 6 usecs
[    0.596302] calling  pppoe_init+0x0/0x9c @ 1
[    0.596326] initcall pppoe_init+0x0/0x9c returned 0 after 15 usecs
[    0.596339] calling  pptp_init_module+0x0/0xdc @ 1
[    0.596349] PPTP driver version 0.8.5
[    0.596566] initcall pptp_init_module+0x0/0xdc returned 0 after 207 usecs
[    0.596580] calling  slip_init+0x0/0xbc @ 1
[    0.596591] SLIP: version 0.8.4-NET3.019-NEWTTY (dynamic channels, max=256) (6 bit encapsulation enabled).
[    0.596601] CSLIP: code copyright 1989 Regents of the University of California.
[    0.596616] initcall slip_init+0x0/0xbc returned 0 after 23 usecs
[    0.596629] calling  catc_driver_init+0x0/0x28 @ 1
[    0.596707] usbcore: registered new interface driver catc
[    0.596724] initcall catc_driver_init+0x0/0x28 returned 0 after 79 usecs
[    0.596736] calling  kaweth_driver_init+0x0/0x28 @ 1
[    0.596789] usbcore: registered new interface driver kaweth
[    0.596808] initcall kaweth_driver_init+0x0/0x28 returned 0 after 56 usecs
[    0.596821] calling  pegasus_init+0x0/0x58 @ 1
[    0.596833] pegasus: v0.9.3 (2013/04/25), Pegasus/Pegasus II USB Ethernet driver
[    0.596880] usbcore: registered new interface driver pegasus
[    0.596896] initcall pegasus_init+0x0/0x58 returned 0 after 59 usecs
[    0.596909] calling  rtl8150_driver_init+0x0/0x28 @ 1
[    0.596951] usbcore: registered new interface driver rtl8150
[    0.596966] initcall rtl8150_driver_init+0x0/0x28 returned 0 after 43 usecs
[    0.596980] calling  rtl8152_driver_init+0x0/0x28 @ 1
[    0.597025] usbcore: registered new interface driver r8152
[    0.597034] initcall rtl8152_driver_init+0x0/0x28 returned 0 after 40 usecs
[    0.597048] calling  hso_init+0x0/0x198 @ 1
[    0.597060] hso: drivers/net/usb/hso.c: Option Wireless
[    0.597118] usbcore: registered new interface driver hso
[    0.597134] initcall hso_init+0x0/0x198 returned 0 after 70 usecs
[    0.597147] calling  asix_driver_init+0x0/0x28 @ 1
[    0.597190] usbcore: registered new interface driver asix
[    0.597206] initcall asix_driver_init+0x0/0x28 returned 0 after 44 usecs
[    0.597218] calling  ax88179_178a_driver_init+0x0/0x28 @ 1
[    0.597258] usbcore: registered new interface driver ax88179_178a
[    0.597269] initcall ax88179_178a_driver_init+0x0/0x28 returned 0 after 36 usecs
[    0.597285] calling  cdc_driver_init+0x0/0x28 @ 1
[    0.597324] usbcore: registered new interface driver cdc_ether
[    0.597340] initcall cdc_driver_init+0x0/0x28 returned 0 after 41 usecs
[    0.597353] calling  eem_driver_init+0x0/0x28 @ 1
[    0.597392] usbcore: registered new interface driver cdc_eem
[    0.597407] initcall eem_driver_init+0x0/0x28 returned 0 after 40 usecs
[    0.597420] calling  dm9601_driver_init+0x0/0x28 @ 1
[    0.597458] usbcore: registered new interface driver dm9601
[    0.597473] initcall dm9601_driver_init+0x0/0x28 returned 0 after 39 usecs
[    0.597486] calling  smsc75xx_driver_init+0x0/0x28 @ 1
[    0.597527] usbcore: registered new interface driver smsc75xx
[    0.597543] initcall smsc75xx_driver_init+0x0/0x28 returned 0 after 46 usecs
[    0.597557] calling  smsc95xx_driver_init+0x0/0x28 @ 1
[    0.597599] usbcore: registered new interface driver smsc95xx
[    0.597615] initcall smsc95xx_driver_init+0x0/0x28 returned 0 after 44 usecs
[    0.597629] calling  gl620a_driver_init+0x0/0x28 @ 1
[    0.597667] usbcore: registered new interface driver gl620a
[    0.597682] initcall gl620a_driver_init+0x0/0x28 returned 0 after 39 usecs
[    0.597695] calling  net1080_driver_init+0x0/0x28 @ 1
[    0.597735] usbcore: registered new interface driver net1080
[    0.597745] initcall net1080_driver_init+0x0/0x28 returned 0 after 34 usecs
[    0.597760] calling  plusb_driver_init+0x0/0x28 @ 1
[    0.597805] usbcore: registered new interface driver plusb
[    0.597821] initcall plusb_driver_init+0x0/0x28 returned 0 after 45 usecs
[    0.597834] calling  rndis_driver_init+0x0/0x28 @ 1
[    0.597876] usbcore: registered new interface driver rndis_host
[    0.597892] initcall rndis_driver_init+0x0/0x28 returned 0 after 43 usecs
[    0.597905] calling  cdc_subset_driver_init+0x0/0x28 @ 1
[    0.597943] usbcore: registered new interface driver cdc_subset
[    0.597959] initcall cdc_subset_driver_init+0x0/0x28 returned 0 after 39 usecs
[    0.597968] calling  zaurus_driver_init+0x0/0x28 @ 1
[    0.598002] usbcore: registered new interface driver zaurus
[    0.598018] initcall zaurus_driver_init+0x0/0x28 returned 0 after 39 usecs
[    0.598032] calling  mcs7830_driver_init+0x0/0x28 @ 1
[    0.598072] usbcore: registered new interface driver MOSCHIP usb-ethernet driver
[    0.598088] initcall mcs7830_driver_init+0x0/0x28 returned 0 after 41 usecs
[    0.598101] calling  usbnet_init+0x0/0x40 @ 1
[    0.598118] initcall usbnet_init+0x0/0x40 returned 0 after 4 usecs
[    0.598130] calling  int51x1_driver_init+0x0/0x28 @ 1
[    0.598172] usbcore: registered new interface driver int51x1
[    0.598188] initcall int51x1_driver_init+0x0/0x28 returned 0 after 43 usecs
[    0.598201] calling  kalmia_driver_init+0x0/0x28 @ 1
[    0.598259] usbcore: registered new interface driver kalmia
[    0.598275] initcall kalmia_driver_init+0x0/0x28 returned 0 after 63 usecs
[    0.598289] calling  ipheth_driver_init+0x0/0x28 @ 1
[    0.598329] usbcore: registered new interface driver ipheth
[    0.598345] initcall ipheth_driver_init+0x0/0x28 returned 0 after 41 usecs
[    0.598359] calling  sierra_net_driver_init+0x0/0x28 @ 1
[    0.598396] usbcore: registered new interface driver sierra_net
[    0.598411] initcall sierra_net_driver_init+0x0/0x28 returned 0 after 37 usecs
[    0.598425] calling  cx82310_driver_init+0x0/0x28 @ 1
[    0.598466] usbcore: registered new interface driver cx82310_eth
[    0.598476] initcall cx82310_driver_init+0x0/0x28 returned 0 after 38 usecs
[    0.598484] calling  cdc_ncm_driver_init+0x0/0x28 @ 1
[    0.598528] usbcore: registered new interface driver cdc_ncm
[    0.598544] initcall cdc_ncm_driver_init+0x0/0x28 returned 0 after 44 usecs
[    0.598558] calling  qmi_wwan_driver_init+0x0/0x28 @ 1
[    0.598598] usbcore: registered new interface driver qmi_wwan
[    0.598614] initcall qmi_wwan_driver_init+0x0/0x28 returned 0 after 41 usecs
[    0.598626] calling  cdc_mbim_driver_init+0x0/0x28 @ 1
[    0.598667] usbcore: registered new interface driver cdc_mbim
[    0.598683] initcall cdc_mbim_driver_init+0x0/0x28 returned 0 after 42 usecs
[    0.598697] calling  dwc3_driver_init+0x0/0x20 @ 1
[    0.599043] initcall dwc3_driver_init+0x0/0x20 returned 0 after 328 usecs
[    0.599059] calling  dwc3_haps_driver_init+0x0/0x28 @ 1
[    0.599110] initcall dwc3_haps_driver_init+0x0/0x28 returned 0 after 35 usecs
[    0.599126] calling  dwc3_of_simple_driver_init+0x0/0x20 @ 1
[    0.599738] dwc3 fcc00000.dwc3: Failed to get clk 'ref': -2
[    0.602880] probe of fcc00000.dwc3 returned 1 after 3278 usecs
[    0.602922] probe of usbdrd returned 1 after 3711 usecs
[    0.603340] initcall dwc3_of_simple_driver_init+0x0/0x20 returned 0 after 4095 usecs
[    0.603358] calling  dwc3_rockchip_driver_init+0x0/0x20 @ 1
[    0.603654] initcall dwc3_rockchip_driver_init+0x0/0x20 returned 0 after 272 usecs
[    0.603670] calling  dwc2_platform_driver_init+0x0/0x20 @ 1
[    0.604189] initcall dwc2_platform_driver_init+0x0/0x20 returned 0 after 489 usecs
[    0.604202] calling  mon_init+0x0/0x13c @ 1
[    0.604380] initcall mon_init+0x0/0x13c returned 0 after 164 usecs
[    0.604397] calling  ehci_hcd_init+0x0/0xc0 @ 1
[    0.604409] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    0.604430] initcall ehci_hcd_init+0x0/0xc0 returned 0 after 18 usecs
[    0.604439] calling  ehci_pci_init+0x0/0x80 @ 1
[    0.604446] ehci-pci: EHCI PCI platform driver
[    0.604515] initcall ehci_pci_init+0x0/0x80 returned 0 after 64 usecs
[    0.604531] calling  ehci_platform_init+0x0/0x58 @ 1
[    0.604543] ehci-platform: EHCI generic platform driver
[    0.606754] ehci-platform fd800000.usb: EHCI Host Controller
[    0.606902] ehci-platform fd800000.usb: new USB bus registered, assigned bus number 1
[    0.607031] ehci-platform fd800000.usb: irq 11, io mem 0xfd800000
[    0.618264] ehci-platform fd800000.usb: USB 2.0 started, EHCI 1.00
[    0.618446] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 4.19
[    0.618462] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    0.618475] usb usb1: Product: EHCI Host Controller
[    0.618488] usb usb1: Manufacturer: Linux 4.19.232 ehci_hcd
[    0.618501] usb usb1: SerialNumber: fd800000.usb
[    0.618854] hub 1-0:1.0: USB hub found
[    0.618897] hub 1-0:1.0: 1 port detected
[    0.619066] probe of 1-0:1.0 returned 1 after 221 usecs
[    0.619144] probe of usb1 returned 1 after 403 usecs
[    0.619223] probe of fd800000.usb returned 1 after 14609 usecs
[    0.621367] ehci-platform fd880000.usb: EHCI Host Controller
[    0.621507] ehci-platform fd880000.usb: new USB bus registered, assigned bus number 2
[    0.621649] ehci-platform fd880000.usb: irq 13, io mem 0xfd880000
[    0.634916] ehci-platform fd880000.usb: USB 2.0 started, EHCI 1.00
[    0.635087] usb usb2: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 4.19
[    0.635103] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    0.635116] usb usb2: Product: EHCI Host Controller
[    0.635129] usb usb2: Manufacturer: Linux 4.19.232 ehci_hcd
[    0.635140] usb usb2: SerialNumber: fd880000.usb
[    0.635467] hub 2-0:1.0: USB hub found
[    0.635513] hub 2-0:1.0: 1 port detected
[    0.635659] probe of 2-0:1.0 returned 1 after 201 usecs
[    0.635735] probe of usb2 returned 1 after 366 usecs
[    0.635800] probe of fd880000.usb returned 1 after 16554 usecs
[    0.636119] initcall ehci_platform_init+0x0/0x58 returned 0 after 30828 usecs
[    0.636136] calling  ohci_hcd_mod_init+0x0/0x94 @ 1
[    0.636150] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    0.636172] initcall ohci_hcd_mod_init+0x0/0x94 returned 0 after 19 usecs
[    0.636187] calling  ohci_platform_init+0x0/0x58 @ 1
[    0.636197] ohci-platform: OHCI generic platform driver
[    0.636374] ohci-platform fd840000.usb: Generic Platform OHCI controller
[    0.636518] ohci-platform fd840000.usb: new USB bus registered, assigned bus number 3
[    0.636639] ohci-platform fd840000.usb: irq 12, io mem 0xfd840000
[    0.695708] usb usb3: New USB device found, idVendor=1d6b, idProduct=0001, bcdDevice= 4.19
[    0.695725] usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    0.695739] usb usb3: Product: Generic Platform OHCI controller
[    0.695750] usb usb3: Manufacturer: Linux 4.19.232 ohci_hcd
[    0.695761] usb usb3: SerialNumber: fd840000.usb
[    0.696083] hub 3-0:1.0: USB hub found
[    0.696123] hub 3-0:1.0: 1 port detected
[    0.696269] probe of 3-0:1.0 returned 1 after 195 usecs
[    0.696344] probe of usb3 returned 1 after 362 usecs
[    0.696423] probe of fd840000.usb returned 1 after 60142 usecs
[    0.696540] ohci-platform fd8c0000.usb: Generic Platform OHCI controller
[    0.696681] ohci-platform fd8c0000.usb: new USB bus registered, assigned bus number 4
[    0.696795] ohci-platform fd8c0000.usb: irq 14, io mem 0xfd8c0000
[    0.755695] usb usb4: New USB device found, idVendor=1d6b, idProduct=0001, bcdDevice= 4.19
[    0.755712] usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    0.755726] usb usb4: Product: Generic Platform OHCI controller
[    0.755738] usb usb4: Manufacturer: Linux 4.19.232 ohci_hcd
[    0.755750] usb usb4: SerialNumber: fd8c0000.usb
[    0.756074] hub 4-0:1.0: USB hub found
[    0.756114] hub 4-0:1.0: 1 port detected
[    0.756261] probe of 4-0:1.0 returned 1 after 200 usecs
[    0.756373] probe of usb4 returned 1 after 398 usecs
[    0.756449] probe of fd8c0000.usb returned 1 after 60003 usecs
[    0.756764] initcall ohci_platform_init+0x0/0x58 returned 0 after 117732 usecs
[    0.756774] calling  xhci_hcd_init+0x0/0x28 @ 1
[    0.756797] initcall xhci_hcd_init+0x0/0x28 returned 0 after 13 usecs
[    0.756813] calling  xhci_pci_init+0x0/0x68 @ 1
[    0.756890] initcall xhci_pci_init+0x0/0x68 returned 0 after 61 usecs
[    0.756906] calling  xhci_plat_init+0x0/0x34 @ 1
[    0.757415] initcall xhci_plat_init+0x0/0x34 returned 0 after 481 usecs
[    0.757430] calling  acm_init+0x0/0xf8 @ 1
[    0.757523] usbcore: registered new interface driver cdc_acm
[    0.757537] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[    0.757551] initcall acm_init+0x0/0xf8 returned 0 after 103 usecs
[    0.757564] calling  usblp_driver_init+0x0/0x28 @ 1
[    0.757625] usbcore: registered new interface driver usblp
[    0.757642] initcall usblp_driver_init+0x0/0x28 returned 0 after 62 usecs
[    0.757655] calling  wdm_driver_init+0x0/0x28 @ 1
[    0.757709] usbcore: registered new interface driver cdc_wdm
[    0.757726] initcall wdm_driver_init+0x0/0x28 returned 0 after 55 usecs
[    0.757734] calling  uas_init+0x0/0x68 @ 1
[    0.757895] usbcore: registered new interface driver uas
[    0.757913] initcall uas_init+0x0/0x68 returned 0 after 165 usecs
[    0.757927] calling  usb_storage_driver_init+0x0/0x40 @ 1
[    0.757999] usbcore: registered new interface driver usb-storage
[    0.758017] initcall usb_storage_driver_init+0x0/0x40 returned 0 after 73 usecs
[    0.758031] calling  alauda_driver_init+0x0/0x40 @ 1
[    0.758076] usbcore: registered new interface driver ums-alauda
[    0.758091] initcall alauda_driver_init+0x0/0x40 returned 0 after 45 usecs
[    0.758104] calling  cypress_driver_init+0x0/0x40 @ 1
[    0.758147] usbcore: registered new interface driver ums-cypress
[    0.758163] initcall cypress_driver_init+0x0/0x40 returned 0 after 43 usecs
[    0.758177] calling  datafab_driver_init+0x0/0x40 @ 1
[    0.758242] usbcore: registered new interface driver ums-datafab
[    0.758255] initcall datafab_driver_init+0x0/0x40 returned 0 after 62 usecs
[    0.758270] calling  ene_ub6250_driver_init+0x0/0x48 @ 1
[    0.758317] usbcore: registered new interface driver ums_eneub6250
[    0.758333] initcall ene_ub6250_driver_init+0x0/0x48 returned 0 after 48 usecs
[    0.758347] calling  freecom_driver_init+0x0/0x40 @ 1
[    0.758388] usbcore: registered new interface driver ums-freecom
[    0.758404] initcall freecom_driver_init+0x0/0x40 returned 0 after 41 usecs
[    0.758419] calling  isd200_driver_init+0x0/0x40 @ 1
[    0.758460] usbcore: registered new interface driver ums-isd200
[    0.758470] initcall isd200_driver_init+0x0/0x40 returned 0 after 37 usecs
[    0.758479] calling  jumpshot_driver_init+0x0/0x40 @ 1
[    0.758513] usbcore: registered new interface driver ums-jumpshot
[    0.758531] initcall jumpshot_driver_init+0x0/0x40 returned 0 after 41 usecs
[    0.758544] calling  karma_driver_init+0x0/0x40 @ 1
[    0.758587] usbcore: registered new interface driver ums-karma
[    0.758603] initcall karma_driver_init+0x0/0x40 returned 0 after 43 usecs
[    0.758616] calling  onetouch_driver_init+0x0/0x40 @ 1
[    0.758658] usbcore: registered new interface driver ums-onetouch
[    0.758676] initcall onetouch_driver_init+0x0/0x40 returned 0 after 45 usecs
[    0.758689] calling  sddr09_driver_init+0x0/0x40 @ 1
[    0.758736] usbcore: registered new interface driver ums-sddr09
[    0.758753] initcall sddr09_driver_init+0x0/0x40 returned 0 after 48 usecs
[    0.758767] calling  sddr55_driver_init+0x0/0x40 @ 1
[    0.758813] usbcore: registered new interface driver ums-sddr55
[    0.758829] initcall sddr55_driver_init+0x0/0x40 returned 0 after 45 usecs
[    0.758842] calling  usbat_driver_init+0x0/0x40 @ 1
[    0.758884] usbcore: registered new interface driver ums-usbat
[    0.758900] initcall usbat_driver_init+0x0/0x40 returned 0 after 43 usecs
[    0.758914] calling  usb_serial_init+0x0/0x15c @ 1
[    0.758999] usbcore: registered new interface driver usbserial_generic
[    0.759029] usbserial: USB Serial support registered for generic
[    0.759049] initcall usb_serial_init+0x0/0x15c returned 0 after 117 usecs
[    0.759063] calling  usb_serial_module_init+0x0/0x2c @ 1
[    0.759104] usbcore: registered new interface driver option
[    0.759131] usbserial: USB Serial support registered for GSM modem (1-port)
[    0.759211] initcall usb_serial_module_init+0x0/0x2c returned 0 after 129 usecs
[    0.759226] calling  tv_driver_init+0x0/0x28 @ 1
[    0.759274] usbcore: registered new interface driver trancevibrator
[    0.759291] initcall tv_driver_init+0x0/0x28 returned 0 after 49 usecs
[    0.759304] calling  gadget_cfs_init+0x0/0x60 @ 1
[    0.759384] initcall gadget_cfs_init+0x0/0x60 returned 0 after 64 usecs
[    0.759401] calling  acmmod_init+0x0/0x1c @ 1
[    0.759415] initcall acmmod_init+0x0/0x1c returned 0 after 1 usecs
[    0.759426] calling  userial_init+0x0/0x184 @ 1
[    0.759438] initcall userial_init+0x0/0x184 returned 0 after 4 usecs
[    0.759446] calling  rndismod_init+0x0/0x1c @ 1
[    0.759460] initcall rndismod_init+0x0/0x1c returned 0 after 0 usecs
[    0.759472] calling  mass_storagemod_init+0x0/0x1c @ 1
[    0.759486] initcall mass_storagemod_init+0x0/0x1c returned 0 after 1 usecs
[    0.759498] calling  ffsmod_init+0x0/0x1c @ 1
[    0.759511] initcall ffsmod_init+0x0/0x1c returned 0 after 0 usecs
[    0.759523] calling  uvcmod_init+0x0/0x1c @ 1
[    0.759537] initcall uvcmod_init+0x0/0x1c returned 0 after 1 usecs
[    0.759548] calling  midimod_init+0x0/0x1c @ 1
[    0.759561] initcall midimod_init+0x0/0x1c returned 0 after 1 usecs
[    0.759573] calling  accessorymod_init+0x0/0x1c @ 1
[    0.759586] initcall accessorymod_init+0x0/0x1c returned 0 after 0 usecs
[    0.759599] calling  audio_sourcemod_init+0x0/0x1c @ 1
[    0.759613] initcall audio_sourcemod_init+0x0/0x1c returned 0 after 1 usecs
[    0.759624] calling  input_leds_init+0x0/0x1c @ 1
[    0.759639] initcall input_leds_init+0x0/0x1c returned 0 after 1 usecs
[    0.759651] calling  evdev_init+0x0/0x1c @ 1
[    0.759663] initcall evdev_init+0x0/0x1c returned 0 after 0 usecs
[    0.759671] calling  adc_keys_driver_init+0x0/0x20 @ 1
[    0.759975] initcall adc_keys_driver_init+0x0/0x20 returned 0 after 287 usecs
[    0.759992] calling  xpad_driver_init+0x0/0x28 @ 1
[    0.760050] usbcore: registered new interface driver xpad
[    0.760067] initcall xpad_driver_init+0x0/0x28 returned 0 after 59 usecs
[    0.760081] calling  usb_acecad_driver_init+0x0/0x28 @ 1
[    0.760127] usbcore: registered new interface driver usb_acecad
[    0.760143] initcall usb_acecad_driver_init+0x0/0x28 returned 0 after 47 usecs
[    0.760152] calling  aiptek_driver_init+0x0/0x28 @ 1
[    0.760195] usbcore: registered new interface driver aiptek
[    0.760213] initcall aiptek_driver_init+0x0/0x28 returned 0 after 50 usecs
[    0.760227] calling  gtco_driverinfo_table_init+0x0/0x28 @ 1
[    0.760274] usbcore: registered new interface driver gtco
[    0.760292] initcall gtco_driverinfo_table_init+0x0/0x28 returned 0 after 48 usecs
[    0.760305] calling  hanwang_driver_init+0x0/0x28 @ 1
[    0.760350] usbcore: registered new interface driver hanwang
[    0.760367] initcall hanwang_driver_init+0x0/0x28 returned 0 after 45 usecs
[    0.760381] calling  kbtab_driver_init+0x0/0x28 @ 1
[    0.760421] usbcore: registered new interface driver kbtab
[    0.760438] initcall kbtab_driver_init+0x0/0x28 returned 0 after 46 usecs
[    0.760454] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760491] initcall gsl_ts_init+0x0/0x20 returned 0 after 22 usecs
[    0.760506] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760537] initcall gsl_ts_init+0x0/0x20 returned 0 after 15 usecs
[    0.760552] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760582] initcall gsl_ts_init+0x0/0x20 returned 0 after 15 usecs
[    0.760598] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760636] initcall gsl_ts_init+0x0/0x20 returned 0 after 22 usecs
[    0.760652] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760684] initcall gsl_ts_init+0x0/0x20 returned 0 after 17 usecs
[    0.760699] calling  gsl_ts_init+0x0/0x20 @ 1
[    0.760729] initcall gsl_ts_init+0x0/0x20 returned 0 after 16 usecs
[    0.760747] calling  goodix_ts_init+0x0/0x6c @ 1
[    0.760896] initcall goodix_ts_init+0x0/0x6c returned 0 after 130 usecs
[    0.760913] calling  gt1x_ts_init+0x0/0x58 @ 1
[    0.760926] <<GTP-FUNC>> Func:gt1x_ts_init@Line:844
[    0.760937] <<GTP-DBG>>[gt1x_ts_init:845]GTP driver installing...
[    0.760968] initcall gt1x_ts_init+0x0/0x58 returned 0 after 39 usecs
[    0.760983] calling  hyn_ts_init+0x0/0x20 @ 1
[    0.761014] initcall hyn_ts_init+0x0/0x20 returned 0 after 16 usecs
[    0.761028] calling  fts_ts_init+0x0/0x44 @ 1
[    0.761059] initcall fts_ts_init+0x0/0x44 returned 0 after 15 usecs
[    0.761074] calling  cyttsp5_i2c_driver_init+0x0/0x20 @ 1
[    0.761105] initcall cyttsp5_i2c_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.761123] calling  cyttsp5_loader_init+0x0/0x84 @ 1
[    0.761136] cyttsp5_loader_init: Parade TTSP FW Loader Driver (Built TTDA.03.08.874312) rc=0
[    0.761149] initcall cyttsp5_loader_init+0x0/0x84 returned 0 after 12 usecs
[    0.761161] calling  cyttsp5_device_access_init+0x0/0x84 @ 1
[    0.761173] cyttsp5_device_access_init: Parade TTSP Device Access Driver (Built TTDA.03.08.874312) rc=0
[    0.761186] initcall cyttsp5_device_access_init+0x0/0x84 returned 0 after 11 usecs
[    0.761199] calling  rk_pwm_driver_init+0x0/0x28 @ 1
[    0.761528] initcall rk_pwm_driver_init+0x0/0x28 returned -19 after 307 usecs
[    0.761545] calling  gsensor_kxtj9_driver_init+0x0/0x20 @ 1
[    0.761603] initcall gsensor_kxtj9_driver_init+0x0/0x20 returned 0 after 20 usecs
[    0.761620] calling  gsensor_mma8452_driver_init+0x0/0x20 @ 1
[    0.761654] initcall gsensor_mma8452_driver_init+0x0/0x20 returned 0 after 19 usecs
[    0.761670] calling  gsensor_lis3dh_driver_init+0x0/0x20 @ 1
[    0.761700] initcall gsensor_lis3dh_driver_init+0x0/0x20 returned 0 after 15 usecs
[    0.761716] calling  gsensor_mma7660_driver_init+0x0/0x20 @ 1
[    0.761748] initcall gsensor_mma7660_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.761764] calling  gsensor_mxc6655_driver_init+0x0/0x20 @ 1
[    0.761795] initcall gsensor_mxc6655_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.761805] calling  gsensor_lsm303d_driver_init+0x0/0x20 @ 1
[    0.761830] initcall gsensor_lsm303d_driver_init+0x0/0x20 returned 0 after 15 usecs
[    0.761846] calling  gsensor_mc3230_driver_init+0x0/0x20 @ 1
[    0.761877] initcall gsensor_mc3230_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.761892] calling  gsensor_mpu6880_driver_init+0x0/0x20 @ 1
[    0.761928] initcall gsensor_mpu6880_driver_init+0x0/0x20 returned 0 after 19 usecs
[    0.761943] calling  gsensor_sc7660_driver_init+0x0/0x20 @ 1
[    0.761975] initcall gsensor_sc7660_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.761990] calling  gsensor_sc7a20_driver_init+0x0/0x20 @ 1
[    0.762022] initcall gsensor_sc7a20_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762036] calling  gsensor_sc7a30_driver_init+0x0/0x20 @ 1
[    0.762063] initcall gsensor_sc7a30_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762078] calling  gsensor_mpu6500_driver_init+0x0/0x20 @ 1
[    0.762110] initcall gsensor_mpu6500_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762125] calling  gsensor_lsm330_driver_init+0x0/0x20 @ 1
[    0.762157] initcall gsensor_lsm330_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762172] calling  gsensor_bma2x2_driver_init+0x0/0x20 @ 1
[    0.762204] initcall gsensor_bma2x2_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762219] calling  gsensor_mir3da_driver_init+0x0/0x20 @ 1
[    0.762250] initcall gsensor_mir3da_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762266] calling  compass_akm8975_driver_init+0x0/0x20 @ 1
[    0.762302] initcall compass_akm8975_driver_init+0x0/0x20 returned 0 after 19 usecs
[    0.762318] calling  compass_akm8963_driver_init+0x0/0x20 @ 1
[    0.762351] initcall compass_akm8963_driver_init+0x0/0x20 returned 0 after 18 usecs
[    0.762367] calling  gyro_l3g4200d_driver_init+0x0/0x20 @ 1
[    0.762399] initcall gyro_l3g4200d_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762414] calling  gyro_l3g20d_driver_init+0x0/0x20 @ 1
[    0.762447] initcall gyro_l3g20d_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762462] calling  gyro_ewtsa_driver_init+0x0/0x20 @ 1
[    0.762494] initcall gyro_ewtsa_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762508] calling  gyro_lsm330_driver_init+0x0/0x20 @ 1
[    0.762537] initcall gyro_lsm330_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762552] calling  light_cm3217_driver_init+0x0/0x20 @ 1
[    0.762584] initcall light_cm3217_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762600] calling  light_cm3218_driver_init+0x0/0x20 @ 1
[    0.762634] initcall light_cm3218_driver_init+0x0/0x20 returned 0 after 19 usecs
[    0.762650] calling  light_stk3410_driver_init+0x0/0x20 @ 1
[    0.762683] initcall light_stk3410_driver_init+0x0/0x20 returned 0 after 17 usecs
[    0.762698] calling  proximity_stk3410_driver_init+0x0/0x20 @ 1
[    0.762730] initcall proximity_stk3410_driver_init+0x0/0x20 returned 0 after 16 usecs
[    0.762745] calling  hall_mh248_driver_init+0x0/0x20 @ 1
[    0.763021] initcall hall_mh248_driver_init+0x0/0x20 returned 0 after 257 usecs
[    0.763038] calling  sensor_init+0x0/0x8c @ 1
[    0.763069] initcall sensor_init+0x0/0x8c returned 0 after 16 usecs
[    0.763085] calling  rk805_pwrkey_driver_init+0x0/0x20 @ 1
[    0.763230] initcall rk805_pwrkey_driver_init+0x0/0x20 returned 0 after 127 usecs
[    0.763240] calling  uinput_misc_init+0x0/0x1c @ 1
[    0.763388] initcall uinput_misc_init+0x0/0x1c returned 0 after 134 usecs
[    0.763406] calling  hym8563_driver_init+0x0/0x20 @ 1
[    0.763443] initcall hym8563_driver_init+0x0/0x20 returned 0 after 21 usecs
[    0.763458] calling  i2c_dev_init+0x0/0xd8 @ 1
[    0.763468] i2c /dev entries driver
[    0.763493] initcall i2c_dev_init+0x0/0xd8 returned 0 after 19 usecs
[    0.763508] calling  rk3x_i2c_driver_init+0x0/0x20 @ 1
[    0.765185] fan53555-regulator 0-0040: FAN53555 Option[8] Rev[1] Detected!
[    0.768036] vdd_cpu: supplied by vcc5v0_sys
[    0.771922] probe of 0-0040 returned 1 after 7779 usecs
[    0.773110] rk808 0-0020: chip id: 0x8090
[    0.773146] rk808 0-0020: No cache defaults, reading back from HW
[    0.796800] rk808 0-0020: source: on=0x10, off=0x00
[    0.796819] rk808 0-0020: support dcdc3 fb mode:-22, 0
[    0.796834] rk808 0-0020: support pmic reset mode:0,0
[    0.796850] rk808 0-0020: set pwron-lp-off-time=6s
[    0.796863] rk808 0-0020: set pwron_lp_act=0
[    0.797884] probe of rk805-pinctrl returned 1 after 282 usecs
[    0.801515] probe of rk808-clkout returned 1 after 805 usecs
[    0.801712] rk808-regulator rk808-regulator: there is no dvs0 gpio
[    0.801742] rk808-regulator rk808-regulator: there is no dvs1 gpio
[    0.802144] vdd_logic: supplied by vcc3v3_sys
[    0.802762] vdd_gpu: supplied by vcc3v3_sys
[    0.803010] vcc_ddr: supplied by vcc3v3_sys
[    0.803256] vdd_npu: supplied by vcc3v3_sys
[    0.803840] vcc_1v8: supplied by vcc3v3_sys
[    0.804056] vdda0v9_image: supplied by vcc3v3_sys
[    0.804616] vdda_0v9: supplied by vcc3v3_sys
[    0.804838] vdda0v9_pmu: supplied by vcc3v3_sys
[    0.805092] vccio_acodec: supplied by vcc3v3_sys
[    0.805636] vccio_sd: supplied by vcc3v3_sys
[    0.805867] vcc3v3_pmu: supplied by vcc3v3_sys
[    0.806430] vcca_1v8: supplied by vcc3v3_sys
[    0.806657] vcca1v8_pmu: supplied by vcc3v3_sys
[    0.806866] vcca1v8_image: supplied by vcc3v3_sys
[    0.807432] vcc_3v3: supplied by vcc3v3_sys
[    0.807984] vcc3v3_sd: supplied by vcc3v3_sys
[    0.808170] probe of rk808-regulator returned 1 after 6499 usecs
[    0.808336] rk817-battery rk817-battery: Failed to find matching dt id
[    0.808351] probe_failed
[    0.808362] pinctrl_bind_failed
[    0.808385] probe of rk817-battery returned 0 after 85 usecs
[    0.808558] rk817-charger rk817-charger: Failed to find matching dt id
[    0.808566] probe_failed
[    0.808571] pinctrl_bind_failed
[    0.808592] probe of rk817-charger returned 0 after 56 usecs
[    0.811533] input: rk805 pwrkey as /devices/platform/fdd40000.i2c/i2c-0/0-0020/rk805-pwrkey/input/input0
[    0.812094] probe of rk805-pwrkey returned 1 after 3370 usecs
[    0.812518] probe of 0-0020 returned 1 after 40487 usecs
[    0.812581] probe of fdd40000.i2c returned 1 after 48947 usecs
[    0.814984] rtc-hym8563 1-0051: rtc information is valid
[    0.820256] rtc-hym8563 1-0051: rtc core: registered hym8563 as rtc0
[    0.821286] rtc-hym8563 1-0051: setting system clock to 2026-09-16 05:40:47 UTC (1789537247)
[    0.822504] probe of 1-0051 returned 1 after 9114 usecs
[    0.822563] probe of fe5a0000.i2c returned 1 after 9738 usecs
[    0.823717] at24 2-0050: 256 byte 24c02 EEPROM, writable, 1 bytes/write
[    0.823751] probe of 2-0050 returned 1 after 662 usecs
[    0.823825] probe of fe5b0000.i2c returned 1 after 1240 usecs
[    0.824329] probe of fe5e0000.i2c returned 1 after 481 usecs
[    0.824513] initcall rk3x_i2c_driver_init+0x0/0x20 returned 0 after 59553 usecs
[    0.824525] calling  dw9714_i2c_driver_init+0x0/0x20 @ 1
[    0.824577] initcall dw9714_i2c_driver_init+0x0/0x20 returned 0 after 41 usecs
[    0.824594] calling  vm149c_i2c_driver_init+0x0/0x20 @ 1
[    0.824637] initcall vm149c_i2c_driver_init+0x0/0x20 returned 0 after 26 usecs
[    0.824653] calling  sgm3784_i2c_driver_init+0x0/0x20 @ 1
[    0.824694] initcall sgm3784_i2c_driver_init+0x0/0x20 returned 0 after 25 usecs
[    0.824710] calling  rk628_csi_driver_init+0x0/0x20 @ 1
[    0.825076] initcall rk628_csi_driver_init+0x0/0x20 returned 0 after 340 usecs
[    0.825094] calling  rk_cif_plat_drv_init+0x0/0x2c @ 1
[    0.825317] iommu: Adding device fdfe0000.rkcif to group 7
[    0.825347] rkcifhw fdfe0000.rkcif: Linked as a consumer to fdfe0800.iommu
[    0.825785] rkcifhw fdfe0000.rkcif: can't request region for resource [mem 0xfdfe0000-0xfdfe7fff]
[    0.826015] rkcif rkcif_mipi_lvds: rkcif driver version: v00.01.0a
[    0.826055] rkcif rkcif_mipi_lvds: attach to cif hw node
[    0.826069] rkcif rkcif_mipi_lvds: rkcif wait line 0
[    0.826780] probe of rkcif_mipi_lvds returned 1 after 789 usecs
[    0.827287] probe of fdfe0000.rkcif returned 1 after 2045 usecs
[    0.827728] rkcif rkcif_mipi_lvds: Entity type for entity rockchip-mipi-csi2 was not initialized!
[    0.827748] rockchip-mipi-csi2: Async registered subdev
[    0.827768] rockchip-mipi-csi2: probe success, v4l2_dev:rkcif_mipi_lvds!
[    0.827798] probe of fdfb0000.mipi-csi2 returned 1 after 232 usecs
[    0.827966] initcall rk_cif_plat_drv_init+0x0/0x2c returned 0 after 2784 usecs
[    0.827984] calling  rkisp1_plat_drv_init+0x0/0x20 @ 1
[    0.828324] initcall rkisp1_plat_drv_init+0x0/0x20 returned 0 after 314 usecs
[    0.828342] calling  rkisp_hw_drv_init+0x0/0x34 @ 1
[    0.828556] iommu: Adding device fdff0000.rkisp to group 8
[    0.828587] rkisp_hw fdff0000.rkisp: Linked as a consumer to fdff1a00.iommu
[    0.828727] rkisp_hw fdff0000.rkisp: is_thunderboot: 0
[    0.828746] rkisp_hw fdff0000.rkisp: max input:0x0@0fps
[    0.828771] rkisp_hw fdff0000.rkisp: can't request region for resource [mem 0xfdff0000-0xfdffffff]
[    0.828991] probe of fdff0000.rkisp returned 1 after 489 usecs
[    0.829366] rkisp rkisp-vir0: rkisp driver version: v01.08.00
[    0.829590] rkisp rkisp-vir0: Entity type for entity rkisp-isp-subdev was not initialized!
[    0.829613] rkisp rkisp-vir0: Entity type for entity rkisp-csi-subdev was not initialized!
[    0.830755] probe of rkisp-vir0 returned 1 after 1412 usecs
[    0.830978] initcall rkisp_hw_drv_init+0x0/0x34 returned 0 after 2555 usecs
[    0.830989] calling  uvc_init+0x0/0x58 @ 1
[    0.831098] usbcore: registered new interface driver uvcvideo
[    0.831112] USB Video Class driver (1.1.1)
[    0.831127] initcall uvc_init+0x0/0x58 returned 0 after 119 usecs
[    0.831142] calling  rockchip_iodomain_driver_init+0x0/0x20 @ 1
[    0.831387] rockchip-iodomain fdc20000.syscon:io-domains: Linked as a consumer to regulator.24
[    0.831422] rockchip-iodomain fdc20000.syscon:io-domains: pmuio2(3300000 uV) supplied by vcc3v3_pmu
[    0.831489] rockchip-iodomain fdc20000.syscon:io-domains: Linked as a consumer to regulator.22
[    0.831517] rockchip-iodomain fdc20000.syscon:io-domains: vccio1(3300000 uV) supplied by vccio_acodec
[    0.831636] rockchip-iodomain fdc20000.syscon:io-domains: Linked as a consumer to regulator.23
[    0.831665] rockchip-iodomain fdc20000.syscon:io-domains: vccio3(3300000 uV) supplied by vccio_sd
[    0.831739] rockchip-iodomain fdc20000.syscon:io-domains: Linked as a consumer to regulator.18
[    0.831766] rockchip-iodomain fdc20000.syscon:io-domains: vccio4(1800000 uV) supplied by vcc_1v8
[    0.831829] rockchip-iodomain fdc20000.syscon:io-domains: Linked as a consumer to regulator.28
[    0.831858] rockchip-iodomain fdc20000.syscon:io-domains: vccio5(3300000 uV) supplied by vcc_3v3
[    0.831928] rockchip-iodomain fdc20000.syscon:io-domains: vccio6(1800000 uV) supplied by vcc_1v8
[    0.832004] rockchip-iodomain fdc20000.syscon:io-domains: vccio7(3300000 uV) supplied by vcc_3v3
[    0.832051] probe of fdc20000.syscon:io-domains returned 1 after 792 usecs
[    0.832491] initcall rockchip_iodomain_driver_init+0x0/0x20 returned 0 after 1299 usecs
[    0.832509] calling  gpio_poweroff_driver_init+0x0/0x20 @ 1
[    0.832743] initcall gpio_poweroff_driver_init+0x0/0x20 returned 0 after 211 usecs
[    0.832761] calling  syscon_reboot_mode_driver_init+0x0/0x20 @ 1
[    0.832886] probe of fdc20000.syscon:reboot-mode returned 1 after 67 usecs
[    0.833020] initcall syscon_reboot_mode_driver_init+0x0/0x20 returned 0 after 236 usecs
[    0.833037] calling  test_power_init+0x0/0x110 @ 1
[    0.833263] __power_supply_register: Expected proper parent device for 'test_ac'
[    0.833413] __power_supply_register: Expected proper parent device for 'test_battery'
[    0.833617] thermal thermal_zone2: power_allocator: sustainable_power will be estimated
[    0.833688] __power_supply_register: Expected proper parent device for 'test_usb'
[    0.833798] initcall test_power_init+0x0/0x110 returned 0 after 725 usecs
[    0.833817] calling  bq25700_driver_init+0x0/0x20 @ 1
[    0.833881] initcall bq25700_driver_init+0x0/0x20 returned 0 after 52 usecs
[    0.833898] calling  cw_bat_init+0x0/0x20 @ 1
[    0.833937] initcall cw_bat_init+0x0/0x20 returned 0 after 23 usecs
[    0.833953] calling  charger_init+0x0/0x20 @ 1
[    0.834075] initcall charger_init+0x0/0x20 returned 0 after 102 usecs
[    0.834084] calling  rockchip_thermal_driver_init+0x0/0x20 @ 1
[    0.835278] rockchip-thermal fe710000.tsadc: tsadc is probed successfully!
[    0.835353] probe of fe710000.tsadc returned 1 after 1017 usecs
[    0.835491] initcall rockchip_thermal_driver_init+0x0/0x20 returned 0 after 1354 usecs
[    0.835507] calling  dw_wdt_driver_init+0x0/0x20 @ 1
[    0.836037] watchdog: watchdog0: kernel ping (err=0, timeout=11, hw_running=1)
[    0.836047] probe of fe600000.watchdog returned 1 after 347 usecs
[    0.836146] initcall dw_wdt_driver_init+0x0/0x20 returned 0 after 611 usecs
[    0.836163] calling  dm_init+0x0/0x70 @ 1
[    0.836279] device-mapper: uevent: version 1.0.3
[    0.836484] device-mapper: ioctl: 4.39.0-ioctl (2018-04-03) initialised: dm-devel@redhat.com
[    0.836503] initcall dm_init+0x0/0x70 returned 0 after 317 usecs
[    0.836517] calling  dm_bufio_init+0x0/0x164 @ 1
[    0.836654] initcall dm_bufio_init+0x0/0x164 returned 0 after 119 usecs
[    0.836669] calling  dm_crypt_init+0x0/0x44 @ 1
[    0.836684] initcall dm_crypt_init+0x0/0x44 returned 0 after 1 usecs
[    0.836696] calling  dm_default_key_init+0x0/0x1c @ 1
[    0.836709] initcall dm_default_key_init+0x0/0x1c returned 0 after 1 usecs
[    0.836716] calling  dm_snapshot_init+0x0/0x248 @ 1
[    0.836756] initcall dm_snapshot_init+0x0/0x248 returned 0 after 30 usecs
[    0.836772] calling  dm_verity_avb_init+0x0/0x28 @ 1
[    0.836782] device-mapper: verity-avb: AVB error handler initialized with vbmeta device:
[    0.836796] initcall dm_verity_avb_init+0x0/0x28 returned 0 after 11 usecs
[    0.836808] calling  dm_verity_init+0x0/0x44 @ 1
[    0.836820] initcall dm_verity_init+0x0/0x44 returned 0 after 1 usecs
[    0.836833] calling  dm_bow_init+0x0/0x44 @ 1
[    0.836846] initcall dm_bow_init+0x0/0x44 returned 0 after 1 usecs
[    0.836858] calling  dm_user_init+0x0/0x44 @ 1
[    0.836871] initcall dm_user_init+0x0/0x44 returned 0 after 1 usecs
[    0.836883] calling  hci_uart_init+0x0/0xe0 @ 1
[    0.836894] Bluetooth: HCI UART driver ver 2.3
[    0.836906] Bluetooth: HCI UART protocol H4 registered
[    0.836918] initcall hci_uart_init+0x0/0xe0 returned 0 after 22 usecs
[    0.836931] calling  cpufreq_gov_powersave_init+0x0/0x1c @ 1
[    0.836945] initcall cpufreq_gov_powersave_init+0x0/0x1c returned 0 after 2 usecs
[    0.836953] calling  cpufreq_gov_userspace_init+0x0/0x1c @ 1
[    0.836960] initcall cpufreq_gov_userspace_init+0x0/0x1c returned 0 after 0 usecs
[    0.836967] calling  cpufreq_gov_dbs_init+0x0/0x1c @ 1
[    0.836979] initcall cpufreq_gov_dbs_init+0x0/0x1c returned 0 after 1 usecs
[    0.836991] calling  cpufreq_gov_dbs_init+0x0/0x1c @ 1
[    0.837004] initcall cpufreq_gov_dbs_init+0x0/0x1c returned 0 after 1 usecs
[    0.837016] calling  dt_cpufreq_platdrv_init+0x0/0x20 @ 1
[    0.837181] initcall dt_cpufreq_platdrv_init+0x0/0x20 returned 0 after 147 usecs
[    0.837192] calling  rockchip_cpufreq_driver_init+0x0/0x3c0 @ 1
[    0.837266] cpu cpu0: leakage=25
[    0.837311] cpu cpu0: pvtm = 86300, from nvmem
[    0.837331] cpu cpu0: pvtm-volt-sel=1
[    0.838065] cpu cpu0: Linked as a consumer to regulator.13
[    0.838112] cpu cpu0: Dropping the link to regulator.13
[    0.838725] cpu cpu0: Linked as a consumer to regulator.13
[    0.839245] cpu cpu0: avs=0
[    0.839288] energy_model: pd0: hertz/watts ratio non-monotonically decreasing: em_cap_state 2 >= em_cap_state1
[    0.839423] energy_model: Created perf domain 0-3
[    0.839462] cpu cpu0: l=0 h=95000 hyst=5000 l_limit=0 h_limit=0 h_table=0
[    0.842791] cpu cpu0: failed to find power_model node
[    0.842832] probe of cpufreq-dt returned 1 after 5345 usecs
[    0.842861] initcall rockchip_cpufreq_driver_init+0x0/0x3c0 returned 0 after 5521 usecs
[    0.842877] calling  arm_idle_init+0x0/0xc8 @ 1
[    0.843148] initcall arm_idle_init+0x0/0xc8 returned 0 after 248 usecs
[    0.843168] calling  mmc_pwrseq_simple_driver_init+0x0/0x20 @ 1
[    0.843684] probe of sdio-pwrseq returned 1 after 203 usecs
[    0.843759] initcall mmc_pwrseq_simple_driver_init+0x0/0x20 returned 0 after 565 usecs
[    0.843777] calling  mmc_pwrseq_emmc_driver_init+0x0/0x20 @ 1
[    0.844056] initcall mmc_pwrseq_emmc_driver_init+0x0/0x20 returned 0 after 256 usecs
[    0.844073] calling  mmc_blk_init+0x0/0x110 @ 1
[    0.844132] initcall mmc_blk_init+0x0/0x110 returned 0 after 42 usecs
[    0.844142] calling  sdhci_drv_init+0x0/0x2c @ 1
[    0.844151] sdhci: Secure Digital Host Controller Interface driver
[    0.844164] sdhci: Copyright(c) Pierre Ossman
[    0.844178] initcall sdhci_drv_init+0x0/0x2c returned 0 after 23 usecs
[    0.844193] calling  dw_mci_init+0x0/0x20 @ 1
[    0.844204] Synopsys Designware Multimedia Card Interface Driver
[    0.844218] initcall dw_mci_init+0x0/0x20 returned 0 after 10 usecs
[    0.844231] calling  dw_mci_pltfm_driver_init+0x0/0x20 @ 1
[    0.844475] initcall dw_mci_pltfm_driver_init+0x0/0x20 returned 0 after 223 usecs
[    0.844493] calling  dw_mci_rockchip_pltfm_driver_init+0x0/0x20 @ 1
[    0.845217] dwmmc_rockchip fe000000.dwmmc: IDMAC supports 32-bit address mode.
[    0.845263] dwmmc_rockchip fe000000.dwmmc: Using internal DMA controller.
[    0.845282] dwmmc_rockchip fe000000.dwmmc: Version ID is 270a
[    0.845336] dwmmc_rockchip fe000000.dwmmc: DW MMC controller at irq 44,32 bit host data width,256 deep fifo
[    0.845450] dwmmc_rockchip fe000000.dwmmc: allocated mmc-pwrseq
[    0.845470] mmc_host mmc3: card is non-removable.
[    0.868299] usb 1-1: new high-speed USB device number 2 using ehci-platform
[    1.016391] usb 1-1: New USB device found, idVendor=1a86, idProduct=8091, bcdDevice=13.10
[    1.016456] usb 1-1: New USB device strings: Mfr=0, Product=2, SerialNumber=0
[    1.016501] usb 1-1: Product: USB HUB
[    1.018043] hub 1-1:1.0: USB hub found
[    1.018310] hub 1-1:1.0: 4 ports detected
[    1.020435] probe of 1-1:1.0 returned 1 after 2471 usecs
[    1.020535] probe of 1-1 returned 1 after 3217 usecs
[    1.062692] mmc_host mmc3: Bus speed (slot 0) = 375000Hz (slot req 400000Hz, actual 375000HZ div = 0)
[    1.075450] probe of fe000000.dwmmc returned 1 after 230820 usecs
[    1.076002] dwmmc_rockchip fe2b0000.dwmmc: IDMAC supports 32-bit address mode.
[    1.076075] dwmmc_rockchip fe2b0000.dwmmc: Using internal DMA controller.
[    1.076100] dwmmc_rockchip fe2b0000.dwmmc: Version ID is 270a
[    1.076179] dwmmc_rockchip fe2b0000.dwmmc: DW MMC controller at irq 46,32 bit host data width,256 deep fifo
[    1.076358] dwmmc_rockchip fe2b0000.dwmmc: Linked as a consumer to regulator.29
[    1.076444] dwmmc_rockchip fe2b0000.dwmmc: Linked as a consumer to regulator.23
[    1.089467] mmc_host mmc0: Bus speed (slot 0) = 375000Hz (slot req 400000Hz, actual 375000HZ div = 0)
[    1.092006] mmc_host mmc3: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
[    1.093457] mmc3: new high speed SDIO card at address 0001
[    1.093685] probe_failed
[    1.093720] pinctrl_bind_failed
[    1.093758] probe of mmc3:0001 returned 0 after 132 usecs
[    1.101787] probe of fe2b0000.dwmmc returned 1 after 26290 usecs
[    1.102485] dwmmc_rockchip fe2c0000.dwmmc: IDMAC supports 32-bit address mode.
[    1.102600] dwmmc_rockchip fe2c0000.dwmmc: Using internal DMA controller.
[    1.102641] dwmmc_rockchip fe2c0000.dwmmc: Version ID is 270a
[    1.102747] dwmmc_rockchip fe2c0000.dwmmc: DW MMC controller at irq 47,32 bit host data width,256 deep fifo
[    1.103028] mmc_host mmc1: card is non-removable.
[    1.116505] mmc_host mmc1: Bus speed (slot 0) = 375000Hz (slot req 400000Hz, actual 375000HZ div = 0)
[    1.128541] probe of fe2c0000.dwmmc returned 1 after 26696 usecs
[    1.128875] initcall dw_mci_rockchip_pltfm_driver_init+0x0/0x20 returned 0 after 277684 usecs
[    1.128920] calling  sdhci_pltfm_drv_init+0x0/0x20 @ 1
[    1.128953] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.128988] initcall sdhci_pltfm_drv_init+0x0/0x20 returned 0 after 28 usecs
[    1.129017] calling  sdhci_arasan_driver_init+0x0/0x20 @ 1
[    1.129880] initcall sdhci_arasan_driver_init+0x0/0x20 returned 0 after 806 usecs
[    1.129924] calling  sdhci_dwcmshc_driver_init+0x0/0x20 @ 1
[    1.131316] mmc2: Unknown controller version (5). You may experience problems.
[    1.155032] mmc_host mmc1: Bus speed (slot 0) = 148500000Hz (slot req 150000000Hz, actual 148500000HZ div = 0)
[    1.159617] dwmmc_rockchip fe2c0000.dwmmc: Successfully tuned phase to 135
[    1.160446] mmc1: new ultra high speed SDR104 SDIO card at address 390b
[    1.160588] probe_failed
[    1.160604] pinctrl_bind_failed
[    1.160628] probe of mmc1:390b returned 0 after 81 usecs
[    1.163213] mmc2: SDHCI controller on fe310000.sdhci [fe310000.sdhci] using ADMA
[    1.163298] probe of fe310000.sdhci returned 1 after 32849 usecs
[    1.163469] initcall sdhci_dwcmshc_driver_init+0x0/0x20 returned 0 after 32735 usecs
[    1.163489] calling  gpio_led_driver_init+0x0/0x20 @ 1
[    1.226158] mmc2: new HS200 MMC card at address 0001
[    1.228567] mmcblk2: mmc2:0001 AT3SFB 29.1 GiB
[    1.229847] mmcblk2boot0: mmc2:0001 AT3SFB partition 1 4.00 MiB
[    1.231106] mmcblk2boot1: mmc2:0001 AT3SFB partition 2 4.00 MiB
[    1.231450] mmcblk2rpmb: mmc2:0001 AT3SFB partition 3 4.00 MiB, chardev (235:0)
[    1.234568]  mmcblk2: p1 p2 p3 p4 p5 p6 p7 p8 p9 p10 p11 p12 p13 p14
[    1.237988] probe of mmc2:0001 returned 1 after 11434 usecs
[    1.375321] probe of leds returned 1 after 211528 usecs
[    1.375568] initcall gpio_led_driver_init+0x0/0x20 returned 0 after 207068 usecs
[    1.375634] calling  rgb13h_led_driver_init+0x0/0x20 @ 1
[    1.376420] initcall rgb13h_led_driver_init+0x0/0x20 returned 0 after 714 usecs
[    1.376479] calling  timer_led_trigger_init+0x0/0x1c @ 1
[    1.376731] initcall timer_led_trigger_init+0x0/0x1c returned 0 after 193 usecs
[    1.376790] calling  heartbeat_trig_init+0x0/0x50 @ 1
[    1.376854] initcall heartbeat_trig_init+0x0/0x50 returned 0 after 14 usecs
[    1.376898] calling  bl_led_trigger_init+0x0/0x1c @ 1
[    1.376932] initcall bl_led_trigger_init+0x0/0x1c returned 0 after 5 usecs
[    1.376978] calling  defon_led_trigger_init+0x0/0x1c @ 1
[    1.377027] initcall defon_led_trigger_init+0x0/0x1c returned 0 after 6 usecs
[    1.377072] calling  scmi_power_domain_driver_init+0x0/0x28 @ 1
[    1.377263] initcall scmi_power_domain_driver_init+0x0/0x28 returned 0 after 135 usecs
[    1.377318] calling  crypto_driver_init+0x0/0x20 @ 1
[    1.378599] initcall crypto_driver_init+0x0/0x20 returned 0 after 1197 usecs
[    1.378636] calling  init_cryptodev+0x0/0xa4 @ 1
[    1.379817] cryptodev: driver 1.12 loaded.
[    1.379891] initcall init_cryptodev+0x0/0xa4 returned 0 after 1166 usecs
[    1.379943] calling  hid_init+0x0/0x7c @ 1
[    1.379980] hid: hid_debug is now used solely for parser and driver debugging.
[    1.379980] debugfs is now used for inspecting the device (report descriptor, reports)
[    1.380131] hidraw: raw HID events driver (C) Jiri Kosina
[    1.380229] initcall hid_init+0x0/0x7c returned 0 after 231 usecs
[    1.380263] calling  uhid_misc_init+0x0/0x1c @ 1
[    1.380741] initcall uhid_misc_init+0x0/0x1c returned 0 after 430 usecs
[    1.380798] calling  hid_generic_init+0x0/0x28 @ 1
[    1.380975] initcall hid_generic_init+0x0/0x28 returned 0 after 137 usecs
[    1.381035] calling  a4_driver_init+0x0/0x28 @ 1
[    1.381190] initcall a4_driver_init+0x0/0x28 returned 0 after 100 usecs
[    1.381245] calling  alps_driver_init+0x0/0x28 @ 1
[    1.381392] initcall alps_driver_init+0x0/0x28 returned 0 after 94 usecs
[    1.381447] calling  ax_driver_init+0x0/0x28 @ 1
[    1.381728] initcall ax_driver_init+0x0/0x28 returned 0 after 221 usecs
[    1.381788] calling  apple_driver_init+0x0/0x28 @ 1
[    1.381987] initcall apple_driver_init+0x0/0x28 returned 0 after 140 usecs
[    1.382045] calling  appleir_driver_init+0x0/0x28 @ 1
[    1.382200] initcall appleir_driver_init+0x0/0x28 returned 0 after 99 usecs
[    1.382234] calling  aureal_driver_init+0x0/0x28 @ 1
[    1.382391] initcall aureal_driver_init+0x0/0x28 returned 0 after 100 usecs
[    1.382446] calling  belkin_driver_init+0x0/0x28 @ 1
[    1.382581] initcall belkin_driver_init+0x0/0x28 returned 0 after 97 usecs
[    1.382638] calling  ch_driver_init+0x0/0x28 @ 1
[    1.382790] initcall ch_driver_init+0x0/0x28 returned 0 after 98 usecs
[    1.382847] calling  ch_driver_init+0x0/0x28 @ 1
[    1.383010] initcall ch_driver_init+0x0/0x28 returned 0 after 110 usecs
[    1.383044] calling  cp_driver_init+0x0/0x28 @ 1
[    1.383157] initcall cp_driver_init+0x0/0x28 returned 0 after 69 usecs
[    1.383173] calling  dr_driver_init+0x0/0x28 @ 1
[    1.383219] initcall dr_driver_init+0x0/0x28 returned 0 after 30 usecs
[    1.383236] calling  ems_driver_init+0x0/0x28 @ 1
[    1.383283] initcall ems_driver_init+0x0/0x28 returned 0 after 30 usecs
[    1.383301] calling  elecom_driver_init+0x0/0x28 @ 1
[    1.383350] initcall elecom_driver_init+0x0/0x28 returned 0 after 30 usecs
[    1.383367] calling  ez_driver_init+0x0/0x28 @ 1
[    1.383414] initcall ez_driver_init+0x0/0x28 returned 0 after 30 usecs
[    1.383431] calling  gyration_driver_init+0x0/0x28 @ 1
[    1.383484] initcall gyration_driver_init+0x0/0x28 returned 0 after 34 usecs
[    1.383494] calling  holtek_kbd_driver_init+0x0/0x28 @ 1
[    1.383535] initcall holtek_kbd_driver_init+0x0/0x28 returned 0 after 30 usecs
[    1.383554] calling  holtek_mouse_driver_init+0x0/0x28 @ 1
[    1.383604] initcall holtek_mouse_driver_init+0x0/0x28 returned 0 after 31 usecs
[    1.383620] calling  holtek_driver_init+0x0/0x28 @ 1
[    1.383669] initcall holtek_driver_init+0x0/0x28 returned 0 after 31 usecs
[    1.383685] calling  icade_driver_init+0x0/0x28 @ 1
[    1.383734] initcall icade_driver_init+0x0/0x28 returned 0 after 31 usecs
[    1.383744] calling  ks_driver_init+0x0/0x28 @ 1
[    1.383794] initcall ks_driver_init+0x0/0x28 returned 0 after 37 usecs
[    1.383813] calling  keytouch_driver_init+0x0/0x28 @ 1
[    1.383866] initcall keytouch_driver_init+0x0/0x28 returned 0 after 35 usecs
[    1.383884] calling  kye_driver_init+0x0/0x28 @ 1
[    1.383933] initcall kye_driver_init+0x0/0x28 returned 0 after 31 usecs
[    1.383950] calling  ts_driver_init+0x0/0x28 @ 1
[    1.384001] initcall ts_driver_init+0x0/0x28 returned 0 after 34 usecs
[    1.384019] calling  lenovo_driver_init+0x0/0x28 @ 1
[    1.384069] initcall lenovo_driver_init+0x0/0x28 returned 0 after 33 usecs
[    1.384085] calling  lg_driver_init+0x0/0x28 @ 1
[    1.384142] initcall lg_driver_init+0x0/0x28 returned 0 after 40 usecs
[    1.384159] calling  logi_djreceiver_driver_init+0x0/0x28 @ 1
[    1.384212] initcall logi_djreceiver_driver_init+0x0/0x28 returned 0 after 36 usecs
[    1.384223] calling  hidpp_driver_init+0x0/0x28 @ 1
[    1.384284] initcall hidpp_driver_init+0x0/0x28 returned 0 after 41 usecs
[    1.384302] calling  magicmouse_driver_init+0x0/0x28 @ 1
[    1.384360] initcall magicmouse_driver_init+0x0/0x28 returned 0 after 39 usecs
[    1.384378] calling  ms_driver_init+0x0/0x28 @ 1
[    1.384429] initcall ms_driver_init+0x0/0x28 returned 0 after 33 usecs
[    1.384446] calling  mr_driver_init+0x0/0x28 @ 1
[    1.384492] initcall mr_driver_init+0x0/0x28 returned 0 after 33 usecs
[    1.384510] calling  mt_driver_init+0x0/0x28 @ 1
[    1.384565] initcall mt_driver_init+0x0/0x28 returned 0 after 37 usecs
[    1.384583] calling  nintendo_hid_driver_init+0x0/0x28 @ 1
[    1.384635] initcall nintendo_hid_driver_init+0x0/0x28 returned 0 after 34 usecs
[    1.384652] calling  ntrig_driver_init+0x0/0x28 @ 1
[    1.384712] initcall ntrig_driver_init+0x0/0x28 returned 0 after 42 usecs
[    1.384731] calling  ortek_driver_init+0x0/0x28 @ 1
[    1.384783] initcall ortek_driver_init+0x0/0x28 returned 0 after 34 usecs
[    1.384801] calling  pk_driver_init+0x0/0x28 @ 1
[    1.384860] initcall pk_driver_init+0x0/0x28 returned 0 after 42 usecs
[    1.384877] calling  pl_driver_init+0x0/0x28 @ 1
[    1.384962] initcall pl_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.384980] calling  pl_driver_init+0x0/0x28 @ 1
[    1.385033] initcall pl_driver_init+0x0/0x28 returned 0 after 36 usecs
[    1.385051] calling  picolcd_driver_init+0x0/0x28 @ 1
[    1.385106] initcall picolcd_driver_init+0x0/0x28 returned 0 after 36 usecs
[    1.385123] calling  px_driver_init+0x0/0x28 @ 1
[    1.385176] initcall px_driver_init+0x0/0x28 returned 0 after 36 usecs
[    1.385189] calling  roccat_init+0x0/0xd8 @ 1
[    1.385210] initcall roccat_init+0x0/0xd8 returned 0 after 5 usecs
[    1.385226] calling  arvo_init+0x0/0x7c @ 1
[    1.385292] initcall arvo_init+0x0/0x7c returned 0 after 49 usecs
[    1.385309] calling  isku_init+0x0/0x7c @ 1
[    1.385373] initcall isku_init+0x0/0x7c returned 0 after 46 usecs
[    1.385391] calling  kone_init+0x0/0x7c @ 1
[    1.385460] initcall kone_init+0x0/0x7c returned 0 after 50 usecs
[    1.385478] calling  koneplus_init+0x0/0x7c @ 1
[    1.385548] initcall koneplus_init+0x0/0x7c returned 0 after 52 usecs
[    1.385566] calling  konepure_init+0x0/0x7c @ 1
[    1.385632] initcall konepure_init+0x0/0x7c returned 0 after 47 usecs
[    1.385649] calling  kovaplus_init+0x0/0x7c @ 1
[    1.385706] initcall kovaplus_init+0x0/0x7c returned 0 after 45 usecs
[    1.385724] calling  lua_driver_init+0x0/0x28 @ 1
[    1.385785] initcall lua_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.385802] calling  pyra_init+0x0/0x7c @ 1
[    1.385870] initcall pyra_init+0x0/0x7c returned 0 after 50 usecs
[    1.385888] calling  ryos_init+0x0/0x7c @ 1
[    1.385948] initcall ryos_init+0x0/0x7c returned 0 after 48 usecs
[    1.385966] calling  savu_init+0x0/0x7c @ 1
[    1.386032] initcall savu_init+0x0/0x7c returned 0 after 48 usecs
[    1.386051] calling  saitek_driver_init+0x0/0x28 @ 1
[    1.386107] initcall saitek_driver_init+0x0/0x28 returned 0 after 38 usecs
[    1.386125] calling  samsung_driver_init+0x0/0x28 @ 1
[    1.386176] initcall samsung_driver_init+0x0/0x28 returned 0 after 38 usecs
[    1.386193] calling  sjoy_driver_init+0x0/0x28 @ 1
[    1.386254] initcall sjoy_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.386272] calling  sony_init+0x0/0x54 @ 1
[    1.386285] drivers/hid/hid-sony.c: Sony:sony_init
[    1.386341] initcall sony_init+0x0/0x54 returned 0 after 51 usecs
[    1.386360] calling  speedlink_driver_init+0x0/0x28 @ 1
[    1.386412] initcall speedlink_driver_init+0x0/0x28 returned 0 after 40 usecs
[    1.386430] calling  steam_controller_driver_init+0x0/0x28 @ 1
[    1.386495] initcall steam_controller_driver_init+0x0/0x28 returned 0 after 47 usecs
[    1.386513] calling  steelseries_srws1_driver_init+0x0/0x28 @ 1
[    1.386572] initcall steelseries_srws1_driver_init+0x0/0x28 returned 0 after 40 usecs
[    1.386588] calling  sp_driver_init+0x0/0x28 @ 1
[    1.386643] initcall sp_driver_init+0x0/0x28 returned 0 after 41 usecs
[    1.386661] calling  ga_driver_init+0x0/0x28 @ 1
[    1.386723] initcall ga_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.386740] calling  tm_driver_init+0x0/0x28 @ 1
[    1.386801] initcall tm_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.386820] calling  tivo_driver_init+0x0/0x28 @ 1
[    1.386880] initcall tivo_driver_init+0x0/0x28 returned 0 after 42 usecs
[    1.386898] calling  ts_driver_init+0x0/0x28 @ 1
[    1.386959] initcall ts_driver_init+0x0/0x28 returned 0 after 45 usecs
[    1.386977] calling  twinhan_driver_init+0x0/0x28 @ 1
[    1.387037] initcall twinhan_driver_init+0x0/0x28 returned 0 after 41 usecs
[    1.387056] calling  uclogic_driver_init+0x0/0x28 @ 1
[    1.387117] initcall uclogic_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.387135] calling  hidled_driver_init+0x0/0x28 @ 1
[    1.387205] initcall hidled_driver_init+0x0/0x28 returned 0 after 52 usecs
[    1.387224] calling  zp_driver_init+0x0/0x28 @ 1
[    1.387283] initcall zp_driver_init+0x0/0x28 returned 0 after 42 usecs
[    1.387301] calling  zc_driver_init+0x0/0x28 @ 1
[    1.387358] initcall zc_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.387376] calling  wacom_driver_init+0x0/0x28 @ 1
[    1.387437] initcall wacom_driver_init+0x0/0x28 returned 0 after 43 usecs
[    1.387456] calling  waltop_driver_init+0x0/0x28 @ 1
[    1.387521] initcall waltop_driver_init+0x0/0x28 returned 0 after 47 usecs
[    1.387540] calling  wiimote_hid_driver_init+0x0/0x28 @ 1
[    1.387596] initcall wiimote_hid_driver_init+0x0/0x28 returned 0 after 42 usecs
[    1.387614] calling  hid_init+0x0/0x70 @ 1
[    1.387694] usbcore: registered new interface driver usbhid
[    1.387707] usbhid: USB HID core driver
[    1.387724] initcall hid_init+0x0/0x70 returned 0 after 92 usecs
[    1.387739] calling  i2c_hid_driver_init+0x0/0x20 @ 1
[    1.388018] drivers/hid/i2c-hid/i2c-hid-core.c: HID probe called for i2c 0x2c
[    1.388041] drivers/hid/i2c-hid/i2c-hid-core.c: tp power enable gpio
[    1.438110] i2c_hid 5-002c: 5-002c supply vdd not found, using dummy regulator
[    1.438178] i2c_hid 5-002c: Linked as a consumer to regulator.0
[    1.438203] i2c_hid 5-002c: 5-002c supply vddl not found, using dummy regulator
[    1.553200] probe_failed
[    1.553240] pinctrl_bind_failed
[    1.553268] probe of 0018:2575:8730.0001 returned 0 after 162 usecs
[    1.581513] input: hid-over-i2c 2575:8730 as /devices/platform/fe5e0000.i2c/i2c-5/5-002c/0018:2575:8730.0001/input/input1
[    1.582768] hid-multitouch 0018:2575:8730.0001: input,hidraw0: I2C HID v1.00 Device [hid-over-i2c 2575:8730] on 5-002c
[    1.584307] probe of 0018:2575:8730.0001 returned 1 after 30988 usecs
[    1.584451] probe of 5-002c returned 1 after 196646 usecs
[    1.584587] initcall i2c_hid_driver_init+0x0/0x20 returned 0 after 192195 usecs
[    1.584657] calling  ion_system_contig_heap_create+0x0/0x68 @ 1
[    1.584706] ion_device_add_heap: ion_system_contig_heap id=0 type=1
[    1.584756] initcall ion_system_contig_heap_create+0x0/0x68 returned 0 after 45 usecs
[    1.584785] calling  ion_system_heap_create+0x0/0x260 @ 1
[    1.584833] orders[0] = 6
[    1.584868] orders[1] = 4
[    1.584968] orders[2] = 0
[    1.585859] ion_device_add_heap: ion_system_heap id=1 type=0
[    1.585912] initcall ion_system_heap_create+0x0/0x260 returned 0 after 1037 usecs
[    1.585971] calling  ion_add_cma_heaps+0x0/0x24 @ 1
[    1.586018] ion_device_add_heap: cma id=2 type=4
[    1.586068] initcall ion_add_cma_heaps+0x0/0x24 returned 0 after 45 usecs
[    1.586117] calling  ashmem_init+0x0/0x10c @ 1
[    1.586953] ashmem: initialized
[    1.587001] initcall ashmem_init+0x0/0x10c returned 0 after 825 usecs
[    1.587062] calling  rockchip_busfreq_driver_init+0x0/0x20 @ 1
[    1.587850] rockchip,bus bus-npu: Linked as a consumer to regulator.14
[    1.587928] rockchip,bus bus-npu: Failed to get leakage
[    1.588056] rockchip,bus bus-npu: pvtm = 86300, from nvmem
[    1.588101] rockchip,bus bus-npu: pvtm-volt-sel=1
[    1.588958] rockchip,bus bus-npu: avs=0
[    1.589902] probe of bus-npu returned 1 after 2339 usecs
[    1.590313] initcall rockchip_busfreq_driver_init+0x0/0x20 returned 0 after 3133 usecs
[    1.590333] calling  rockchip_dmcfreq_driver_init+0x0/0x20 @ 1
[    1.590673] probe_failed
[    1.590690] pinctrl_bind_failed
[    1.590717] probe of dmc returned 0 after 83 usecs
[    1.590883] initcall rockchip_dmcfreq_driver_init+0x0/0x20 returned 0 after 521 usecs
[    1.590900] calling  rockchip_dmcdbg_driver_init+0x0/0x20 @ 1
[    1.591144] initcall rockchip_dmcdbg_driver_init+0x0/0x20 returned 0 after 221 usecs
[    1.591160] calling  rockchip_dfi_driver_init+0x0/0x20 @ 1
[    1.591520] probe of fe230000.dfi returned 1 after 160 usecs
[    1.591691] initcall rockchip_dfi_driver_init+0x0/0x20 returned 0 after 502 usecs
[    1.591710] calling  rockchip_nocp_driver_init+0x0/0x20 @ 1
[    1.591956] probe of fe102000.nocp-cpu returned 1 after 101 usecs
[    1.592063] probe of fe102400.nocp-gpu-vpu-rga-venc returned 1 after 84 usecs
[    1.592164] probe of fe102800.nocp-vdec returned 1 after 86 usecs
[    1.592275] probe of fe102c00.nocp-vi-usb-peri-pipe returned 1 after 89 usecs
[    1.592378] probe of fe103000.nocp-vo returned 1 after 81 usecs
[    1.592548] initcall rockchip_nocp_driver_init+0x0/0x20 returned 0 after 802 usecs
[    1.592568] calling  extcon_class_init+0x0/0x58 @ 1
[    1.592584] initcall extcon_class_init+0x0/0x58 returned 0 after 0 usecs
[    1.592599] calling  rockchip_saradc_driver_init+0x0/0x20 @ 1
[    1.593019] rockchip-saradc fe720000.saradc: Linked as a consumer to regulator.25
[    1.593407] probe of fe720000.saradc returned 1 after 586 usecs
[    1.593522] initcall rockchip_saradc_driver_init+0x0/0x20 returned 0 after 884 usecs
[    1.593541] calling  binder_init+0x0/0x13c @ 1
[    1.593620] initcall binder_init+0x0/0x13c returned 0 after 62 usecs
[    1.593638] calling  rk628_efuse_driver_init+0x0/0x20 @ 1
[    1.593926] initcall rk628_efuse_driver_init+0x0/0x20 returned 0 after 264 usecs
[    1.593944] calling  optee_driver_init+0x0/0x5a8 @ 1
[    1.593970] optee: probing for conduit method from DT.
[    1.593991] optee: revision 3.13 (b5340fd6)
[    1.594406] optee: initialized driver
[    1.594440] initcall optee_driver_init+0x0/0x5a8 returned 0 after 468 usecs
[    1.594450] calling  rknand_driver_init+0x0/0x40 @ 1
[    1.594456] rknandbase v1.2 2021-01-07
[    1.595015] rknand fe330000.nandc: rknand_probe clk rate = 148500000
[    1.595067] probe of fe330000.nandc returned 1 after 420 usecs
[    1.808309] phy phy-fe8a0000.usb2-phy.0: charger = USB_CDP_CHARGER
[    2.393620] ftl_init fffffffe
[    2.393633] rk_ftl_init fail
[    2.393648] initcall rknand_driver_init+0x0/0x40 returned -1 after 780453 usecs
[    2.393656] calling  alsa_hwdep_init+0x0/0x38 @ 1
[    2.393675] initcall alsa_hwdep_init+0x0/0x38 returned 0 after 11 usecs
[    2.393683] calling  alsa_timer_init+0x0/0x1d8 @ 1
[    2.393898] initcall alsa_timer_init+0x0/0x1d8 returned 0 after 199 usecs
[    2.393914] calling  alsa_pcm_init+0x0/0x80 @ 1
[    2.393927] initcall alsa_pcm_init+0x0/0x80 returned 0 after 3 usecs
[    2.393934] calling  alsa_rawmidi_init+0x0/0x34 @ 1
[    2.393941] initcall alsa_rawmidi_init+0x0/0x34 returned 0 after 0 usecs
[    2.393952] calling  usb_audio_driver_init+0x0/0x28 @ 1
[    2.394058] usbcore: registered new interface driver snd-usb-audio
[    2.394072] initcall usb_audio_driver_init+0x0/0x28 returned 0 after 104 usecs
[    2.394083] calling  snd_soc_init+0x0/0xcc @ 1
[    2.394469] probe of snd-soc-dummy returned 1 after 58 usecs
[    2.394620] initcall snd_soc_init+0x0/0xcc returned 0 after 512 usecs
[    2.394628] calling  bt_sco_driver_init+0x0/0x20 @ 1
[    2.394882] initcall bt_sco_driver_init+0x0/0x20 returned 0 after 239 usecs
[    2.394911] calling  cx2072x_i2c_driver_init+0x0/0x20 @ 1
[    2.395032] initcall cx2072x_i2c_driver_init+0x0/0x20 returned 0 after 108 usecs
[    2.395047] calling  rockchip_dummy_codec_driver_init+0x0/0x20 @ 1
[    2.395293] initcall rockchip_dummy_codec_driver_init+0x0/0x20 returned 0 after 227 usecs
[    2.395306] calling  es7210_i2c_driver_init+0x0/0x20 @ 1
[    2.395356] initcall es7210_i2c_driver_init+0x0/0x20 returned 0 after 37 usecs
[    2.395368] calling  es7243e_modinit+0x0/0x48 @ 1
[    2.395406] initcall es7243e_modinit+0x0/0x48 returned 0 after 25 usecs
[    2.395419] calling  es8311_i2c_driver_init+0x0/0x20 @ 1
[    2.395452] initcall es8311_i2c_driver_init+0x0/0x20 returned 0 after 20 usecs
[    2.395464] calling  es8316_i2c_driver_init+0x0/0x20 @ 1
[    2.395497] initcall es8316_i2c_driver_init+0x0/0x20 returned 0 after 20 usecs
[    2.395511] calling  es8396_i2c_driver_init+0x0/0x20 @ 1
[    2.395541] initcall es8396_i2c_driver_init+0x0/0x20 returned 0 after 18 usecs
[    2.395553] calling  hdmi_codec_driver_init+0x0/0x20 @ 1
[    2.395664] initcall hdmi_codec_driver_init+0x0/0x20 returned 0 after 96 usecs
[    2.395677] calling  rk3328_codec_driver_init+0x0/0x20 @ 1
[    2.395880] initcall rk3328_codec_driver_init+0x0/0x20 returned 0 after 187 usecs
[    2.395893] calling  rk817_codec_driver_init+0x0/0x20 @ 1
[    2.396164] rk817-codec rk817-codec: DMA mask not set
[    2.397003] probe of rk817-codec returned 1 after 928 usecs
[    2.397040] initcall rk817_codec_driver_init+0x0/0x20 returned 0 after 1107 usecs
[    2.397054] calling  rk_codec_digital_driver_init+0x0/0x20 @ 1
[    2.397334] initcall rk_codec_digital_driver_init+0x0/0x20 returned 0 after 262 usecs
[    2.397348] calling  rt5640_i2c_driver_init+0x0/0x20 @ 1
[    2.397395] initcall rt5640_i2c_driver_init+0x0/0x20 returned 0 after 35 usecs
[    2.397408] calling  rt5651_i2c_driver_init+0x0/0x20 @ 1
[    2.397443] initcall rt5651_i2c_driver_init+0x0/0x20 returned 0 after 22 usecs
[    2.397450] calling  spdif_dir_driver_init+0x0/0x20 @ 1
[    2.397635] initcall spdif_dir_driver_init+0x0/0x20 returned 0 after 174 usecs
[    2.397648] calling  spdif_dit_driver_init+0x0/0x20 @ 1
[    2.397840] probe of spdif-out returned 1 after 42 usecs
[    2.397884] initcall spdif_dit_driver_init+0x0/0x20 returned 0 after 218 usecs
[    2.397897] calling  asoc_simple_card_init+0x0/0x20 @ 1
[    2.398088] probe_failed
[    2.398099] pinctrl_bind_failed
[    2.398119] probe of rk809-sound returned 0 after 80 usecs
[    2.398162] probe_failed
[    2.398173] pinctrl_bind_failed
[    2.398187] probe of spdif-sound returned 0 after 53 usecs
[    2.398271] initcall asoc_simple_card_init+0x0/0x20 returned 0 after 353 usecs
[    2.398284] calling  rockchip_i2s_driver_init+0x0/0x20 @ 1
[    2.398566] initcall rockchip_i2s_driver_init+0x0/0x20 returned 0 after 263 usecs
[    2.398579] calling  rockchip_i2s_tdm_driver_init+0x0/0x20 @ 1
[    2.398923] probe of fe400000.i2s returned 1 after 210 usecs
[    2.399178] probe of fe410000.i2s returned 1 after 238 usecs
[    2.399265] initcall rockchip_i2s_tdm_driver_init+0x0/0x20 returned 0 after 656 usecs
[    2.399279] calling  rockchip_pdm_driver_init+0x0/0x20 @ 1
[    2.399520] initcall rockchip_pdm_driver_init+0x0/0x20 returned 0 after 223 usecs
[    2.399533] calling  rk_spdif_driver_init+0x0/0x20 @ 1
[    2.399852] rockchip-pinctrl pinctrl: pin gpio3-21 already requested by fe6b0000.serial; cannot claim for fe460000.spdif
[    2.399865] rockchip-pinctrl pinctrl: pin-117 (fe460000.spdif) status -22
[    2.399876] rockchip-pinctrl pinctrl: could not request pin 117 (gpio3-21) from group spdifm1-tx  on device rockchip-pinctrl
[    2.399885] rockchip-spdif fe460000.spdif: Error applying setting, reverse things back
[    2.399900] really_probe: pinctrl_bind_pins(fe460000.spdif) failed
[    2.399909] pinctrl_bind_failed
[    2.399921] rockchip-spdif: probe of fe460000.spdif failed with error -22
[    2.399929] probe of fe460000.spdif returned 0 after 144 usecs
[    2.400049] initcall rk_spdif_driver_init+0x0/0x20 returned 0 after 492 usecs
[    2.400062] calling  rockchip_sound_driver_init+0x0/0x20 @ 1
[    2.400207] initcall rockchip_sound_driver_init+0x0/0x20 returned 0 after 129 usecs
[    2.400220] calling  rockchip_multicodecs_driver_init+0x0/0x20 @ 1
[    2.400351] initcall rockchip_multicodecs_driver_init+0x0/0x20 returned 0 after 117 usecs
[    2.400364] calling  rockchip_sound_driver_init+0x0/0x20 @ 1
[    2.400503] initcall rockchip_sound_driver_init+0x0/0x20 returned 0 after 123 usecs
[    2.400511] calling  sock_diag_init+0x0/0x48 @ 1
[    2.400563] initcall sock_diag_init+0x0/0x48 returned 0 after 38 usecs
[    2.400576] calling  llc_init+0x0/0x2c @ 1
[    2.400588] initcall llc_init+0x0/0x2c returned 0 after 1 usecs
[    2.400598] calling  snap_init+0x0/0x44 @ 1
[    2.400610] initcall snap_init+0x0/0x44 returned 0 after 1 usecs
[    2.400620] calling  blackhole_init+0x0/0x1c @ 1
[    2.400633] initcall blackhole_init+0x0/0x1c returned 0 after 2 usecs
[    2.400643] calling  htb_module_init+0x0/0x1c @ 1
[    2.400654] initcall htb_module_init+0x0/0x1c returned 0 after 1 usecs
[    2.400663] calling  ingress_module_init+0x0/0x50 @ 1
[    2.400675] initcall ingress_module_init+0x0/0x50 returned 0 after 1 usecs
[    2.400685] calling  prio_module_init+0x0/0x1c @ 1
[    2.400696] initcall prio_module_init+0x0/0x1c returned 0 after 0 usecs
[    2.400706] calling  netem_module_init+0x0/0x28 @ 1
[    2.400714] netem: version 1.3
[    2.400725] initcall netem_module_init+0x0/0x28 returned 0 after 8 usecs
[    2.400731] calling  init_u32+0x0/0x84 @ 1
[    2.400736] u32 classifier
[    2.400740]     Actions configured
[    2.400753] initcall init_u32+0x0/0x84 returned 0 after 14 usecs
[    2.400763] calling  init_fw+0x0/0x1c @ 1
[    2.400773] initcall init_fw+0x0/0x1c returned 0 after 0 usecs
[    2.400783] calling  cls_flow_init+0x0/0x1c @ 1
[    2.400793] initcall cls_flow_init+0x0/0x1c returned 0 after 0 usecs
[    2.400803] calling  cls_bpf_init_mod+0x0/0x1c @ 1
[    2.400813] initcall cls_bpf_init_mod+0x0/0x1c returned 0 after 0 usecs
[    2.400823] calling  init_em_cmp+0x0/0x1c @ 1
[    2.400833] initcall init_em_cmp+0x0/0x1c returned 0 after 1 usecs
[    2.400843] calling  init_em_nbyte+0x0/0x1c @ 1
[    2.400853] initcall init_em_nbyte+0x0/0x1c returned 0 after 0 usecs
[    2.400862] calling  init_em_u32+0x0/0x1c @ 1
[    2.400873] initcall init_em_u32+0x0/0x1c returned 0 after 0 usecs
[    2.400883] calling  init_em_meta+0x0/0x1c @ 1
[    2.400893] initcall init_em_meta+0x0/0x1c returned 0 after 0 usecs
[    2.400902] calling  init_em_text+0x0/0x1c @ 1
[    2.400913] initcall init_em_text+0x0/0x1c returned 0 after 0 usecs
[    2.400922] calling  nfnetlink_init+0x0/0x64 @ 1
[    2.400941] initcall nfnetlink_init+0x0/0x64 returned 0 after 7 usecs
[    2.400953] calling  nfnetlink_queue_init+0x0/0xb8 @ 1
[    2.400976] initcall nfnetlink_queue_init+0x0/0xb8 returned 0 after 14 usecs
[    2.400988] calling  nfnetlink_log_init+0x0/0xbc @ 1
[    2.401004] initcall nfnetlink_log_init+0x0/0xbc returned 0 after 5 usecs
[    2.401016] calling  nf_conntrack_standalone_init+0x0/0xa4 @ 1
[    2.401242] initcall nf_conntrack_standalone_init+0x0/0xa4 returned 0 after 208 usecs
[    2.401256] calling  nf_ct_proto_gre_init+0x0/0x5c @ 1
[    2.401271] initcall nf_ct_proto_gre_init+0x0/0x5c returned 0 after 3 usecs
[    2.401282] calling  ctnetlink_init+0x0/0xa4 @ 1
[    2.401295] initcall ctnetlink_init+0x0/0xa4 returned 0 after 2 usecs
[    2.401305] calling  nf_conntrack_amanda_init+0x0/0xcc @ 1
[    2.401325] initcall nf_conntrack_amanda_init+0x0/0xcc returned 0 after 9 usecs
[    2.401336] calling  nf_conntrack_ftp_init+0x0/0x178 @ 1
[    2.401356] initcall nf_conntrack_ftp_init+0x0/0x178 returned 0 after 8 usecs
[    2.401367] calling  nf_conntrack_h323_init+0x0/0x7c @ 1
[    2.401389] initcall nf_conntrack_h323_init+0x0/0x7c returned 0 after 11 usecs
[    2.401399] calling  nf_conntrack_irc_init+0x0/0x174 @ 1
[    2.401415] initcall nf_conntrack_irc_init+0x0/0x174 returned 0 after 5 usecs
[    2.401424] calling  nf_conntrack_netbios_ns_init+0x0/0x2c @ 1
[    2.401434] initcall nf_conntrack_netbios_ns_init+0x0/0x2c returned 0 after 2 usecs
[    2.401440] calling  nf_conntrack_pptp_init+0x0/0x1c @ 1
[    2.401454] initcall nf_conntrack_pptp_init+0x0/0x1c returned 0 after 2 usecs
[    2.401465] calling  nf_conntrack_sane_init+0x0/0x16c @ 1
[    2.401482] initcall nf_conntrack_sane_init+0x0/0x16c returned 0 after 7 usecs
[    2.401492] calling  nf_conntrack_tftp_init+0x0/0x13c @ 1
[    2.401508] initcall nf_conntrack_tftp_init+0x0/0x13c returned 0 after 5 usecs
[    2.401519] calling  nf_log_common_init+0x0/0x8 @ 1
[    2.401529] initcall nf_log_common_init+0x0/0x8 returned 0 after 0 usecs
[    2.401539] calling  nf_nat_init+0x0/0x100 @ 1
[    2.401616] initcall nf_nat_init+0x0/0x100 returned 0 after 63 usecs
[    2.401629] calling  nf_nat_amanda_init+0x0/0x24 @ 1
[    2.401641] initcall nf_nat_amanda_init+0x0/0x24 returned 0 after 0 usecs
[    2.401651] calling  nf_nat_ftp_init+0x0/0x24 @ 1
[    2.401661] initcall nf_nat_ftp_init+0x0/0x24 returned 0 after 0 usecs
[    2.401667] calling  nf_nat_irc_init+0x0/0x24 @ 1
[    2.401674] initcall nf_nat_irc_init+0x0/0x24 returned 0 after 0 usecs
[    2.401680] calling  nf_nat_tftp_init+0x0/0x24 @ 1
[    2.401690] initcall nf_nat_tftp_init+0x0/0x24 returned 0 after 0 usecs
[    2.401699] calling  nf_conncount_modinit+0x0/0x90 @ 1
[    2.401734] initcall nf_conncount_modinit+0x0/0x90 returned 0 after 23 usecs
[    2.401746] calling  xt_init+0x0/0x144 @ 1
[    2.401760] initcall xt_init+0x0/0x144 returned 0 after 2 usecs
[    2.401770] calling  tcpudp_mt_init+0x0/0x20 @ 1
[    2.401783] initcall tcpudp_mt_init+0x0/0x20 returned 0 after 2 usecs
[    2.401793] calling  mark_mt_init+0x0/0x5c @ 1
[    2.401805] initcall mark_mt_init+0x0/0x5c returned 0 after 0 usecs
[    2.401815] calling  connmark_mt_init+0x0/0x64 @ 1
[    2.401826] initcall connmark_mt_init+0x0/0x64 returned 0 after 0 usecs
[    2.401835] calling  xt_nat_init+0x0/0x20 @ 1
[    2.401847] initcall xt_nat_init+0x0/0x20 returned 0 after 0 usecs
[    2.401857] calling  classify_tg_init+0x0/0x20 @ 1
[    2.401867] initcall classify_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.401878] calling  connsecmark_tg_init+0x0/0x1c @ 1
[    2.401888] initcall connsecmark_tg_init+0x0/0x1c returned 0 after 0 usecs
[    2.401898] calling  xt_ct_tg_init+0x0/0x60 @ 1
[    2.401905] initcall xt_ct_tg_init+0x0/0x60 returned 0 after 1 usecs
[    2.401912] calling  log_tg_init+0x0/0x20 @ 1
[    2.401918] initcall log_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.401929] calling  netmap_tg_init+0x0/0x20 @ 1
[    2.401939] initcall netmap_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.401949] calling  nflog_tg_init+0x0/0x1c @ 1
[    2.401959] initcall nflog_tg_init+0x0/0x1c returned 0 after 0 usecs
[    2.401969] calling  nfqueue_tg_init+0x0/0x20 @ 1
[    2.401981] initcall nfqueue_tg_init+0x0/0x20 returned 0 after 1 usecs
[    2.401990] calling  redirect_tg_init+0x0/0x20 @ 1
[    2.402001] initcall redirect_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.402011] calling  secmark_tg_init+0x0/0x20 @ 1
[    2.402021] initcall secmark_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.402031] calling  tproxy_tg_init+0x0/0x20 @ 1
[    2.402043] initcall tproxy_tg_init+0x0/0x20 returned 0 after 1 usecs
[    2.402053] calling  tcpmss_tg_init+0x0/0x20 @ 1
[    2.402064] initcall tcpmss_tg_init+0x0/0x20 returned 0 after 0 usecs
[    2.402074] calling  trace_tg_init+0x0/0x1c @ 1
[    2.402085] initcall trace_tg_init+0x0/0x1c returned 0 after 0 usecs
[    2.402095] calling  idletimer_tg_init+0x0/0x110 @ 1
[    2.402163] initcall idletimer_tg_init+0x0/0x110 returned 0 after 56 usecs
[    2.402176] calling  bpf_mt_init+0x0/0x20 @ 1
[    2.402188] initcall bpf_mt_init+0x0/0x20 returned 0 after 1 usecs
[    2.402198] calling  comment_mt_init+0x0/0x1c @ 1
[    2.402209] initcall comment_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402219] calling  connlimit_mt_init+0x0/0x1c @ 1
[    2.402229] initcall connlimit_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402239] calling  conntrack_mt_init+0x0/0x20 @ 1
[    2.402250] initcall conntrack_mt_init+0x0/0x20 returned 0 after 1 usecs
[    2.402260] calling  ecn_mt_init+0x0/0x20 @ 1
[    2.402271] initcall ecn_mt_init+0x0/0x20 returned 0 after 1 usecs
[    2.402280] calling  hashlimit_mt_init+0x0/0xa8 @ 1
[    2.402314] initcall hashlimit_mt_init+0x0/0xa8 returned 0 after 21 usecs
[    2.402326] calling  helper_mt_init+0x0/0x1c @ 1
[    2.402337] initcall helper_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402347] calling  hl_mt_init+0x0/0x20 @ 1
[    2.402358] initcall hl_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402368] calling  iprange_mt_init+0x0/0x20 @ 1
[    2.402375] initcall iprange_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402381] calling  l2tp_mt_init+0x0/0x20 @ 1
[    2.402388] initcall l2tp_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402398] calling  length_mt_init+0x0/0x20 @ 1
[    2.402409] initcall length_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402419] calling  limit_mt_init+0x0/0x1c @ 1
[    2.402429] initcall limit_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402439] calling  mac_mt_init+0x0/0x1c @ 1
[    2.402449] initcall mac_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402459] calling  multiport_mt_init+0x0/0x20 @ 1
[    2.402469] initcall multiport_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402479] calling  owner_mt_init+0x0/0x1c @ 1
[    2.402489] initcall owner_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402500] calling  pkttype_mt_init+0x0/0x1c @ 1
[    2.402510] initcall pkttype_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402520] calling  policy_mt_init+0x0/0x20 @ 1
[    2.402530] initcall policy_mt_init+0x0/0x20 returned 0 after 0 usecs
[    2.402539] calling  quota_mt_init+0x0/0x1c @ 1
[    2.402550] initcall quota_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402560] calling  quota_mt2_init+0x0/0xd4 @ 1
[    2.402587] initcall quota_mt2_init+0x0/0xd4 returned 0 after 15 usecs
[    2.402599] calling  socket_mt_init+0x0/0x20 @ 1
[    2.402608] initcall socket_mt_init+0x0/0x20 returned 0 after 1 usecs
[    2.402615] calling  state_mt_init+0x0/0x1c @ 1
[    2.402623] initcall state_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402633] calling  statistic_mt_init+0x0/0x1c @ 1
[    2.402643] initcall statistic_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402653] calling  string_mt_init+0x0/0x1c @ 1
[    2.402665] initcall string_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402674] calling  time_mt_init+0x0/0x80 @ 1
[    2.402682] xt_time: kernel timezone is -0000
[    2.402693] initcall time_mt_init+0x0/0x80 returned 0 after 8 usecs
[    2.402702] calling  u32_mt_init+0x0/0x1c @ 1
[    2.402713] initcall u32_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.402723] calling  gre_offload_init+0x0/0x5c @ 1
[    2.402733] initcall gre_offload_init+0x0/0x5c returned 0 after 1 usecs
[    2.402742] calling  sysctl_ipv4_init+0x0/0x58 @ 1
[    2.402822] initcall sysctl_ipv4_init+0x0/0x58 returned 0 after 68 usecs
[    2.402833] calling  gre_init+0x0/0x48 @ 1
[    2.402838] gre: GRE over IPv4 demultiplexor driver
[    2.402844] initcall gre_init+0x0/0x48 returned 0 after 5 usecs
[    2.402850] calling  vti_init+0x0/0x150 @ 1
[    2.402858] IPv4 over IPsec tunneling driver
[    2.403179] initcall vti_init+0x0/0x150 returned 0 after 310 usecs
[    2.403193] calling  ah4_init+0x0/0x80 @ 1
[    2.403205] initcall ah4_init+0x0/0x80 returned 0 after 1 usecs
[    2.403215] calling  esp4_init+0x0/0x80 @ 1
[    2.403225] initcall esp4_init+0x0/0x80 returned 0 after 0 usecs
[    2.403235] calling  ipcomp4_init+0x0/0x80 @ 1
[    2.403244] initcall ipcomp4_init+0x0/0x80 returned 0 after 1 usecs
[    2.403254] calling  ipip_init+0x0/0xb8 @ 1
[    2.403264] initcall ipip_init+0x0/0xb8 returned 0 after 0 usecs
[    2.403273] calling  xfrm4_beet_init+0x0/0x20 @ 1
[    2.403284] initcall xfrm4_beet_init+0x0/0x20 returned 0 after 0 usecs
[    2.403293] calling  tunnel4_init+0x0/0x64 @ 1
[    2.403303] initcall tunnel4_init+0x0/0x64 returned 0 after 0 usecs
[    2.403309] calling  xfrm4_transport_init+0x0/0x20 @ 1
[    2.403316] initcall xfrm4_transport_init+0x0/0x20 returned 0 after 0 usecs
[    2.403321] calling  xfrm4_mode_tunnel_init+0x0/0x20 @ 1
[    2.403332] initcall xfrm4_mode_tunnel_init+0x0/0x20 returned 0 after 0 usecs
[    2.403342] calling  nf_nat_l3proto_ipv4_init+0x0/0x5c @ 1
[    2.403353] initcall nf_nat_l3proto_ipv4_init+0x0/0x5c returned 0 after 1 usecs
[    2.403363] calling  nf_defrag_init+0x0/0x1c @ 1
[    2.403373] initcall nf_defrag_init+0x0/0x1c returned 0 after 0 usecs
[    2.403383] calling  nf_log_ipv4_init+0x0/0x6c @ 1
[    2.403394] initcall nf_log_ipv4_init+0x0/0x6c returned 0 after 1 usecs
[    2.403403] calling  init+0x0/0x128 @ 1
[    2.403414] initcall init+0x0/0x128 returned 0 after 1 usecs
[    2.403423] calling  nf_nat_helper_pptp_init+0x0/0x88 @ 1
[    2.403433] initcall nf_nat_helper_pptp_init+0x0/0x88 returned 0 after 0 usecs
[    2.403442] calling  nf_nat_proto_gre_init+0x0/0x20 @ 1
[    2.403452] initcall nf_nat_proto_gre_init+0x0/0x20 returned 0 after 0 usecs
[    2.403462] calling  ip_tables_init+0x0/0xb4 @ 1
[    2.403483] initcall ip_tables_init+0x0/0xb4 returned 0 after 11 usecs
[    2.403494] calling  iptable_filter_init+0x0/0x64 @ 1
[    2.403539] initcall iptable_filter_init+0x0/0x64 returned 0 after 33 usecs
[    2.403547] calling  iptable_mangle_init+0x0/0x88 @ 1
[    2.403577] initcall iptable_mangle_init+0x0/0x88 returned 0 after 21 usecs
[    2.403589] calling  iptable_nat_init+0x0/0x50 @ 1
[    2.403651] initcall iptable_nat_init+0x0/0x50 returned 0 after 48 usecs
[    2.403663] calling  iptable_raw_init+0x0/0xac @ 1
[    2.403690] initcall iptable_raw_init+0x0/0xac returned 0 after 14 usecs
[    2.403701] calling  iptable_security_init+0x0/0x88 @ 1
[    2.403728] initcall iptable_security_init+0x0/0x88 returned 0 after 14 usecs
[    2.403739] calling  ah_mt_init+0x0/0x1c @ 1
[    2.403750] initcall ah_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.403760] calling  rpfilter_mt_init+0x0/0x1c @ 1
[    2.403769] initcall rpfilter_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.403776] calling  masquerade_tg_init+0x0/0x48 @ 1
[    2.403788] initcall masquerade_tg_init+0x0/0x48 returned 0 after 5 usecs
[    2.403797] calling  reject_tg_init+0x0/0x1c @ 1
[    2.403807] initcall reject_tg_init+0x0/0x1c returned 0 after 0 usecs
[    2.403817] calling  arp_tables_init+0x0/0x88 @ 1
[    2.403838] initcall arp_tables_init+0x0/0x88 returned 0 after 10 usecs
[    2.403849] calling  arpt_mangle_init+0x0/0x1c @ 1
[    2.403860] initcall arpt_mangle_init+0x0/0x1c returned 0 after 0 usecs
[    2.403869] calling  arptable_filter_init+0x0/0x88 @ 1
[    2.403932] initcall arptable_filter_init+0x0/0x88 returned 0 after 49 usecs
[    2.403944] calling  inet_diag_init+0x0/0x94 @ 1
[    2.403957] initcall inet_diag_init+0x0/0x94 returned 0 after 2 usecs
[    2.403967] calling  tcp_diag_init+0x0/0x1c @ 1
[    2.403977] initcall tcp_diag_init+0x0/0x1c returned 0 after 0 usecs
[    2.403987] calling  udp_diag_init+0x0/0x50 @ 1
[    2.403996] initcall udp_diag_init+0x0/0x50 returned 0 after 0 usecs
[    2.404005] calling  cubictcp_register+0x0/0x80 @ 1
[    2.404012] initcall cubictcp_register+0x0/0x80 returned 0 after 1 usecs
[    2.404018] calling  xfrm_user_init+0x0/0x60 @ 1
[    2.404022] Initializing XFRM netlink socket
[    2.404042] initcall xfrm_user_init+0x0/0x60 returned 0 after 16 usecs
[    2.404053] calling  xfrmi_init+0x0/0xc8 @ 1
[    2.404061] IPsec XFRM device driver
[    2.404081] initcall xfrmi_init+0x0/0xc8 returned 0 after 16 usecs
[    2.404091] calling  inet6_init+0x0/0x320 @ 1
[    2.404362] NET: Registered protocol family 10
[    2.405209] Segment Routing with IPv6
[    2.405268] initcall inet6_init+0x0/0x320 returned 0 after 1133 usecs
[    2.405282] calling  ah6_init+0x0/0x80 @ 1
[    2.405295] initcall ah6_init+0x0/0x80 returned 0 after 1 usecs
[    2.405305] calling  esp6_init+0x0/0x80 @ 1
[    2.405316] initcall esp6_init+0x0/0x80 returned 0 after 1 usecs
[    2.405325] calling  ipcomp6_init+0x0/0x80 @ 1
[    2.405336] initcall ipcomp6_init+0x0/0x80 returned 0 after 0 usecs
[    2.405346] calling  xfrm6_tunnel_init+0x0/0xf0 @ 1
[    2.405376] initcall xfrm6_tunnel_init+0x0/0xf0 returned 0 after 18 usecs
[    2.405388] calling  tunnel6_init+0x0/0x7c @ 1
[    2.405398] initcall tunnel6_init+0x0/0x7c returned 0 after 0 usecs
[    2.405408] calling  xfrm6_transport_init+0x0/0x20 @ 1
[    2.405415] initcall xfrm6_transport_init+0x0/0x20 returned 0 after 1 usecs
[    2.405422] calling  xfrm6_mode_tunnel_init+0x0/0x20 @ 1
[    2.405428] initcall xfrm6_mode_tunnel_init+0x0/0x20 returned 0 after 0 usecs
[    2.405438] calling  xfrm6_beet_init+0x0/0x20 @ 1
[    2.405448] initcall xfrm6_beet_init+0x0/0x20 returned 0 after 0 usecs
[    2.405458] calling  mip6_init+0x0/0xc4 @ 1
[    2.405465] mip6: Mobile IPv6
[    2.405475] initcall mip6_init+0x0/0xc4 returned 0 after 7 usecs
[    2.405485] calling  ip6_tables_init+0x0/0xb4 @ 1
[    2.405508] initcall ip6_tables_init+0x0/0xb4 returned 0 after 12 usecs
[    2.405520] calling  ip6table_filter_init+0x0/0x64 @ 1
[    2.405564] initcall ip6table_filter_init+0x0/0x64 returned 0 after 31 usecs
[    2.405576] calling  ip6table_mangle_init+0x0/0x88 @ 1
[    2.405610] initcall ip6table_mangle_init+0x0/0x88 returned 0 after 22 usecs
[    2.405623] calling  ip6table_raw_init+0x0/0xac @ 1
[    2.405677] initcall ip6table_raw_init+0x0/0xac returned 0 after 41 usecs
[    2.405690] calling  nf_defrag_init+0x0/0x60 @ 1
[    2.405729] initcall nf_defrag_init+0x0/0x60 returned 0 after 26 usecs
[    2.405742] calling  nf_log_ipv6_init+0x0/0x6c @ 1
[    2.405754] initcall nf_log_ipv6_init+0x0/0x6c returned 0 after 1 usecs
[    2.405764] calling  rpfilter_mt_init+0x0/0x1c @ 1
[    2.405775] initcall rpfilter_mt_init+0x0/0x1c returned 0 after 0 usecs
[    2.405785] calling  reject_tg6_init+0x0/0x1c @ 1
[    2.405795] initcall reject_tg6_init+0x0/0x1c returned 0 after 0 usecs
[    2.405804] calling  vti6_tunnel_init+0x0/0x118 @ 1
[    2.406130] initcall vti6_tunnel_init+0x0/0x118 returned 0 after 306 usecs
[    2.406145] calling  sit_init+0x0/0xe0 @ 1
[    2.406154] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    2.406424] initcall sit_init+0x0/0xe0 returned 0 after 260 usecs
[    2.406439] calling  ip6_tunnel_init+0x0/0xec @ 1
[    2.406711] initcall ip6_tunnel_init+0x0/0xec returned 0 after 252 usecs
[    2.406726] calling  packet_init+0x0/0x90 @ 1
[    2.406737] NET: Registered protocol family 17
[    2.406755] initcall packet_init+0x0/0x90 returned 0 after 17 usecs
[    2.406766] calling  ipsec_pfkey_init+0x0/0x90 @ 1
[    2.406779] NET: Registered protocol family 15
[    2.406791] initcall ipsec_pfkey_init+0x0/0x90 returned 0 after 14 usecs
[    2.406801] calling  br_init+0x0/0xc8 @ 1
[    2.406839] initcall br_init+0x0/0xc8 returned 0 after 26 usecs
[    2.406851] calling  br_netfilter_init+0x0/0xcc @ 1
[    2.406873] Bridge firewalling registered
[    2.406885] initcall br_netfilter_init+0x0/0xcc returned 0 after 21 usecs
[    2.406896] calling  ebtables_init+0x0/0x5c @ 1
[    2.406907] initcall ebtables_init+0x0/0x5c returned 0 after 2 usecs
[    2.406917] calling  ebtable_broute_init+0x0/0x34 @ 1
[    2.406977] initcall ebtable_broute_init+0x0/0x34 returned 0 after 47 usecs
[    2.406988] calling  rfcomm_init+0x0/0xf8 @ 1
[    2.407160] Bluetooth: RFCOMM TTY layer initialized
[    2.407183] Bluetooth: RFCOMM socket layer initialized
[    2.407214] Bluetooth: RFCOMM ver 1.11
[    2.407232] initcall rfcomm_init+0x0/0xf8 returned 0 after 227 usecs
[    2.407243] calling  bnep_init+0x0/0xd4 @ 1
[    2.407253] Bluetooth: BNEP (Ethernet Emulation) ver 1.3
[    2.407262] Bluetooth: BNEP filters: protocol multicast
[    2.407273] Bluetooth: BNEP socket layer initialized
[    2.407282] initcall bnep_init+0x0/0xd4 returned 0 after 27 usecs
[    2.407289] calling  hidp_init+0x0/0x28 @ 1
[    2.407294] Bluetooth: HIDP (Human Interface Emulation) ver 1.2
[    2.407301] Bluetooth: HIDP socket layer initialized
[    2.407312] initcall hidp_init+0x0/0x28 returned 0 after 16 usecs
[    2.407322] calling  l2tp_init+0x0/0x84 @ 1
[    2.407343] l2tp_core: L2TP core driver, V2.0
[    2.407354] initcall l2tp_init+0x0/0x84 returned 0 after 21 usecs
[    2.407364] calling  pppol2tp_init+0x0/0x90 @ 1
[    2.407378] l2tp_ppp: PPPoL2TP kernel driver, V2.0
[    2.407388] initcall pppol2tp_init+0x0/0x90 returned 0 after 13 usecs
[    2.407400] calling  rfkill_rk_init+0x0/0x3c @ 1
[    2.407408] [BT_RFKILL]: Enter rfkill_rk_init
[    2.407416] [WLAN_RFKILL]: Enter rfkill_wlan_init
[    2.407998] initcall rfkill_rk_init+0x0/0x3c returned 0 after 573 usecs
[    2.408010] calling  vendor_storage_init+0x0/0x44 @ 1
[    2.408133] initcall vendor_storage_init+0x0/0x44 returned 0 after 107 usecs
[    2.408149] calling  gyro_mpu6500_init+0x0/0x20 @ 1
[    2.408247] initcall gyro_mpu6500_init+0x0/0x20 returned 0 after 84 usecs
[    2.408255] calling  gyro_mpu6880_init+0x0/0x20 @ 1
[    2.408296] initcall gyro_mpu6880_init+0x0/0x20 returned 0 after 31 usecs
[    2.408309] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408351] initcall sensor_mod_init+0x0/0x20 returned 0 after 29 usecs
[    2.408363] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408400] initcall sensor_mod_init+0x0/0x20 returned 0 after 23 usecs
[    2.408412] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408444] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.408457] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408490] initcall sensor_mod_init+0x0/0x20 returned 0 after 21 usecs
[    2.408498] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408531] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.408543] calling  tc35874x_driver_init+0x0/0x20 @ 1
[    2.408578] initcall tc35874x_driver_init+0x0/0x20 returned 0 after 22 usecs
[    2.408591] calling  lt6911uxc_driver_init+0x0/0x20 @ 1
[    2.408627] initcall lt6911uxc_driver_init+0x0/0x20 returned 0 after 23 usecs
[    2.408639] calling  lt8619c_driver_init+0x0/0x20 @ 1
[    2.408672] initcall lt8619c_driver_init+0x0/0x20 returned 0 after 20 usecs
[    2.408685] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408718] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.408726] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408753] initcall sensor_mod_init+0x0/0x20 returned 0 after 19 usecs
[    2.408765] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408797] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.408810] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408843] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.408856] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408890] initcall sensor_mod_init+0x0/0x20 returned 0 after 19 usecs
[    2.408902] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408938] initcall sensor_mod_init+0x0/0x20 returned 0 after 23 usecs
[    2.408951] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.408981] initcall sensor_mod_init+0x0/0x20 returned 0 after 21 usecs
[    2.408993] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.409028] initcall sensor_mod_init+0x0/0x20 returned 0 after 22 usecs
[    2.409041] calling  sensor_mod_init+0x0/0x20 @ 1
[    2.409075] initcall sensor_mod_init+0x0/0x20 returned 0 after 20 usecs
[    2.409274] calling  init_oops_id+0x0/0x3c @ 1
[    2.409290] initcall init_oops_id+0x0/0x3c returned 0 after 3 usecs
[    2.409302] calling  sched_init_debug+0x0/0x50 @ 1
[    2.409335] initcall sched_init_debug+0x0/0x50 returned 0 after 21 usecs
[    2.409347] calling  pm_qos_power_init+0x0/0xd8 @ 1
[    2.409810] initcall pm_qos_power_init+0x0/0xd8 returned 0 after 438 usecs
[    2.409825] calling  pm_debugfs_init+0x0/0x34 @ 1
[    2.409843] initcall pm_debugfs_init+0x0/0x34 returned 0 after 7 usecs
[    2.409855] calling  wakeup_reason_init+0x0/0xf8 @ 1
[    2.409894] initcall wakeup_reason_init+0x0/0xf8 returned 0 after 26 usecs
[    2.409906] calling  printk_late_init+0x0/0x170 @ 1
[    2.409919] initcall printk_late_init+0x0/0x170 returned 0 after 2 usecs
[    2.409930] calling  tk_debug_sleep_time_init+0x0/0x4c @ 1
[    2.409947] initcall tk_debug_sleep_time_init+0x0/0x4c returned 0 after 5 usecs
[    2.409955] calling  taskstats_init+0x0/0x50 @ 1
[    2.409978] registered taskstats version 1
[    2.409990] initcall taskstats_init+0x0/0x50 returned 0 after 27 usecs
[    2.410001] calling  load_system_certificate_list+0x0/0x12c @ 1
[    2.410009] Loading compiled-in X.509 certificates
[    2.410020] initcall load_system_certificate_list+0x0/0x12c returned 0 after 8 usecs
[    2.410031] calling  fault_around_debugfs+0x0/0x48 @ 1
[    2.410048] initcall fault_around_debugfs+0x0/0x48 returned 0 after 6 usecs
[    2.410060] calling  max_swapfiles_check+0x0/0x8 @ 1
[    2.410071] initcall max_swapfiles_check+0x0/0x8 returned 0 after 0 usecs
[    2.410081] calling  check_early_ioremap_leak+0x0/0x58 @ 1
[    2.410092] initcall check_early_ioremap_leak+0x0/0x58 returned 0 after 0 usecs
[    2.410102] calling  set_hardened_usercopy+0x0/0x2c @ 1
[    2.410113] initcall set_hardened_usercopy+0x0/0x2c returned 1 after 0 usecs
[    2.410123] calling  fscrypt_init+0x0/0xac @ 1
[    2.410217] Key type ._fscrypt registered
[    2.410228] Key type .fscrypt registered
[    2.410237] Key type fscrypt-provisioning registered
[    2.410249] initcall fscrypt_init+0x0/0xac returned 0 after 112 usecs
[    2.410259] calling  fsverity_init+0x0/0x74 @ 1
[    2.410332] initcall fsverity_init+0x0/0x74 returned 0 after 60 usecs
[    2.410345] calling  pstore_init+0x0/0x88 @ 1
[    2.410529] pstore: Using compression: deflate
[    2.410563] initcall pstore_init+0x0/0x88 returned 0 after 200 usecs
[    2.410575] calling  init_root_keyring+0x0/0x14 @ 1
[    2.410605] initcall init_root_keyring+0x0/0x14 returned 0 after 19 usecs
[    2.410618] calling  integrity_fs_init+0x0/0x10 @ 1
[    2.410629] initcall integrity_fs_init+0x0/0x10 returned -19 after 0 usecs
[    2.410639] calling  prandom_init_late+0x0/0x3c @ 1
[    2.410651] initcall prandom_init_late+0x0/0x3c returned 0 after 2 usecs
[    2.410659] calling  pci_resource_alignment_sysfs_init+0x0/0x24 @ 1
[    2.410671] initcall pci_resource_alignment_sysfs_init+0x0/0x24 returned 0 after 5 usecs
[    2.410678] calling  pci_sysfs_init+0x0/0x60 @ 1
[    2.410691] initcall pci_sysfs_init+0x0/0x60 returned 0 after 1 usecs
[    2.410701] calling  rga_init+0x0/0x2b4 @ 1
[    2.411486] rga: rga2_irq, irq = 22, match scheduler
[    2.411875] rga: rga2 hardware loaded successfully, hw_version:3.2.63318.
[    2.411900] rga: rga2 probe successfully
[    2.411956] probe of fdeb0000.rk_rga returned 1 after 585 usecs
[    2.412164] rga2_mmu: IOMMU binding successfully, default mapping core[0x4]
[    2.412359] rga: Module initialized. v1.2.20
[    2.412375] initcall rga_init+0x0/0x2b4 returned 0 after 1620 usecs
[    2.412391] calling  clk_debug_init+0x0/0x148 @ 1
[    2.421881] vendor storage:20190527 ret = 0
[    2.431642] initcall clk_debug_init+0x0/0x148 returned 0 after 18764 usecs
[    2.431676] calling  boost_debug_init+0x0/0x174 @ 1
[    2.431694] initcall boost_debug_init+0x0/0x174 returned 0 after 4 usecs
[    2.431705] calling  pvtm_debug_init+0x0/0x11c @ 1
[    2.431742] initcall pvtm_debug_init+0x0/0x11c returned 0 after 26 usecs
[    2.431753] calling  sync_state_resume_initcall+0x0/0x18 @ 1
[    2.431767] initcall sync_state_resume_initcall+0x0/0x18 returned 0 after 1 usecs
[    2.431778] calling  deferred_probe_initcall+0x0/0x1a8 @ 1
[    2.432018] mpp_rkvenc fdf40000.rkvenc: probing start
[    2.432311] mpp_rkvenc fdf40000.rkvenc: Linked as a consumer to regulator.14
[    2.432332] mpp_rkvenc fdf40000.rkvenc: Failed to get leakage
[    2.432379] mpp_rkvenc fdf40000.rkvenc: pvtm = 86300, from nvmem
[    2.432395] mpp_rkvenc fdf40000.rkvenc: pvtm-volt-sel=1
[    2.432545] mpp_rkvenc fdf40000.rkvenc: avs=0
[    2.432644] mpp_rkvenc fdf40000.rkvenc: failed to find power_model node
[    2.432658] mpp_rkvenc fdf40000.rkvenc: failed to initialize power model
[    2.432669] mpp_rkvenc fdf40000.rkvenc: failed to get dynamic-coefficient
[    2.433106] mpp_rkvenc fdf40000.rkvenc: probing finish
[    2.433148] probe of fdf40000.rkvenc returned 1 after 1234 usecs
[    2.433383] mpp_rkvdec2 fdf80200.rkvdec: probing start
[    2.433407] mpp_rkvdec2 fdf80200.rkvdec: 16 task capacity link mode detected
[    2.433650] mpp_rkvdec2 fdf80200.rkvdec: shared_niu_a is not found!
[    2.433663] rkvdec2_init:925: No niu aclk reset resource define
[    2.433675] mpp_rkvdec2 fdf80200.rkvdec: shared_niu_h is not found!
[    2.433683] rkvdec2_init:928: No niu hclk reset resource define
[    2.433763] mpp_rkvdec2 fdf80200.rkvdec: Linked as a consumer to regulator.14
[    2.433813] mpp_rkvdec2 fdf80200.rkvdec: leakage=48
[    2.433828] mpp_rkvdec2 fdf80200.rkvdec: leakage-volt-sel=0
[    2.433863] mpp_rkvdec2 fdf80200.rkvdec: pvtm = 86300, from nvmem
[    2.433878] mpp_rkvdec2 fdf80200.rkvdec: pvtm-volt-sel=1
[    2.434015] mpp_rkvdec2 fdf80200.rkvdec: avs=0
[    2.434112] mpp_rkvdec2 fdf80200.rkvdec: failed to find power_model node
[    2.434125] mpp_rkvdec2 fdf80200.rkvdec: failed to initialize power model
[    2.434136] mpp_rkvdec2 fdf80200.rkvdec: failed to get dynamic-coefficient
[    2.434214] mpp_rkvdec2 fdf80200.rkvdec: sram_start 0x00000000fdcc0000
[    2.434226] mpp_rkvdec2 fdf80200.rkvdec: rcb_iova 0x0000000010000000
[    2.434236] mpp_rkvdec2 fdf80200.rkvdec: sram_size 45056
[    2.434245] mpp_rkvdec2 fdf80200.rkvdec: rcb_size 65536
[    2.434255] mpp_rkvdec2 fdf80200.rkvdec: min_width 512
[    2.434299] mpp_rkvdec2 fdf80200.rkvdec: link mode probe finish
[    2.434354] mpp_rkvdec2 fdf80200.rkvdec: probing finish
[    2.434386] probe of fdf80200.rkvdec returned 1 after 1078 usecs
[    2.434724] rockchip-drm display-subsystem: defer getting devfreq
[    2.434975] rockchip-vop2 fe040000.vop: [drm:vop2_bind] vp0 assign plane mask: 0x0, primary plane phy id: -1
[    2.434993] rockchip-vop2 fe040000.vop: [drm:vop2_bind] vp1 assign plane mask: 0x3f, primary plane phy id: 4
[    2.435009] rockchip-vop2 fe040000.vop: [drm:vop2_bind] vp2 assign plane mask: 0x0, primary plane phy id: -1
[    2.435202] [drm] unsupported AFBC format[3432564e]
[    2.435319] rockchip-drm display-subsystem: bound fe040000.vop (ops vop2_component_ops)
[    2.435591] probe of hdmi-audio-codec.1.auto returned 1 after 68 usecs
[    2.436427] rockchip-drm display-subsystem: bound fe0c0000.edp (ops rockchip_dp_component_ops)
[    2.436441] [drm] Supports vblank timestamp caching Rev 2 (21.10.2013).
[    2.436446] [drm] No driver support for vblank timestamp query.
[    2.436566] get_framebuffer_by_node: failed to get logo,offset
[    2.436615] rockchip_dp_runtime_resume
[    2.436944] get_framebuffer_by_node: failed to get logo,offset
[    2.446102] rockchip-drm display-subsystem: fb0:  frame buffer device
[    2.446673] [drm] Initialized rockchip 2.0.0 20140818 for display-subsystem on minor 0
[    2.446721] probe of fe0c0000.edp returned 1 after 12195 usecs
[    2.447374] mali fde60000.gpu: Kernel DDK version g7p1-01bet0
[    2.447413] rockchip-dmc dmc: Linked as a consumer to regulator.14
[    2.447490] rockchip-dmc dmc: leakage=48
[    2.447507] rockchip-dmc dmc: leakage-volt-sel=0
[    2.447535] mali fde60000.gpu: Linked as a consumer to regulator.15
[    2.447544] rockchip-dmc dmc: pvtm = 86300, from nvmem
[    2.447556] rockchip-dmc dmc: pvtm-volt-sel=1
[    2.447631] mali fde60000.gpu: dev_pm_opp_set_regulators: no regulator (shadercores) found: -19
[    2.447692] rockchip-dmc dmc: avs=0
[    2.447709] mali fde60000.gpu: leakage=7
[    2.447713] rockchip-dmc dmc: current ATF version 0x102
[    2.447746] mali fde60000.gpu: pvtm = 86300, from nvmem
[    2.447771] mali fde60000.gpu: pvtm-volt-sel=1
[    2.448119] mali fde60000.gpu: avs=0
[    2.448137] W : [File] : drivers/gpu/arm/bifrost/platform/rk/mali_kbase_config_rk.c; [Line] : 112; [Func] : kbase_platform_rk_init(); power-off-delay-ms not available.
[    2.448200] rockchip-dmc dmc: normal_rate = 780000000
[    2.448249] rockchip-dmc dmc: reboot_rate = 1560000000
[    2.448258] rockchip-dmc dmc: suspend_rate = 324000000
[    2.448265] rockchip-dmc dmc: video_4k_rate = 780000000
[    2.448272] rockchip-dmc dmc: video_4k_10b_rate = 780000000
[    2.448279] rockchip-dmc dmc: boost_rate = 1560000000
[    2.448285] rockchip-dmc dmc: fixed_rate(isp|cif0|cif1|dualview) = 1560000000
[    2.448291] rockchip-dmc dmc: performance_rate = 1560000000
[    2.448310] rockchip-dmc dmc: failed to get vop pn to msch rl
[    2.448424] mali fde60000.gpu: GPU identified as 0x2 arch 7.4.0 r1p0 status 0
[    2.448457] rockchip-dmc dmc: l=0 h=2147483647 hyst=5000 l_limit=0 h_limit=0 h_table=0
[    2.448489] mali fde60000.gpu: No priority control manager is configured
[    2.448498] rockchip-dmc dmc: could not find power_model node
[    2.448513] mali fde60000.gpu: No memory group manager is configured
[    2.449105] mali fde60000.gpu: l=-2147483648 h=2147483647 hyst=0 l_limit=0 h_limit=0 h_table=0
[    2.449722] mali fde60000.gpu: Probed as mali0
[    2.449767] probe of fde60000.gpu returned 1 after 2519 usecs
[    2.456225] probe of dmc returned 1 after 8895 usecs
[    2.457918] rk817-codec rk817-codec: rk817_probe: chip_name:0x80, chip_ver:0x9a
[    2.462416] asoc-simple-card rk809-sound: rk817-hifi <-> fe410000.i2s mapping ok
[    2.463252] probe of rk809-sound returned 1 after 6562 usecs
[    2.463789] probe_failed
[    2.463801] pinctrl_bind_failed
[    2.463825] probe of spdif-sound returned 0 after 114 usecs
[    2.464291] probe_failed
[    2.464306] pinctrl_bind_failed
[    2.464322] probe of spdif-sound returned 0 after 86 usecs
[    2.464422] initcall deferred_probe_initcall+0x0/0x1a8 returned 0 after 31855 usecs
[    2.464447] calling  genpd_power_off_unused+0x0/0x90 @ 1
[    2.464473] initcall genpd_power_off_unused+0x0/0x90 returned 0 after 14 usecs
[    2.464482] calling  genpd_debug_init+0x0/0x1b8 @ 1
[    2.464768] initcall genpd_debug_init+0x0/0x1b8 returned 0 after 268 usecs
[    2.464784] calling  sync_debugfs_init+0x0/0x74 @ 1
[    2.464826] initcall sync_debugfs_init+0x0/0x74 returned 0 after 27 usecs
[    2.464840] calling  rm310_init+0x0/0x64 @ 1
[    2.465450] initcall rm310_init+0x0/0x64 returned 0 after 581 usecs
[    2.465461] calling  gpio_keys_init+0x0/0x20 @ 1
[    2.465712] initcall gpio_keys_init+0x0/0x20 returned 0 after 237 usecs
[    2.465729] calling  rkcif_clr_unready_dev+0x0/0x68 @ 1
[    2.465748] rkcif rkcif_mipi_lvds: clear unready subdev num: 1
[    2.465762] rockchip-mipi-csi2: No link between dphy and sensor
[    2.466033] rockchip-mipi-csi2: No link between dphy and sensor
[    2.466055] rkcif_mipi_lvds: Async subdev notifier completed
[    2.466070] initcall rkcif_clr_unready_dev+0x0/0x68 returned 0 after 319 usecs
[    2.466083] calling  rk3368_thermal_init_driver+0x0/0x20 @ 1
[    2.466325] initcall rk3368_thermal_init_driver+0x0/0x20 returned 0 after 224 usecs
[    2.466338] calling  opp_debug_init+0x0/0x60 @ 1
[    2.466371] initcall opp_debug_init+0x0/0x60 returned 0 after 20 usecs
[    2.466385] calling  of_fdt_raw_init+0x0/0x74 @ 1
[    2.466644] initcall of_fdt_raw_init+0x0/0x74 returned 0 after 241 usecs
[    2.466655] calling  pvr_init+0x0/0xa8 @ 1
[    2.466988] It doesn't contain Rogue gpu
[    2.467009] initcall pvr_init+0x0/0xa8 returned -1 after 331 usecs
[    2.467024] calling  rockchip_headset_init+0x0/0x24 @ 1
[    2.467639] rockchip_headset rk-headset: Can not read property hook_gpio
[    2.467664] rockchip_headset rk-headset: have not set adc chan
[    2.467677] rockchip_headset rk-headset: headset have no hook mode
[    2.467881] input: rk-headset as /devices/platform/rk-headset/input/input2
[    2.468294] probe of rk-headset returned 1 after 891 usecs
[    2.468375] initcall rockchip_headset_init+0x0/0x24 returned 0 after 1302 usecs
[    2.468393] calling  rknpu_init+0x0/0x20 @ 1
[    2.468654] iommu: Adding device fde40000.npu to group 0
[    2.468687] RKNPU fde40000.npu: Linked as a consumer to fde4b000.iommu
[    2.469315] RKNPU fde40000.npu: RKNPU: rknpu iommu is enabled, using iommu mode
[    2.469464] RKNPU fde40000.npu: Linked as a consumer to regulator.17
[    2.469520] RKNPU fde40000.npu: can't request region for resource [mem 0xfde40000-0xfde4ffff]
[    2.470101] [drm] Initialized rknpu 0.8.2 20220829 for fde40000.npu on minor 1
[    2.470234] RKNPU fde40000.npu: leakage=3
[    2.470278] RKNPU fde40000.npu: pvtm = 86300, from nvmem
[    2.470302] RKNPU fde40000.npu: pvtm-volt-sel=1
[    2.470386] probe_failed
[    2.470394] pinctrl_bind_failed
[    2.470416] probe of spdif-sound returned 0 after 112 usecs
[    2.470830] RKNPU fde40000.npu: avs=0
[    2.471453] RKNPU fde40000.npu: l=0 h=2147483647 hyst=5000 l_limit=0 h_limit=0 h_table=0
[    2.471495] RKNPU fde40000.npu: failed to find power_model node
[    2.471507] RKNPU fde40000.npu: RKNPU: failed to initialize power model
[    2.471517] RKNPU fde40000.npu: RKNPU: failed to get dynamic-coefficient
[    2.472500] probe_failed
[    2.472516] pinctrl_bind_failed
[    2.472539] probe of spdif-sound returned 0 after 119 usecs
[    2.472621] probe of fde40000.npu returned 1 after 4038 usecs
[    2.473053] initcall rknpu_init+0x0/0x20 returned 0 after 4527 usecs
[    2.473074] calling  es7202_modinit+0x0/0x48 @ 1
[    2.473177] initcall es7202_modinit+0x0/0x48 returned 0 after 87 usecs
[    2.473194] calling  tcp_congestion_default+0x0/0x24 @ 1
[    2.473209] initcall tcp_congestion_default+0x0/0x24 returned 0 after 3 usecs
[    2.473221] calling  ip_auto_config+0x0/0x3b4 @ 1
[    2.473254] initcall ip_auto_config+0x0/0x3b4 returned 0 after 22 usecs
[    2.473269] calling  regulatory_init_db+0x0/0xbc @ 1
[    2.473302] cfg80211: Loading compiled-in X.509 certificates for regulatory database
[    2.474125] cfg80211: Loaded X.509 cert 'sforshee: 00b28ddf47aef9cea7'
[    2.474154] initcall regulatory_init_db+0x0/0xbc returned 0 after 851 usecs
[    2.474270] platform regulatory.0: Direct firmware load for regulatory.db failed with error -2
[    2.474286] cfg80211: failed to load regulatory.db
[    2.474334] calling  clear_boot_tracer+0x0/0x3c @ 1
[    2.474348] initcall clear_boot_tracer+0x0/0x3c returned 0 after 1 usecs
[    2.474364] calling  rockchip_csi2_dphy_clr_unready_dev+0x0/0x58 @ 1
[    2.474376] initcall rockchip_csi2_dphy_clr_unready_dev+0x0/0x58 returned 0 after 1 usecs
[    2.474391] calling  clk_disable_unused+0x0/0x1c4 @ 1
[    2.475930] initcall clk_disable_unused+0x0/0x1c4 returned 0 after 1487 usecs
[    2.475945] calling  rockchip_pd_keepon_release+0x0/0xf8 @ 1
[    2.475976] initcall rockchip_pd_keepon_release+0x0/0xf8 returned 0 after 18 usecs
[    2.475987] calling  rockchip_pm_drv_register+0x0/0x20 @ 1
[    2.476225] rockchip-pm rockchip-suspend: not set pwm-regulator-config
[    2.476726] probe_failed
[    2.476738] pinctrl_bind_failed
[    2.476761] probe of spdif-sound returned 0 after 98 usecs
[    2.476843] probe of rockchip-suspend returned 1 after 695 usecs
[    2.477461] initcall rockchip_pm_drv_register+0x0/0x20 returned 0 after 1426 usecs
[    2.477476] calling  regulator_init_complete+0x0/0x68 @ 1
[    2.477517] initcall regulator_init_complete+0x0/0x68 returned 0 after 29 usecs
[    2.477528] calling  rockchip_clocks_loader_unprotect+0x0/0x70 @ 1
[    2.477545] initcall rockchip_clocks_loader_unprotect+0x0/0x70 returned 0 after 9 usecs
[    2.477562] calling  mali_module_init+0x0/0x94 @ 1
[    2.477575] I : [File] : drivers/gpu/arm/mali400/mali/linux/mali_kernel_linux.c; [Line] : 417; [Func] : mali_module_init(); svn_rev_string_from_arm of this mali_ko is '', rk_ko_ver is '5', built at '11:44:02', on 'Sep 16 2026'.
[    2.478080] Mali:
[    2.478081] Mali device driver loaded
[    2.478107] initcall mali_module_init+0x0/0x94 returned 0 after 517 usecs
[    2.478121] calling  rkisp1_clr_unready_dev+0x0/0x58 @ 1
[    2.478134] initcall rkisp1_clr_unready_dev+0x0/0x58 returned 0 after 1 usecs
[    2.478145] calling  rkisp_clr_unready_dev+0x0/0x58 @ 1
[    2.478159] rkisp rkisp-vir0: clear unready subdev num: 2
[    2.478576] rkisp-vir0: update sensor failed
[    2.478594] initcall rkisp_clr_unready_dev+0x0/0x58 returned 0 after 424 usecs
[    2.478607] calling  of_platform_sync_state_init+0x0/0x18 @ 1
[    2.478853] initcall of_platform_sync_state_init+0x0/0x18 returned 0 after 226 usecs
[    2.478866] calling  alsa_sound_last_init+0x0/0x8c @ 1
[    2.478875] ALSA device list:
[    2.478884]   #0: rockchip,rk809-codec
[    2.478895] initcall alsa_sound_last_init+0x0/0x8c returned 0 after 17 usecs
[    2.479802] Freeing unused kernel memory: 1344K
[    2.479906] Run /init as init process
```

## 分析日志

### 🔴 耗时超过 100ms 的（重点优化对象）

| 排名 | 驱动/模块                               | 耗时                     | 说明                                             |
| :- | :---------------------------------- | :--------------------- | :--------------------------------------------- |
| 1  | `rknand_driver_init`                | **780,453 us ≈ 780ms** | NAND 驱动，`rk_ftl_init fail`，你用的是 eMMC，**可直接裁剪** |
| 2  | `dw_mci_rockchip_pltfm_driver_init` | **277,684 us ≈ 278ms** | MMC 控制器（SDIO-WiFi、eMMC、SD 卡），核心驱动，**必须保留**     |
| 3  | `gpio_led_driver_init`              | **207,068 us ≈ 207ms** | GPIO LED 驱动，耗时较长                               |
| 4  | `i2c_hid_driver_init`               | **192,195 us ≈ 192ms** | I2C HID 触摸屏，**必须保留**                           |
| 5  | `rk_gmac_dwmac_driver_init`         | **130,420 us ≈ 130ms** | 以太网 GMAC，**保留**                                |
| 6  | `ohci_platform_init`                | **117,732 us ≈ 118ms** | OHCI USB 1.1 控制器，若无 USB 1.1 设备可裁剪              |

### 🟠 耗时 10ms \~ 100ms 的

| 排名 | 驱动/模块                               | 耗时                   | 说明                                     |
| :- | :---------------------------------- | :------------------- | :------------------------------------- |
| 7  | `rk3x_i2c_driver_init`              | **59,553 us ≈ 60ms** | I2C 控制器（PMIC、RTC、EEPROM、触摸），**必须保留**   |
| 8  | `tracer_init_tracefs`               | **45,308 us ≈ 45ms** | ftrace 调试，量产**建议关闭**                   |
| 9  | `rockchip_usb2phy_driver_init`      | **41,895 us ≈ 42ms** | USB2 PHY，**保留**                        |
| 10 | `sdhci_dwcmshc_driver_init`         | **32,735 us ≈ 33ms** | eMMC (SDHCI) 驱动，**必须保留**               |
| 11 | `deferred_probe_initcall`           | **31,855 us ≈ 32ms** | 延迟探测（GPU、VPU、DMC 等），**保留**             |
| 12 | `of_platform_default_populate_init` | **32,552 us ≈ 33ms** | 设备树平台设备填充，**保留**                       |
| 13 | `ehci_platform_init`                | **30,828 us ≈ 31ms** | EHCI USB 2.0 控制器，USB 摄像头/HUB 需要，**保留** |
| 14 | `clk_debug_init`                    | **18,764 us ≈ 19ms** | 时钟调试节点，量产可关                            |
| 15 | `loop_init`                         | **9,895 us ≈ 10ms**  | loop 设备，Android 需要，保留                  |
| 16 | `param_sysfs_init`                  | **9,765 us ≈ 10ms**  | 内核参数 sysfs，**保留**                      |

### 🟡 耗时 1ms \~ 10ms 的

| 驱动/模块                          | 耗时         | 说明                                                                    |
| :----------------------------- | :--------- | :-------------------------------------------------------------------- |
| `rk_gmac_dwmac_driver_init`    | 130,420 us | 见上                                                                    |
| `mpp_service_driver_init`      | 7,333 us   | 视频编解码服务，保留                                                            |
| `brd_init`                     | 5,072 us   | ramdisk，保留                                                            |
| `pl330_driver_init`            | 2,908 us   | DMA 控制器，保留                                                            |
| `rockchip_drm_init`            | 5,473 us   | DRM 显示，保留                                                             |
| `rk_cif_plat_drv_init`         | 2,784 us   | CIF 摄像头接口，无 MIPI 摄像头可关                                                |
| `rkisp_hw_drv_init`            | 2,555 us   | ISP，无 MIPI 摄像头可关                                                      |
| `system_heap_create`           | 1,649 us   | DMA heap，保留                                                           |
| `clk_disable_unused`           | 1,487 us   | 关闭未用时钟，保留                                                             |
| `rga_init`                     | 1,620 us   | RGA 图形加速，保留                                                           |
| `rockchip_thermal_driver_init` | 1,354 us   | 温度传感器，保留                                                              |
| `mali_module_init`             | 517 us     | Mali400 GPU 驱动，**注意：你用的是 Bifrost GPU (g7p1)**，这个 mali400 是多余的，**可裁剪** |
| `crypto_driver_init`           | 1,197 us   | 加密驱动，保留                                                               |
| `init_cryptodev`               | 1,166 us   | cryptodev，保留                                                          |
| `rk817_codec_driver_init`      | 1,107 us   | RK817 音频 codec，保留                                                     |

### ⚫ 耗时极小但可裁剪的冗余驱动

以下驱动在日志中都执行了，但返回值多为 0 且耗时极短，属于**注册了但未匹配到硬件**，可以直接关闭：

| 类别                  | 具体配置项                                                 | 说明                                                            |
| :------------------ | :---------------------------------------------------- | :------------------------------------------------------------ |
| **NAND**            | `CONFIG_RK_NAND`                                      | 你用的是 eMMC，NAND 驱动 780ms 纯浪费，**必关**                            |
| **GPU (Mali400)**   | `CONFIG_MALI400`                                      | 与 Bifrost 重复，**必关**                                           |
| **RK618/RK628**     | `CONFIG_RK618_*`、`CONFIG_RK628_*`                     | 桥接芯片，你的板子没有，**全关**                                            |
| **HDMI**            | `CONFIG_ROCKCHIP_DW_HDMI`                             | 无 HDMI 接口，**关**                                               |
| **DisplayPort/eDP** | `CONFIG_ROCKCHIP_DW_DP`、`CONFIG_ROCKCHIP_EDP_PHY`     | 若无 eDP 屏，**关**                                                |
| **PCIe**            | `CONFIG_PCIE_ROCKCHIP_HOST`、`CONFIG_PCIE_DW_ROCKCHIP` | 无 PCIe 插槽，**关**（日志显示 `rk_plat_pcie_driver_init returned -19`） |
| **ISP**             | `CONFIG_VIDEO_ROCKCHIP_ISP`                           | 无 ISP 摄像头，**关**                                               |
| **CIF**             | `CONFIG_VIDEO_ROCKCHIP_CIF`                           | 无 MIPI CSI 摄像头，**关**                                          |
| **SATA/AHCI**       | `CONFIG_SATA_AHCI`、`CONFIG_SATA_AHCI_PLATFORM`        | 无 SATA 设备，**关**                                               |
| **陀螺仪/加速度计**        | `CONFIG_GYRO_*`、`CONFIG_GSENSOR_*`                    | 电子秤不需要，**全关**（日志里注册了一长串）                                      |
| **指南针**             | `CONFIG_COMPASS_*`                                    | 不需要，**关**                                                     |
| **光线/距离传感器**        | `CONFIG_LIGHT_*`、`CONFIG_PROXIMITY_*`                 | 不需要，**关**                                                     |
| **霍尔传感器**           | `CONFIG_HALL_MH248`                                   | 不需要，**关**                                                     |
| **TV/HDMI RX**      | `CONFIG_RK630_TVE`、`CONFIG_RK1000`、`CONFIG_SII902X`   | 不需要，**关**                                                     |
| **Rogue GPU**       | `CONFIG_PVR*`                                         | 日志显示 "It doesn't contain Rogue gpu"，**关**                     |
| **HID 大量冗余**        | `CONFIG_HID_*` 里一堆品牌驱动                                | 保留 `HID_GENERIC`、`USB_HID` 即可，其余品牌可关                          |
| **USB 存储读卡器**       | `CONFIG_USB_STORAGE_*` 里 alauda/cypress 等             | 保留 `USB_STORAGE` 即可，子品牌可关                                     |
| **网络协议栈冗余**         | `CONFIG_NETFILTER` 及其 conntrack 子项                    | 若不做 NAT/防火墙，**全关**                                            |
| **PPP/SLIP/PPTP**   | `CONFIG_PPP_*`、`CONFIG_SLIP`                          | 不需要，**关**                                                     |
| **IPv6**            | `CONFIG_IPV6`                                         | 若不用 IPv6，可关                                                   |
| **蓝牙**              | `CONFIG_BT`                                           | 若 WiFi 不带蓝牙，**关**（日志里 RFCOMM/BNEP/HIDP 都注册了）                  |

### 💡 重点结论

1.  **最大浪费：`rknand_driver_init` 780ms**。你用的是 eMMC，NAND 驱动不仅耗时最长，最后还返回 -1 失败。**关闭 `CONFIG_RK_NAND` 可直接省下约 0.78 秒**。
2.  **第二浪费：`dw_mci_rockchip_pltfm_driver_init` 278ms**。这是 MMC 控制器，SDIO-WiFi 和 eMMC 都依赖它，**不能关**。
3.  **`gpio_led_driver_init` 207ms** 比以太网还长，如果 LED 只是普通指示灯，可以改用简化版或直接裁剪。
4.  **`ohci_platform_init` 118ms**。如果没有 USB 1.1 低速设备，可以只保留 EHCI/XHCI。
5.  **调试功能**：`tracer_init_tracefs` 45ms、`clk_debug_init` 19ms，量产固件应关闭 `CONFIG_FTRACE`、`CONFIG_DEBUG_FS`。
6.  **Mali400 与 Bifrost 重复**：日志显示 Bifrost g7p1 正常工作，Mali400 是多余的，关闭 `CONFIG_MALI400`。

按这些点裁剪后，预计内核启动可缩短 **1.5\~2 秒**，主要来自 NAND、OHCI、LED、调试功能和冗余传感器驱动。
