Currently a bunch of unorganized notes trying to piece together the suspend/resume story.

This is the meat of the code that enables the MMU, given that the tables have been set up already: https://github.com/betrusted-io/xous-core/blob/master/loader/src/asm.S#L26-L54

With RISC-V, there are three modes: Machine, Supervisor, and User.
Machine mode is always physical, Supervisor and User depend on the state of a bit in... I want to say MSTATUS.
So what you have  to do is set MSTATUS such that when you return from an interrupt, it goes into Supervisor mode. You set the return-from-interrupt address to be the address of main. When that happens, the MMU gets enabled and you enter Supervisor mode.

This is the loader-to-kernel jump point: https://github.com/betrusted-io/xous-core/blob/master/loader/src/main.rs#L1095-L1110

## Strawman Process
It's assumed that there is a process called the `susres` server which coordinates suspend/resume.

The process has a thread that runs an `execution_gate` server. This is a unique SID whose sole purpose is to receive blocking scalars, and block until a resume happens. The "resume" state is coordinated by some `AtomicBool` value within the `susres` server.

### Suspend process
1. Suspend request to `susres` server
1. Callbacks to all suspend subscribers to prep for suspend
1. Suspend subscribers handle the suspend request per their own implementation, but at a minimum they all guarantee this behavior:
* store hardware registers
* send a scalar to the `susres` server indicating it is ready for being suspended
* send a blocking scalar `SuspendReady` to the `susres` `execution_gate` server
* the subscriber thread that owns the CSR page does not modify registers after the `SuspendReady` message is sent
4. `susres` server waits until the sooner of all suspend subscribers indicating `SuspendReady` or a timeout; and records any unclean suspends
1. If not already running, the `susres` server starts at thread that is just polling a "resume" hardware register. The PID/TID of this thread is noted in the resume record as the next PID/TID to run.
1. `susres` server stops the OS thread scheduler timer from running, effectively locking it in as the only thread that can run
1. Set clean suspend marker
1. Send the power-off command.
1. busy-wait

### Resume process
1. Power on
1. Check if clean suspend marker; if no, do cold boot. Either way, zero out the marker.
1. Restore MMU state
1. Flip the bit on the "resume" hardware register
1. Resume kernel into TID/PID noted by the `susres` process. This should be the thread that is just polling a "resume" hardware register.
1. The `AtomicBool` that gates the `execution_gate` is flipped, thus unblocking the `execution_gate`
1. All the blocking scalars from the `SuspendReady` call are unblocked. This allows thread execution to resume, at which point servers restore their hardware registers.
1. Execution resumes as normal.

## Peripherals that could delay suspend
* I2C - split transactions in progress
* Audio - currently playing audio buffer
* Engine25519 - currently computing, plus microcode/computation state
* SHA - currently computing, plus digest state
* AES - CPU AES registers?
* Memlcd - redraw in progress
* SPINOR - erase/program in progress
* JTAG - eFuse operation in progress
