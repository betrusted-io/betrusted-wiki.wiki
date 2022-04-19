This is the release checklist (when creating a new tagged minor revision):

## Prepping the release
- No warnings in hosted, renode, or hardware builds
- All CI tests passing
- Update tag on EC, rebuild, tag & push
- Update tag on SoC, rebuild, tag & push
- Absorb SoC artifact into xous-core; rebuild, tag & push

## Testing the release
- Simple proof-of-run in hosted mode
- Simple proof-of-run with Japanese locale in hosted mode
- Simple proof-of-run in renode
- Simple proof-of-run with text-to-speech enabled on hardware
- Updating tests:
  - Provision unit with previous "stable" image, and update successfully to the new tag.
  - Burn image set to the factory tester, and confirm it works with a `newify` unit
  - Run the OQC factory test
  - `newify` unit then load 0.9.6 (backer-shipped code); and update to the new tag directly.
- Functionality tests:
  - Check version reports
  - Check audio
  - Check vibe
  - Format PDDB
  - Provision wifi
  - Test `net server`, `net tcpget`, time, and ping
  - Run suspend/resume loop for 50 cycles minimum without failure
