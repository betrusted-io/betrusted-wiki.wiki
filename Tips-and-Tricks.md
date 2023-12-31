### Code Samples

* checkout the `README.md` in `apps/ball` `apps/hello` and `apps/repl`
* numerous basic commands in `services/shellchat/src/cmsd/*.rs`
* modals in `services/modals/src/tests.rs`
* tls in `libs/tls/src/cmds.rs` 

### `xtask` Switches of Note

* `--no-verify` will disable verification of crates downloaded from `crates.io` against the source code. Useful for when you are updating a crate that is sourced from `crates.io`
* [`Cargo.toml`](https://github.com/betrusted-io/xous-core/blob/7eabf2b495bcc08cff906b9540ab47196d5e0ce8/Cargo.toml#L182-L193) contains numerous commented out `patch` options to configure the build to refer to local source instead of `crates.io`
* `--gdb-stub` adds GDB support
* `--no-timestamp` will suppress timestamping. Can improve build times and/or aid with reproduceable builds on the same build host.
* `generate-locales` is required after any change to any `i18n.json` file.

### Turn on Debug Logs

Almost every server has a line [similar to this](https://github.com/betrusted-io/xous-core/blob/7eabf2b495bcc08cff906b9540ab47196d5e0ce8/services/net/src/main.rs#L148) near the top of `main`:

```rust
fn main() -> ! {
    log_server::init_wait().unwrap();
    log::set_max_level(log::LevelFilter::Info);
    log::info!("my PID is {}", xous::process::id());
```

Change `log::set_max_level` to `log::LevelFilter::Debug`. In most servers, this will cause the current message code to be printed to the debug console.

* You can call `log::set_max_level` at any time. Use this to your advantage if you are getting too much debug spew, by wrapping the region of interest in a call that toggles to `Debug` and then back to `Info` when leaving the region.
* There is an even more verbose level, `Trace`, that can be configured as well
* Remember that `lib` code runs in the space of your server, so any `log` calls in the `lib` stubs will also be affected by the configuration of the logging level in your server.

### Access logs on Precursor hardware

You can connect your PC to Precursor with a usb cable and use a terminal emulator to input with the PC keyboard and read logs real-time.

* connect Precursor with usb cable
* **shellchat:** `usb console`
* **linux cli:**
    * the current user will need to belong to the `dialout` group
    * **mincom:** use `minicom -s` to configure `Serial Device : /dev/ttyACM0` `Hardware Flow Control : No` `Add carriage return : Yes` and then `Save setup as dfl`. Start mincom with `mincom` and quit with `ctrl-A q enter`


### Run GDB

GDB works on Xous, both from Renode and on real hardware.

See ["Debugging Programs"](https://betrusted.io/xous-book/ch03-04-debugging-programs.html) in the Xous book.

* This does require a custom firmware build with GDB support. It is not on by default for security reasons.
* Pay attention that thread IDs in GDB are different from those in Xous.
* You can only attach to one process at a time with GDB.
* Debugging real hardware requires a [Pi-HAT and debug cable attachment](https://github.com/betrusted-io/betrusted-wiki/wiki/Updates-for-Advanced-Users#installing-the-cable).

### Analysis Tools

* [analyze-bloat.sh](https://github.com/betrusted-io/xous-core/blob/main/analyze-bloat.sh) will generate annotated assembly listings of every file. It does add symbols to the binaries, which changes their size. If you want assembly listings without symbols (which lines up with actual hardware) see the script for examples of how to generate the listings.
* [backalyzer](https://github.com/betrusted-io/xous-core/blob/main/tools/backalyzer.py) can dump the entire PDDB contents, given the cryptographic keys for your PDDB and a backup image.

### Unicode characters available
[README](https://github.com/betrusted-io/xous-core/blob/main/services/graphics-server/src/blitstr2/codegen/src_data/README.md) [latin](https://github.com/betrusted-io/xous-core/blob/main/services/graphics-server/src/blitstr2/codegen/src_data/latin_tall.png) [hanzi](https://github.com/betrusted-io/xous-core/blob/main/services/graphics-server/src/blitstr2/codegen/src_data/hanzi.png) and [emoji](https://github.com/betrusted-io/xous-core/blob/main/services/graphics-server/src/blitstr2/codegen/src_data/basic_emoji.png)

