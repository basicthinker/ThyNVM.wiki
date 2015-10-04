# Quick Start

### Build an optimal gem5 executable for X86

You may need to install g++, scons, swig, python-dev, zlib1g-dev, and m4 (all Ubuntu package names) before invoking the following command:
```
scons build/X86/gem5.opt -j8
```
Full explanation of the above command line: http://www.m5sim.org/Build_System

### Run a simple benchmark

You can use your own (statically linked) programs, or `make` some in the benchmarks dir.

To try default configuration, run an example in the system call emulation (SE) mode:
```
./build/X86/gem5.opt ./configs/example/se.py --cpu-type=timing --caches --l2cache -c ./benchmarks/hash_table.o -o '1 32'
```
"--caches" requires CPU L1 caches.

### Integration with IDE

We recommend [Eclipse](https://eclipse.org/downloads) plus [SConsolidator](http://www.sconsolidator.com/).

Simple steps: see how to [install](http://www.sconsolidator.com/projects/sconsolidator/wiki/Installation) and [import](http://www.sconsolidator.com/projects/sconsolidator/wiki/Getting_Started#Import-of-Existing-SCons-based-CC-Project) a SCons-based project.

A full detailed article: [Configuring Eclipse and gem5 for single step python and c++ debug](http://handsomemike.com/wp/?p=155).