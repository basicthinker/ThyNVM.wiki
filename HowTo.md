An example-based quick tutorial for developers to extend gem5/ThyNVM.

### How to add a shared L3 cache?

1. Set cache properties<br/>
Modify configs/common/Caches.py as in [commit b77a4e7](https://github.com/basicthinker/ThyNVM/commit/b77a4e7d8324b0926f7190dc655858f940d58f38)
2. Add new options<br/>
Modify configs/common/Options.py as in [commit 2db5be6](https://github.com/basicthinker/ThyNVM/commit/2db5be6271f89fb82f60fd125981569ab9e61651)<br/>
3. Change cache config<br/>
Modify configs/common/CacheConfig.py as in [commit b62d317](https://github.com/basicthinker/ThyNVM/commit/b62d317b22ea10a8af9000858d16a1507098501a)<br/>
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

### How to have both DRAM and NVM in parallel?

1. Add a new class for NVM<br/>
For a typical setup, refer to [commit a3a4a69](https://github.com/basicthinker/ThyNVM/commit/a3a4a693d6b80bb8f2cc238356f56049f8d248e0). If a new file is created, we have to include it in the SConscript of the same directory.
2. Add a virtual crossbar class for logic connection purpose only<br/>
`VirtualXBar` is added in [commit 9d3cb9f](https://github.com/basicthinker/ThyNVM/commit/9d3cb9fac15abded7936dd6bf28f086221c43d18).
3. Create and connect both memory controllers<br/>
We need new options and a function to do so as in [commit 4e64916](https://github.com/basicthinker/ThyNVM/commit/4e64916d13d71a4cf48ba830a3a5b04636bffa9d).
4. Compose the simulation script for ThyNVM system-call emulation (SE)<br/>
The differences between this script and the example SE script configs/example/se.py can be found in [commit 0662602](https://github.com/basicthinker/ThyNVM/commit/066260280a30e39b56272c36966542232bb41911).

