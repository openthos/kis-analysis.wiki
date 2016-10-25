
# 数据指标分类

<table>
<tr>
<th>测试类别</th>
<th>benchmark/monitor </th>
<th>指标参数 </th>
<th>测试实例</th>
</tr>

<tr>
<td rowspan=8>NetWork</td>
</tr>

<tr>
<td rowspan=8> ebizzy</td>
</tr>

<tr>
<td  rowspan=3>throughput</td>
<td>
 "ebizzy.throughput": 67040 //吞吐量
</td>
</tr>

<tr>
<td>
 "ebizzy.throughput.per_thread.min": 7713,
</td>
</tr>

<tr>
<td>
 "ebizzy.throughput.per_thread.stddev_percent": 0.6410281276907026 //标准差
</td>
</tr>

<tr>
<td rowspan=4>time</td>
<td>
"ebizzy.time.real": 5.0
</td>
</tr>

<tr>
<td>
"ebizzy.time.user_time": 159.36,//用户太使用时间
</td>
</tr>

<tr>
<td>
 "ebizzy.time.system_time": 0.5,//内核太使用时间
</td>
</tr>
</table>

<table>
<tr>
<th>测试类别</th>
<th>benchmark/monitor </th>
<th>指标参数 </th>
<th>测试实例</th>
</tr>

<tr>
<td rowspan=7>I/O</td>
</tr>

<tr>
<td rowspan=2> vmstat</td>
<td rowspan=2>I/O
</td>
<td>
 "vmstat.io.bi": 1 //块设备每秒接收的块数量
</td>
</tr>

<tr>
<td>
  "vmstat.io.bo": 19 //块设备每秒发送的块数量
</td>
</tr>

<tr>
<td rowspan=4>diskstats</td>
<td>read_ios </td>
<td>
"diskstats.sda1.read_ios": 58297,//请求次数
</td>
</tr>

<tr>
<td>read_merges </td>
<td>
 "diskstats.sda1.read_merges": 951,//发生了多少次read merge
</td>
</tr>

<tr>
<td>read_sectors </td>
<td>
  "diskstats.sda1.read_sectors": 1181745,//读了多少个sector
</td>
</tr>

<tr>
<td>read_ticks </td>
<td>
  "diskstats.sda1.read_ticks": 429847,//read花了多少时间
</td>
</tr>
</table>

<table>
<tr>
<th>测试类别</th>
<th>benchmark/monitor </th>
<th>指标参数 </th>
<th>测试实例</th>
</tr>

<tr>
<td rowspan=39>CPU</td>
</tr>

<tr>
<td rowspan=14> interrupts</td>
<td>timer </td>
<td>
  "interrupts.CPU0.0:IO-APIC.2-edge.timer": 0 //系统时钟
</td>
</tr>

<tr>
<td>i8042 </td>
<td>
 "interrupts.CPU0.1:IO-APIC.1-edge.i8042": 0 //控制键盘和鼠标的键盘控制器
</td>
</tr>

<tr>
<td>rtc</td>
<td>
"interrupts.CPU0.8:IO-APIC.8-edge.rtc0": 0 //rtc（real time clock）
</td>
</tr>

<tr>
<td>vmwgfx</td>
<td>
"interrupts.16:IO-APIC.16-fasteoi.ehci_hcd:usb1,vmwgfx": 0 //驱动
</td>
</tr>
<tr>
<td>ioc0</td>
<td>
 "interrupts.CPU3.17:IO-APIC.17-fasteoi.ioc0": 38 //输入/输出控制寄存器
</td>
</tr>
<tr>
<td>ens37</td>
<td>
"interrupts.CPU0.19:IO-APIC.19-fasteoi.snd_ens1371,ens37": 0 //ens37：网卡 mac地址
</td>
</tr>

<tr>
<td>NMI</td>
<td>
 "interrupts.CPU0.NMI:Non-maskable_interrupts": 4 //不可屏蔽中断
</td>
</tr>

<tr>
<td>LOC </td>
<td>
  "interrupts.CPU0.LOC:Local_timer_interrupts": 10171 //本地定时器中断
