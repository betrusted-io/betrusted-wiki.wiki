Currently a bunch of unorganized notes trying to piece together the suspend/resume story.

This is the meat of the code that enables the MMU, given that the tables have been set up already: https://github.com/betrusted-io/xous-core/blob/master/loader/src/asm.S#L26-L54

With RISC-V, there are three modes: Machine, Supervisor, and User.
Machine mode is always physical, Supervisor and User depend on the state of a bit in... I want to say MSTATUS.
So what you have  to do is set MSTATUS such that when you return from an interrupt, it goes into Supervisor mode. You set the return-from-interrupt address to be the address of main. When that happens, the MMU gets enabled and you enter Supervisor mode.

This is the loader-to-kernel jump point: https://github.com/betrusted-io/xous-core/blob/master/loader/src/main.rs#L1095-L1110