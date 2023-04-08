
## Building

To build, add `gdb-stub` to the list of features:

```
cargo build \
    --release \
    --target riscv32imac-unknown-xous-elf \
    --package xous-kernel \
    --features "renode gdb-stub"
```

Then load the kernel into an image onto the target device.

## Usage

To use, attach gdb to the serial port. For example, to debug the ticktimer, you might run:

```
$ riscv-none-elf-gdb \
    -ex 'tar ext \\.\COM43' \
    -ex 'attach 2' \
    target/riscv32imac-unknown-xous-elf/release/xous-ticktimer
```

This will load the `xous-ticktimer` ELF file, then attach to the GDB server running on the serial port connected to COM43, then attach to process ID 2.

You will then be able to use normal GDB commands to inspect memory, single-step, add breakpoints, and switch threads.

## Useful commands

The `info thr` command will list current threads. You may then switch threads with e.g. `thr 4` to switch to thread 4.

The `x` command can be used to examine arbitrary memory.

`b` is used to insert breakpoints. Note that breakpoints are accomplished by replacing instructions in memory with `c.ebreak` instructions, so debugging does not work with XIP processes.

`c` will continue execution, and `Control-C` will pause execution.

`stepi` will single-step assembly execution.

You may switch processes with `attach [PID]`

## Debugging and servers

When a process is under debug, messages will queue up. Interrupts are masked, and the process is paused.

When you `continue` a process under debug, it is unpaused, interrupts are re-enabled, and messages are delivered.

## Renode fixes

When running this under Renode, a very recent copy (from April 2023 or later) is required. This also requires adjustments to the simulation models, which are included in this patchset.