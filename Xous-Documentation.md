# DEPRECATED

this has been moved to the [wiki home page](https://github.com/betrusted-io/betrusted-wiki/wiki)

# DEPRACATED CONTENT BELOW

A lot of Xous documentation is happening in the form of README.md files in the relevant subdirectories. This page tries to create a single place where all the relevant README.md's are linked for easy searching.

### Microkernel Core
* [Quickstart](https://github.com/betrusted-io/xous-core/) is on the main page
* [Memory layout](https://github.com/betrusted-io/xous-core/blob/hardware/docs/memory.md)
* [Processes](https://github.com/betrusted-io/xous-core/blob/hardware/docs/processes.md)
* [Syscalls](https://github.com/betrusted-io/xous-core/blob/hardware/docs/syscalls.md)
* [Startup Sequence](https://github.com/betrusted-io/xous-core/blob/hardware/docs/startup.md)
* [Boot arguments](https://github.com/betrusted-io/xous-core/blob/hardware/docs/arguments.md)
* [Loader](https://github.com/betrusted-io/xous-core/tree/hardware/loader) Stage 1 loader for the kernel

### OS Services
* [Services](https://github.com/betrusted-io/xous-core/tree/hardware/services) describes the various servers that compose the services provided by the Xous microkernel. Note: this link should be updated to point to the `master` branch once these docs are merged.
* [Push Events](https://github.com/betrusted-io/xous-core/wiki/Push-Events-and-Listeners)
* [GAM](https://github.com/betrusted-io/xous-core/tree/hardware/services/gam) Graphical Abstraction Manager
* [xous-names](https://github.com/betrusted-io/xous-core/tree/hardware/services/xous-names) Name resolution for server IDs

### Hardware Abstractions
* [UTRA](https://github.com/betrusted-io/xous-core/tree/master/svd2utra) Hardware register access abstraction for Xous
* [Peripheral access conventions](https://github.com/betrusted-io/xous-core/wiki/Peripheral-Access-Conventions) Goals for hardware register abstractions
* [COM](https://github.com/betrusted-io/betrusted-wiki/wiki/Embedded-Controller-(EC)-COM-Protocol) Protocol between the embedded controller (EC) and the main SoC

### Hardware Documentation
* [SoC register set](https://ci.betrusted.io/betrusted-soc/doc/index.html)
* [EC register set](https://ci.betrusted.io/betrusted-ec/doc/)
* [Hardware design files](https://github.com/betrusted-io/betrusted-hardware) PDFs of schematics are in the "mainboard-*" directories

### Meta-Issues
* [imports](https://github.com/betrusted-io/xous-core/tree/hardware/imports) How imported repositories that are not yet stand-alone crates are managed
* [Emulation](https://github.com/betrusted-io/xous-core/tree/hardware/emulation)
* [Tools](https://github.com/betrusted-io/xous-core/tree/hardware/tools) Helper tools to build bootable images
