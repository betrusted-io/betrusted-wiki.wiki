The order of dependencies, for updating version to crates.io is:

- xous-rs
- kernel
   - two locations, special syntax because of optional dependencies
- xous-ipc
- api/xous-api-log
- api/xous-api-names
- api/xous-api-susres
- api/xous-api-ticktimer
- services/xous-* (any order)

Update version numbers in:
- xtask/src/verifier.rs
- locked packages for remote builds in xtask/src/main.rs
  - don't forget to update the api references in the remote packages
