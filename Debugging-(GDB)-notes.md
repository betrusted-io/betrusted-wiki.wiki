# Figuring out what code is at what address

```
riscv64-unknown-elf-gdb target/riscv32imac-unknown-none-elf/release/<servername>
```
then inside GDB (run locally) do
```
list *0x1a6e2"
```
Replace the hex number with the instruction offset.

