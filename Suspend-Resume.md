Currently a bunch of unorganized notes trying to piece together the suspend/resume story.

This is the meat of the code that enables the MMU, given that the tables have been set up already: https://github.com/betrusted-io/xous-core/blob/master/loader/src/asm.S#L26-L54

With RISC-V, there are three modes: Machine, Supervisor, and User.
Machine mode is always physical, Supervisor and User depend on the state of a bit in... I want to say MSTATUS.
So what you have  to do is set MSTATUS such that when you return from an interrupt, it goes into Supervisor mode. You set the return-from-interrupt address to be the address of main. When that happens, the MMU gets enabled and you enter Supervisor mode.

This is the loader-to-kernel jump point: https://github.com/betrusted-io/xous-core/blob/master/loader/src/main.rs#L1095-L1110

Suspend process
1. Suspend request
1. Callbacks to all suspend subscribers to check if suspendable
1. Stop thread scheduler
1. Store HW state
1. Set clean suspend marker
1. Power off

Resume process
1. Power on
1. Check if clean suspend marker; if no, do cold boot. Either way, zero out the marker.
1. Load HW state
1. Resume thread scheduling
1. Issue resume callbacks to resume subscribers

Peripherals that could delay suspend:
* I2C - split transactions in progress
* Audio - currently playing audio buffer
* Engine25519 - currently computing, plus microcode/computation state
* SHA - currently computing, plus digest state
* AES - CPU AES registers?
* Memlcd - redraw in progress
* SPINOR - erase/program in progress
* JTAG - eFuse operation in progress
