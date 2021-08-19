# Get Started

## Update Your Device
* [Updating](https://github.com/betrusted-io/betrusted-wiki/wiki/Updating-Your-Device) your device.
* [Bleeding-edge binaries](https://ci.betrusted.io/latest-ci/) can be found at the CI server. Use at your own risk.
* Stable binaries are still a WIP.

## Setting up Security
* [Initialize Root Keys](https://github.com/betrusted-io/betrusted-wiki/wiki/Initializing-Root-Keys) on "factory new" devices, by selecting the item from the main menu. If you don't see this option but instead you see "Install Gateware Update", this means someone has already setup the root keys on the device.
* (Optional) [Burn Battery-Backed RAM keys](https://github.com/betrusted-io/betrusted-wiki/wiki/FAQ:-FPGA-AES-Encryption-Key-(eFuse-BBRAM)#how-do-i-externally-provision-my-device) Note: do not use this if you plan to store long-term secrets on the device. As the name implies, these keys are lost if you forget to charge your device -- and all the secrets within. This path is mainly for developers looking to test the self-provisioning code, or for users with secrets that require a self-destruct mechanism. The eFuse path -- an indelible key -- will be finalized after production is run, and we have more sacrificial units with which to test.

## Hello World!
* You will need Rust >=1.54
* One should be able to run `cargo xtask run` after cloning `xous-core`, and it will pop up a "host-mode" emulated version of Precursor.
  - You should be prompted to install the `xous` target; if this fails, you can follow [these instructions](https://github.com/betrusted-io/rust#readme). 
  - You may also need to install some additional libraries, such as `libxkbdcommon-dev`, depending upon your local config.
* [Adding a `shellchat` command](https://github.com/betrusted-io/xous-core/blob/main/services/shellchat/README.md) is a good starting point for newcomers to Xous.
* [Jargon](https://github.com/betrusted-io/betrusted-wiki/wiki/Jargon): Confused by terms like SoC and EC? You're not alone.

### Getting past Hello World
* [Xous v0.8](https://github.com/betrusted-io/xous-core/blob/main/RELEASE-v0.8.md#xous-08-messaging-api-in-practice) API documentation and examples
* [Build the SoC from Scratch](https://github.com/betrusted-io/betrusted-wiki/wiki/SoC:-Built-It-From-Scratch)

***

# In Depth
Organized, roughly, from top of the stack and drilling into the hardware.

### Xous: OS Services
* [Xous v0.8 API](https://github.com/betrusted-io/xous-core/blob/main/RELEASE-v0.8.md#xous-08-messaging-api-in-practice) documentation and examples
* [Services](https://github.com/betrusted-io/xous-core/blob/main/services/README.md) describes the various servers that compose the services provided by the Xous microkernel.
* [Push Events](https://github.com/betrusted-io/xous-core/wiki/Push-Events-and-Listeners)
* [GAM](https://github.com/betrusted-io/xous-core/tree/main/services/gam) Graphical Abstraction Manager
* [xous-names](https://github.com/betrusted-io/xous-core/tree/main/services/xous-names) Name resolution for server IDs
* [Localization](https://github.com/betrusted-io/xous-core/blob/bunnie-dev/locales/README.md)

### Xous: Microkernel Core
* [Quickstart](https://github.com/betrusted-io/xous-core/) is on the main page
* [Memory layout](https://github.com/betrusted-io/xous-core/blob/main/docs/memory.md)
* [FLASH layout](https://github.com/betrusted-io/xous-core/blob/main/docs/flash.md)
* [Processes](https://github.com/betrusted-io/xous-core/blob/main/docs/processes.md)
* [Syscalls](https://github.com/betrusted-io/xous-core/blob/main/docs/syscalls.md)
* [Startup Sequence](https://github.com/betrusted-io/xous-core/blob/main/docs/startup.md)
* [Boot arguments](https://github.com/betrusted-io/xous-core/blob/main/docs/arguments.md)
* [Loader](https://github.com/betrusted-io/xous-core/blob/main/loader/README.md) Stage 1 loader for the kernel
* [Suspend/resume](https://github.com/betrusted-io/betrusted-wiki/wiki/Suspend-Resume)

### Pre-Boot & Security
* [What happens before boot?](https://github.com/betrusted-io/betrusted-wiki/wiki/How-Does-Precursor-Get-to-the-Reset-Vector%3F) fills in the details of everything that happens before the first instruction gets run.
* "[Secure Boot](https://github.com/betrusted-io/betrusted-wiki/wiki/Secure-Boot-and-KEYROM-Layout)" and key ROM layout
* [eFuse/BBRAM FPGA key](https://github.com/betrusted-io/betrusted-wiki/wiki/FAQ:-FPGA-AES-Encryption-Key-(eFuse-BBRAM)) FAQ

### Between the Software and Hardware: Hardware Abstractions
* [UTRA](https://github.com/betrusted-io/xous-core/tree/main/svd2utra) Hardware register access abstraction for Xous
* [Peripheral access conventions](https://github.com/betrusted-io/xous-core/wiki/Peripheral-Access-Conventions) Goals for hardware register abstractions
* [COM](https://github.com/betrusted-io/betrusted-wiki/wiki/Embedded-Controller-(EC)-COM-Protocol) Protocol between the embedded controller (EC) and the main SoC

### Hardware Documentation
* [SoC register set](https://ci.betrusted.io/betrusted-soc/doc/index.html) / generated from [SoC Litex Design Source](https://github.com/betrusted-io/betrusted-soc/blob/main/betrusted_soc.py)
* [EC register set](https://ci.betrusted.io/betrusted-ec/doc/) / generated from [EC Litex Design Source](https://github.com/betrusted-io/betrusted-ec/blob/main/betrusted_ec.py)
* [Hardware design files](https://github.com/betrusted-io/betrusted-hardware) PDFs of schematics are in the "mainboard-*" directories

### TRNG Chronicles
* [Physics and electrical design](https://betrusted.io/avalanche-noise) of the external Avalanche generator
* Notes on [Characterization](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-characterization) and debugging of raw sources
* [On-line health monitoring](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-Online-Health-Monitors)
* [Post-Generation Conditioning](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-Data-Conditioning) with ChaCha

### Meta-Issues
* [imports](https://github.com/betrusted-io/xous-core/tree/main/imports) How imported repositories that are not yet stand-alone crates are managed
* [Emulation](https://github.com/betrusted-io/xous-core/tree/main/emulation)
* [Tools](https://github.com/betrusted-io/xous-core/tree/main/tools) Helper tools to build bootable images
* [Converting Wiki Pages](https://github.com/betrusted-io/betrusted-wiki/wiki/Going-from-ODT-to-Github-Wiki) from ODT to Markdown

***

# External Talks and Papers

* [RISC-V International](https://www.youtube.com/watch?v=Ift4Pt7WJCI) Seattle RISC-V Group Betrusted Progress Call
* [36c3](https://www.youtube.com/watch?v=Hzb37RyagCQ) Introducing the core principles that motivate the hardware architecture
* [LCA20](https://www.youtube.com/watch?v=_pIr3Q7gqNI) Evolution and planning of the overall project, including software layers
* [FOSSNORTH20](https://www.youtube.com/watch?v=w8BA6_9HCzk) Precursor overview talk
* [Precursor SoC Tour](https://www.bunniestudios.com/blog/?p=5971)
* [Precursor Mainboard tour](https://www.bunniestudios.com/blog/?p=5942)
* [Other Precursor posts](https://www.bunniestudios.com/blog/?cat=71) hardware security evaluation, braille keyboard, hackability, mechanical and PCB design aspects.
* [Precursor + Renode](https://xobs.io/precursor-and-renode/)

## Other Documents of Interest

* [Spartan 7 JTAG](https://github.com/betrusted-io/betrusted-wiki/wiki/Spartan7-JTAG-Notes) notes on the eFuse structure (for self-provisioning of security keys)
* [HCI target rationale](https://betrusted.io/hci-rationale/).
* [Hardware systems architecture analysis](https://betrusted.io/betrusted-architecture/) for details on the analysis that lead us to our current architectural constraints.
* [Betrusted development plan](https://betrusted.io/dev-plan/) a now largely historical document that outlined schedule and overall development plan.

***

# Acknowledgments
This project is funded in part through the NGI0 PET Fund, a fund established by [NLnet](https://nlnet.nl/PET) with financial support from the European Commission's [Next Generation Internet](https://ngi.eu/) programme, under the aegis of DG Communications Networks, Content and Technology under grant agreement No 825310.