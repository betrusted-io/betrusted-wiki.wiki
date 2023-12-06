#### Turn on Debug Logs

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
