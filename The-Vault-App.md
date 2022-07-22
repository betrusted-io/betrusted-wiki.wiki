The Vault app can manage U2F/FIDO2, TOTP, and conventional passwords, all from a single UX, and in a plausibly deniable manner.

When the Vault app is launched, you can plug your Precursor into a host PC, and use it as a U2F or FIDO2 authentication token. Unlike a typical security key, you can see a description of what you’re authenticating:

[[images/fido-credential.jpg]]

You can also see the list of U2F credentials that are stored inside your device:

[[images/fido-list.jpg]]

You can use the `F1`-`F3` hot keys below the screen to switch between Vault modes. `F2` brings you to the TOTP mode:

[[images/totp-list.jpg]]

And `F3` brings you to the classic password manager:

[[images/password-list.jpg]]

In each of these modes, you can select and edit the credentials on the device, like so:

[[images/password-example2.jpg]]

Here, you can see how each password record has a descriptive name (“demo password”), the username (“bunnie”), the password itself, and a note field where I can keep track of any special characteristics for the password (“this line is for notes”).

The password manager can also help you create a strong password with the help of Precursor’s built-in TRNG. It has basic configuration options for things like the length of the password, and if the password should include symbols, numbers, and/or upper case characters.

[[images/menu-example.jpg]]

The Vault also features “Autotype”: if your device is connected to your host via USB, it will appear as a keyboard when the Vault app is active. Precursor can then send virtual key-strokes to automatically fill in a password or OTP with the push of a button. This way, you never actually have to see or type any passwords yourself; so long as you have your Precursor plugged into the host machine, your passwords are just a couple button presses away.

You can also see from this menu that “secret bases” (bases being the plural of basis) are explicitly supported by the Vault app, thanks to the [Plausibly Deniable DataBase](https://www.bunniestudios.com/blog/?p=6307) (PDDB) built into Xous. The structure of the PDDB is a subject for a whole other post, but in a nutshell secret bases are database overlays that can hide credentials in a plausibly deniable fashion. By keeping sensitive credentials in a secret basis, you can safely share only the credentials that are currently visible with friends, colleagues, or even law enforcement. The locked credentials are untraceable: even if a full forensic dump is made of the device’s contents without your permission, it is hard to prove the existence or non-existence of secrets beyond the ones you have chosen to reveal to the party in possession of your device. To this end, the "Unlock secret Basis" menu item is _always_ present, even if there are no secret bases on the device.


***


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