</td>
</tr>
<tr>
<td>PMI </td>
<td>
"interrupts.CPU0.PMI:Performance_monitoring_interrupts": 4 //性能监控中断
</td>
</tr>
<tr>
<td>IWI </td>
<td>
"interrupts.CPU1.IWI:IRQ_work_interrupts": 0 //IRQ请求中断
</td>
</tr>
<tr>
<td>RES </td>
<td>
"interrupts.CPU0.RES:Rescheduling_interrupts": 317 //重安排中断
</td>
</tr>
<tr>
<td>CAL</td>
<td>
"interrupts.CPU0.CAL:Function_call_interrupts": -4 //函数调用中断
</td>
</tr><tr>
<td>TLB </td>
<td>
"interrupts.CPU0.TLB:TLB_shootdowns": 65 //TLB：虚拟内存地址到物理内存地址的映射表
</td>
</tr>
<tr>
<td>MCP</td>
<td>
  "interrupts.CPU0.MCP:Machine_check_polls": 0 //机器检查调查
</td>
</tr>


<tr>
<td rowspan=6> softirqs </td>
<td>TIMER</td>
<td>
"softirqs.CPU0.TIMER": 468594
</td>
</tr>

<tr>
<td>NET_TX </td>
<td>
 "softirqs.CPU0.NET_TX": 14702 //上行流量
</td>
</tr>
<tr>
<td>NET_RX </td>
<td>
 "softirqs.CPU0.NET_RX": 135 //下行流量
</td>
</tr>
<tr>
<td>TASKLET </td>
<td>
"softirqs.CPU0.TASKLET": 14 //通常用于减少中断处理的时间
</td>
</tr>
<tr>
<td> SCHED</td>
<td>
  "softirqs.CPU0.SCHED": 322913 //调度策略
</td>
</tr>
<tr>
<td> RCU </td>
<td>
"softirqs.CPU0.RCU": 424912 //数据同步的一种方式
</td>
</tr>


<tr>
<td rowspan=4> vmstat </td>
<td></td>
<td>
 "vmstat.cpu.us": 93 //用户CPU时间
</td>
</tr>
<tr>
<td></td>
<td>
 "vmstat.cpu.sy": 0 //系统CPU时间
</td>
</tr>

<tr>
<td></td>
<td>
  "vmstat.cpu.id": 6 //空闲 CPU时间，一般来说id + us + sy = 100
</td>
</tr>
<tr>
<td></td>
<td>
   "vmstat.cpu.wa": 0 //等待IO CPU时间
</td>
</tr>


<tr>
<td rowspan=14> sched_debug </td>
<td>nr_switches</td>
<td>
 "sched_debug.cpu.nr_switches.0": 2906349, //主动切换和被动切换的累计次数
</td>
</tr>

<tr>
<td>nr_load_updates</td>
<td>
  "sched_debug.cpu.nr_load_updates.0": 749746,//load更新次数,也是调用update_cpu_load次数
</td>
</tr>
<tr>
<td>nr_uninterruptible</td>
<td>
 "sched_debug.cpu.nr_uninterruptible.0": 502,//uninterruptible发生的次数
</td>
</tr><tr>
<td> cpu_load[0]</td>
<td>
"sched_debug.cpu.cpu_load[0].0": 270,//该cpu的历史load
</td>
</tr><tr>
<td>avg_idle</td>
<td>
 "sched_debug.cpu.avg_idle.0": 514839,//cpu处于idle的平均时间
</td>
</tr><tr>
<td> exec_clock</td>
<td>
"sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.exec_clock.0": 1875.152048, //cpu的使用率
</td>
</tr><tr>
<td> MIN_vruntime</td>
<td>
 "sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.MIN_vruntime.0": 2457.484506,//红黑树最左边的虚拟运行时间
</td>
</tr><tr>
<td> spread0</td>
<td>
"sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.spread0.0": -601598.74518,// cpu0上的min_vruntime与当前cpu的min_vruntime差值
</td>
</tr><tr>
<td> se->exec_start</td>
<td>
 "sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->exec_start.0": 73502356.040763,//进程最近被调度到的开始执行时刻
