### How to add a shared L3 cache?

1. Set cache properties<br/>
Modify configs/common/Caches.py as in [commit b77a4e7](https://github.com/basicthinker/THNVM/commit/b77a4e7d8324b0926f7190dc655858f940d58f38)
2. Add new options<br/>
Modify configs/common/Options.py as in [commit 2db5be6](https://github.com/basicthinker/THNVM/commit/2db5be6271f89fb82f60fd125981569ab9e61651)<br/>
3. Change cache config<br/>
Modify configs/common/CacheConfig.py as in [commit b62d317](https://github.com/basicthinker/THNVM/commit/b62d317b22ea10a8af9000858d16a1507098501a)<br/>
Tips:<br/>
 * We rely on methods in src/cpu/BaseCPU.py. For example, `connectAllPorts()` is used to connect cached ports of the CPU to the (shared) cache bus, and all uncached ports directly to the memory bus.<br/>
 * The resulting structure is as below.<br/>
 ```
 ......
 cpu[i].toL2Bus
      |(master)
      |(cpu_side)
 cpu[i].l2cache
      |(mem_side/cpu[i]._cached_ports)
      |(slave)
 system.tol3bus
      |(master)
      |(cpu_side)
 system.l3
      |(mem_side)       cpu[i]._uncached_slave/master_ports
      |(slave)                       |(master/slave) 
 system.membus----------------------|
 ```