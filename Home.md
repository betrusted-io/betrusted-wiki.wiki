# Get Started

For help, you can open a [github issue](https://github.com/betrusted-io/betrusted-wiki/issues) in the appropriate repo, or [join the Matrix chat](https://matrix.to/#/#precursor.dev:matrix.org).


## First - Update Your Precursor Device

* [Update](https://github.com/betrusted-io/betrusted-wiki/wiki/Updating-Your-Device) your device using the Precursor Updater. Out-of-box Precursors have an ancient version of Xous.
* For those with a limited edition Precursor: [How to Assemble a Limited Edition (Video)](https://vimeo.com/676415520/51f9df8439)


## Next - Set up Security
* [Inspect your mainboard](https://github.com/betrusted-io/betrusted-wiki/wiki/Inspecting-Your-Mainboard#trusted-domain-point-by-point)
* [Set up passwords](https://github.com/betrusted-io/betrusted-wiki/wiki/Initializing-Root-Keys) on "factory new" devices, by selecting the item from the main menu, or following the prompts at boot
* (Optional) [Burn Battery-Backed RAM keys](https://github.com/betrusted-io/betrusted-wiki/wiki/FAQ:-FPGA-AES-Encryption-Key-(eFuse-BBRAM)#how-do-i-externally-provision-my-device), aka your "backup key".
* (Optional) [Backup](https://github.com/betrusted-io/betrusted-wiki/wiki/Backups) your data. Recommended if you use BBRAM keys, since they are volatile.

### After these steps, your basic Precursor is be ready to be used.
* [Factory reset](https://github.com/betrusted-io/betrusted-wiki/wiki/Factory-Reset) - if you forget your login password or want to dispose of or resell your device

## Installing Additional Apps
* Out of the box, the basic firmware image for Precursor comes with `shellchat` and `vault` apps. 
* [Apps](https://github.com/betrusted-io/xous-core/tree/main/apps) are statically loaded programs, linked into the firmware image.
* To add additional apps, [build a custom firmware image](https://github.com/betrusted-io/betrusted-wiki/wiki/Custom-Firmware-Images) and load it onto your Precursor.


### Currently Available [Apps](https://github.com/betrusted-io/xous-core/tree/main/apps) include:

* [Shellchat](https://github.com/betrusted-io/betrusted-wiki/wiki/Shellchat-Commands) - the default app when you power on.
* [Vault](https://github.com/betrusted-io/betrusted-wiki/wiki/The-Vault-App) - a physical password vault. Make, store, and autotype passwords; generate TOTP codes; and perform FIDO2/U2F authentication. Perhaps the only hardware FIDO token with secure backups.
* [Matrix client](https://github.com/betrusted-io/xous-core/tree/main/apps/mtxcli) - a simple Matrix chat application.
* [Mtxchat](https://github.com/betrusted-io/xous-core/tree/main/apps/mtxchat) - next-gen matrix client, currently WIP.
* [Transientdisk](https://github.com/betrusted-io/xous-core/tree/main/apps/transientdisk) - present a 1.44MiB RAM drive to a host over USB. Contents are cleared when the app is closed, or the device is put to sleep. Useful for transferring secret keys over short distances.

## Reminder: Backup your Precursor.
* [Backups](https://github.com/betrusted-io/betrusted-wiki/wiki/Backups) - the thing you think you'll never need. Until you do.  Highly recommended.

# Writing code for Xous (and Precursor)

## Running the emulator
* Run `cargo xtask run`, and it will pop up a "host-mode" emulated version of Precursor.
* To add additional apps other than the default, add them after `run`, like `cargo xtask run hello ball` (will build and add both the `hello` and `ball` apps)
  * check `cargo xtask --help` for the full list of commands and options.
  * Hosted emulator uses `Home` (`Fn+⬅` on Mac) for the center key on the Precursor device, use this button when navigating within the emulator.

## Build troubleshooting
  * If you get a build error, try updating to the latest rust with `rustup update`
  * If you have updated `rust` or have tinkered with `std` on your system, you can re-install the `xous` target with `cargo xtask install-toolkit --force`, and then run `rm -r target` to force remove stale build files.
  * You may also need to install some additional libraries, such as `libxkbdcommon-dev`.
  * Xous has generally been tracking the latest stable Rust toolchain, so if your build isn't working, try updating to the latest stable Rust, or if there was just a release, try one version before the latest version. Alternatively, you can check the [CI logs](https://ci.betrusted.io/view/Enabled/job/xous-kernel/lastStableBuild/console) for the version used in the last stable build, by searching for `rustc --version` in the log.
    - To set the toolchain version, run `rustup override set 1.64` (or which ever version you're trying to target).
    - Arch Linux users: [Hoverbear has written a guide](https://hoverbear.org/blog/exploring-xous/) for setting up Xous on Arch Linux!

  
## Making your own app

### Reference Apps
  * [`repl` app demo](https://github.com/betrusted-io/xous-core/blob/main/apps/repl/README.md) is the starting point for users who want to interact with their device by typing commands. This demo leverages more of the Xous UX built-in frameworks.
  * [`ball` app demo](https://github.com/betrusted-io/xous-core/blob/main/apps/ball/README.md) is the starting point for users who prefer to run close to the bare iron, getting only key events and a framebuffer for crafting games and bespoke apps.
  
### Ready to add your own app?
  * Please refer to the [manifest.json](https://github.com/betrusted-io/xous-core/blob/main/apps/README.md) documentation for integration notes.
  * :warning: hosted mode is literally Xous running on your local host, which means it supports more features than Xous on native hardware:
    * We do not have `tokio` support planned anytime soon.
    * We do not have `File` support in Xous; instead, we have the `pddb`.
    * `Net` support in actively in development and we hope to have fairly robust support for `libstd` `Net` but, note that `socket2` crate (which is not part of Rust `libstd`) does *not* recognize Xous as a supported host.
  * It is recommended to try compiling your configuration for a real hardware target or Renode early on to confirm compatibility, before doing extensive development in hosted mode.
  * Currently, the only hardware implementation of the project referenced in this repo is the [Precursor](https://precursor.dev) device. If you port Xous to a new platform, please reference the target right here in this wiki!
  * For how to implement localized strings, please see the [locales readme](https://github.com/betrusted-io/xous-core/blob/main/locales/README.md).

### Getting past Hello World
* [Xous Book](https://betrusted.io/xous-book/) Xous API docs, structure, etc.
* [Jargon](https://github.com/betrusted-io/betrusted-wiki/wiki/Jargon): Confused by terms like SoC and EC? You're not alone.
* [Tips and tricks](https://github.com/betrusted-io/betrusted-wiki/wiki/Tips-and-Tricks) stuck on a bug? Look here.
* [Build the SoC from Scratch](https://github.com/betrusted-io/betrusted-wiki/wiki/SoC:-Built-It-From-Scratch)

***

# In Depth
Organized, roughly, from top of the stack and drilling into the hardware.

### Xous: Applications
* [App manifest](https://github.com/betrusted-io/xous-core/tree/main/apps#readme) and adding apps
* [GDB](https://github.com/betrusted-io/betrusted-wiki/wiki/GDB-on-Xous) is available with a custom-built kernel using the argument `--gdb-stub`. GDB is mainly tested for the Renode target; it should work for "real" hardware as well but it is not as well tested.

### Xous: OS Services
* [Xous API](https://github.com/betrusted-io/xous-core/blob/main/API.md) documentation and examples
  - [Messaging Idoms](https://betrusted.io/xous-book/ch07-02-caller-idioms.html) is the starting point for common idioms on talking to Xous services.
  - [Modals](https://betrusted.io/xous-book/ch08-01-modals.html) API is the starting point for interactive UX elements.
* [Xous Book](https://betrusted.io/xous-book/) is gradually coming together
* [Services](https://github.com/betrusted-io/xous-core/blob/main/services/README.md) describes the various servers that compose the services provided by the Xous microkernel.
* [Push Events](https://betrusted.io/xous-book/ch07-05-asynchronous.html)
* Graphical Abstraction Manager (GAM) [architecture](https://github.com/betrusted-io/xous-core/tree/main/services/gam); [applications guide](https://betrusted.io/xous-book/ch08-01-modals.html)
* [xous-names](https://betrusted.io/xous-book/ch07-01-xous-names.html) Name resolution for server IDs
* [Localization](https://github.com/betrusted-io/xous-core/blob/bunnie-dev/locales/README.md)
* [PDDB](https://betrusted.io/xous-book/ch09-00-pddb-overview.html) Plausibly Deniable DataBase for deniable data storage of secrets. Also see  [this blog post](https://www.bunniestudios.com/blog/?p=6307) for an overview. 
* [PDDB path conventions](https://github.com/betrusted-io/xous-core/wiki/PDDB-Path-Conventions) for `libstd` integration.
* [Boot flow](https://github.com/betrusted-io/betrusted-wiki/wiki/Boot-Flow) specification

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
* [SoC block diagram](https://github.com/betrusted-io/betrusted-soc#readme) is embedded in the README for the SoC
* [EC register set](https://ci.betrusted.io/betrusted-ec/doc/) / generated from [EC Litex Design Source](https://github.com/betrusted-io/betrusted-ec/blob/main/betrusted_ec.py)
* [Hardware design files](https://github.com/betrusted-io/betrusted-hardware) PDFs of schematics are in the "mainboard-*" directories

### TRNG Chronicles
* [Physics and electrical design](https://betrusted.io/avalanche-noise) of the external Avalanche generator
* Notes on [Characterization](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-characterization) and debugging of raw sources
* [On-line health monitoring](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-Online-Health-Monitors)
* [Post-Generation Conditioning](https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-Data-Conditioning) with ChaCha

### Audit Trail
* [crate-scraper](https://github.com/betrusted-io/crate-scraper) is the beginning of a tool that helps with audit trails. It saves all the source code derived from `crates.io` to build Xous, and collates all the `build.rs` files into a [single mega-file](https://github.com/betrusted-io/crate-scraper/blob/main/builds.rs) for faster manual inspection.

### Meta-Issues
* [imports](https://github.com/betrusted-io/xous-core/tree/main/imports) How imported repositories that are not yet stand-alone crates are managed
* [Emulation](https://github.com/betrusted-io/xous-core/tree/main/emulation)
* [Tools](https://github.com/betrusted-io/xous-core/tree/main/tools) Helper tools to build bootable images
* [Converting Wiki Pages](https://github.com/betrusted-io/betrusted-wiki/wiki/Going-from-ODT-to-Github-Wiki) from ODT to Markdown
* [Release checklist](https://github.com/betrusted-io/betrusted-wiki/wiki/Release-Checklist)
* [Updating Crates](https://github.com/betrusted-io/betrusted-wiki/wiki/Crate-Dependencies) order of crates to update to crates.io when making changes

***

# External Talks and Papers

* [RISC-V International](https://www.youtube.com/watch?v=Ift4Pt7WJCI) Seattle RISC-V Group Betrusted Progress Call
* [36c3](https://www.youtube.com/watch?v=Hzb37RyagCQ) Introducing the core principles that motivate the hardware architecture
* [LCA20](https://www.youtube.com/watch?v=_pIr3Q7gqNI) Evolution and planning of the overall project, including software layers
* [FOSSNORTH20](https://www.youtube.com/watch?v=w8BA6_9HCzk) Precursor overview talk
* [Precursor SoC Tour](https://www.bunniestudios.com/blog/?p=5971)
* [Precursor Mainboard tour](https://www.bunniestudios.com/blog/?p=5942)
* [Other Precursor posts](https://www.bunniestudios.com/blog/?cat=71) hardware security evaluation, braille keyboard, hackability, mechanical and PCB design aspects.
* [Precursor + Renode](https://xobs.io/precursor-and-renode/), [Multi-device emulation](https://antmicro.com/blog/2022/03/precursor-developing-advanced-products-with-renode/)
* [Boot to root in one hour](https://player.vimeo.com/video/677854277?h=8ad58eece9)

## Other Documents of Interest

* [Spartan 7 JTAG](https://github.com/betrusted-io/betrusted-wiki/wiki/Spartan7-JTAG-Notes) notes on the eFuse structure (for self-provisioning of security keys)
* [HCI target rationale](https://betrusted.io/hci-rationale/).
* [Hardware systems architecture analysis](https://betrusted.io/betrusted-architecture/) for details on the analysis that lead us to our current architectural constraints.
* [Betrusted development plan](https://betrusted.io/dev-plan/) a now largely historical document that outlined schedule and overall development plan.

***

# Acknowledgments
This project is funded in part through the NGI0 PET Fund, a fund established by [NLnet](https://nlnet.nl/PET) with financial support from the European Commission's [Next Generation Internet](https://ngi.eu/) programme, under the aegis of DG Communications Networks, Content and Technology under grant agreement No 825310.