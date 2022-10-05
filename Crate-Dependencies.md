The order of dependencies, for updating version to crates.io is:

- xous-rs
- kernel (has special syntax for xous-rs)
- xous-ipc
- api/xous-api-log
- api/xous-api-names
- api/xous-api-susres
- api/xous-api-ticktimer
- services/xous-* (any order)

Update version numbers in:
- xtask/src/verifier.rs
- locked packages for remote builds in xtask/src/main.rs