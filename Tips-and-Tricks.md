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

### Run GDB

GDB works on Xous, both from Renode and on real hardware.

See ["Debugging Programs"](https://betrusted.io/xous-book/ch03-04-debugging-programs.html) in the Xous book.

* This does require a custom firmware build with GDB support. It is not on by default for security reasons.
* Pay attention that thread IDs in GDB are different from those in Xous.
* You can only attach to one process at a time with GDB.
* Debugging real hardware requires a [Pi-HAT and debug cable attachment](https://github.com/betrusted-io/betrusted-wiki/wiki/Updates-for-Advanced-Users#installing-the-cable).