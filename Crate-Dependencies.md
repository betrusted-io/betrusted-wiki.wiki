These version number updates are now handled by `publish.py` with the `-x` or `-u` combined with `-b` option:

(only if utralib changes: svd2utra, utralib)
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
