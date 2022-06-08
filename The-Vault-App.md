The Vault app is an end user application that plans to deliver the following functions:

- [x] U2F/FIDO2 authentication via USB
- [ ] U2F/FIDO2 credential management
- [ ] TOTP authenticator
- [ ] Password database & entry via emulated keyboard over USB HID

## U2F/FIDO2 Functionality

U2F/FIDO2 functionality is both a passive feature and a (planned) interactive feature of the app.

Just installing the app image in Xous will cause the device to respond as an authentication token via USB when plugged into a host computer. UX pop-ups will alert the user of authentication events that require user permission.

The U2F/FIDO2 functionality is implemented with a port of the Google OpenSK reference code. Because Xous diverges quite heavily from their reference Tock base, the code is vendored into Xous. The base commit is f2496a8e6d71a4e838884996a1c9b62121f87df2 off of https://github.com/google/OpenSK.

As of June 2022 this feature is released. There are some minor issues with compatibility, please see [this issue](https://github.com/betrusted-io/xous-core/issues/177) for tracking.

The interactive feature of the app will be U2F/FIDO2 credential management. This will allow users to browse what credentials are on their device, and to delete unwanted credentials. As of June 2022 this feature is still being planned.

### Testing U2F/FIDO2 Functionality

Compliance testing is done using the Google CTAP2 test suite. [We have forked](https://github.com/betrusted-io/CTAP2-test-tool) the test suite for debugging and better automation purposes.

Here is the test setup:

- Device image built with the "autotest" feature enabled in the "vault" app.
- Precursor device plugged into a Raspberry Pi, with the serial console enabled
- Precursor device is booted and the PDDB unlocked, and the autotest warning dialog box dismissed.
- The Raspberry Pi runs this command: `netcat -k -u -l 6502 > /dev/ttyS0` This causes any packets arriving on port 6502 to be redirected to the serial console, which effectively "hits the keyboard".
- A test host running [our branch](https://github.com/betrusted-io/CTAP2-test-tool) of the CTAP2 test tool. (Note to bunnie: this is currently on the i3 NUC)
- The Precursor device is plugged into the test host via USB
- The test host start the test by executing `run.sh` in the CTAP2-test-tools directory
- At this point, the test should almost fully automatically progress, except for one point where a physical unplug of the cable is required in order to pass a test that confirms ephemeral cryptographic state is reset upon an unplug of the device.

Here is [the latest test report](https://github.com/betrusted-io/CTAP2-test-tool/blob/main/results/summaries/Precursor_4cb5ce5458c85c.md).