</td>
</tr><tr>
<td> se->vruntime</td>
<td>
"sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->vruntime.0": 367122.895642,//虚拟运行时间
</td>
</tr><tr>
<td> exec_max</td>
<td>
 "sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->statistics.exec_max.0": 15.525539,//最长单次执行时间
</td>
</tr><tr>
<td> wait_count</td>
<td>
"sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->statistics.wait_count.0": 4385,//累计等待次数
</td>
</tr><tr>
<td> wait_max</td>
<td>
"sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->statistics.wait_max.0": 1.307143,//最长在就绪队列里的等待时间
</td>
</tr><tr>
<td> se->sum_exec_runtime</td>
<td>
 "sched_debug.cfs_rq:/user.slice/user-0.slice/session-192.scope.se->sum_exec_runtime.0": 1875.164055,//累计运行的物理时间时间
</td>
</tr>
</table>

<table>
<tr>
<th>测试类别</th>
<th>benchmark/monitor </th>
<th>指标参数 </th>
<th>测试实例</th>
</tr>

<tr>
<td rowspan=21> memory </td>
</tr>
<tr>
 <td rowspan=3> vmstat </td>
<td></td>
<td>
"vmstat.memory.free": 509595 //空闲的物理内存的大小
</td>
</tr>
<tr>
<td></td>
<td>
  "vmstat.memory.buff": 211667 //Linux/Unix系统是用来存储，目录里面有什么内容，权限等的缓存
</td>
</tr>
<tr>
<td></td>
<td>
   "vmstat.memory.cache": 1047884 //直接用来记忆我们打开的文件,给文件做缓冲
</td>
</tr>
<tr>
<td rowspan=7> meminfo </td>
<td></td>
<td>
"meminfo.MemTotal": 2030684 //所有可用RAM大小
</td>
</tr>
<tr>
<td></td>
<td>
"meminfo.MemAvailable": 1676226  
</td>
</tr>
<tr>
<td></td>
<td>
"meminfo.Cached": 844709 //被高速缓冲存储器（cache memory）用的内存的大小
</td>
</tr><tr>
<td></td>
<td>
"meminfo.SwapFree": 2094076 //未被使用交换空间的大小
</td>
</tr><tr>
<td></td>
<td>
 "meminfo.Slab": 203173 //内核数据结构缓存的大小，可以减少申请和释放内存带来的消耗
</td>
</tr><tr>
<td></td>
<td>
  "meminfo.SReclaimable": 165999 //可收回Slab的大小
</td>
</tr><tr>
<td></td>
<td>
 "meminfo.VmallocTotal": 34359738367 //可以vmalloc虚拟内存大小
</td>
</tr>

<tr>
<td rowspan=4> slabinfo </td>
<td>active_objs</td>
<td>
"slabinfo.isofs_inode_cache.active_objs": 583 //active对象 
</td>
</tr>
<tr>
<td>num_slabs</td>
<td>
"slabinfo.isofs_inode_cache.num_slabs": 11 //总页数
</td>
</tr><tr>
<td>active_slabs</td>
<td>
"slabinfo.isofs_inode_cache.active_slabs": 11 //有active对象的页数 
</td>
</tr><tr>
<td>num_objs</td>
<td>
 "slabinfo.isofs_inode_cache.num_objs": 583 //总对象
</td>
</tr>

<tr>
<td rowspan=6>proc-vmstat </td>
<td></td>
<td>
"proc-vmstat.nr_dirty": 74 //脏页数
</td>
</tr>
<tr>
<td></td>
<td>
"proc-vmstat.pgpgin": 64 //从启动到现在读入的内存页数
</td>
</tr><tr>
<td></td>
<td>
"proc-vmstat.pgpgout": 820 //从启动到现在换出的内存页数
</td>
</tr><tr>
<td></td>
<td>
 "proc-vmstat.pgalloc_dma": 0 //从启动到现在DMA存储区分配的页数
</td>
</tr><tr>
<td></td>
<td>
  "proc-vmstat.pgactivate": 18 //从启动到现在去激活的页数
</td>
</tr><tr>
<td> </td>
<td>
 "proc-vmstat.pageoutrun": 0 //从启动到现在通过kswapd调用来回收的页面数
</td>
</tr>
</table>