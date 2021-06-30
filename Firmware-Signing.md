# Intro
Firmware signing is all the rage. Everyone's doing it, so we are too.

However, let's be clear on our objectives. Here is what we hope to achieve with firmware signing:

* Provide a mechanism to verify that "code at rest" (that is, code stored in nonvolatile memory in between boots) is intact.
* Empower those who have built their device from source to self-sign and provision a full-strength chain of trust which is no stronger than their protocol to keep a private key safe.
* Enable users of third-party distros to have a degree of assurance that updates from third parties have arrived intact

Here is what we will _not_ achieve with firmware signing:

* A "one-stop-shop" to assist with the delegation of important trust decisions.
* A central arbiter of what is trustworthy, or what is not.

# Hardware Root of Trust

Reading [How Does Precursor Get to the Reset Vector?](https://github.com/betrusted-io/betrusted-wiki/wiki/How-Does-Precursor-Get-to-the-Reset-Vector%3F) will help make sense of this page. We're not going to recap it here.

Fundamentally, the root of trust in a Precursor device is the 256-bit "eFuse AES key" that can be burned into the fuses of the FPGA. This mechanism is intrinsic to the FPGA's fixed silicon. The 256-bit AES key secures the bitstream that defines Precursor's CPU, including its initial ROM image, which holds any public keys used to verify the downstream firmware.

## Key Limitations

- If one has significant concerns that their device could be physically compromised, this has [significant limitations](https://github.com/betrusted-io/jtag-trace#wbstar-starbleed-exploiting).
- Devices are shipped with the `null` key (all 0's)
- The system is designed to allow self-provisioning of a fused key, to the exclusion of all other keys. In this case, if user loses the fused key, the device may be irreparably bricked. Note that as of writing, the scripts to do this have yet to be written, but all the hardware primitives are implemented and documented.
- Users may alternatively use an external device to provision a battery-backed RAM key. If the user loses the key, all the data is lost, but the device may be re-used by cutting power to the battery-backed RAM. The risk of losing the key is, however, significant; failing to keep the device charged will eventually lead to a loss of the key. Spelling it out: one should not use this as a mechanism for long-term storage of secrets of significant value (e.g. a crypto wallet).

# Boot Root of Trust

Should Precursor someday be turned into mask-defined silicon chips, the root of trust transfers to the ROM burned into the silicon itself, plus a set of public keys burned into eFuses on the silicon. This is the typical root of trust in most contemporary embedded systems, and the starting point of any substantive system architecture discussion. Therefore, one may think of the FPGA as a prototyping platform for a future mask-defined silicon implementation of a trust root that is both a hardware root of trust and a boot root of trust.

# Sources of Signatures

## Self-Signing

Key management is hard. Self-signing is a mechanism whereby the private and public key are generated and stored inside the device. The private key is typically protected with a supplemental factor, such as a password, provided by the user. In this situation, the keys are never disclosed.

Self-signing is a tool that can provide some assurance that code, initially provisioned in a trusted environment, has not been later tampered with. It's not useful for checking that code from remote sources is authentic.

Precursor provides for a self-signing key pair, which can be used by any stage of the process to generate a signature that can be used to validate the integrity of code-at-rest.

## Devkey Signing

Precursor is primarily a development platform. Code changes are expected all the time, and signing updates is hard. However, we would like to avoid providing one boot path where there are no signatures, and another with signatures.

Instead, we provide one "well-known" signature, where the public and private key pair is baked into the root repository for everyone to use, which is used to sign firmware artifacts so that the code verification paths are always exercised, even during development. 

A hardware feature is added to the display of Precursor, where a permanent, single-pixel wide strikethrough is applied to the status bar on devices that are booted off of developer keys. The strikethrough is added by the hardware framebuffer logic, and cannot be turned off once activated. This provides a clear UX cue that the current firmware has not been attested to by a third-party entity. 

Of course, a malicious kernel could upload an FPGA configuration that eliminates the strike-through feature. However, this would not be possible for users that have fused their FPGAs with a unique AES key and forced boot only from images that have been encrypted with this key. This scenario is useful for developers who are primarily working at the kernel/loader level, but rarely update the FPGA. 

## Third Party Signing

An extra key slot is provided in the key store for a third party public key. During the boot process, the Boot ROM does a signature check on the loader as follows:

1. verify that third party key != dev key. If they are identical, flag a dev boot.
2. check loader with third party key. If there is a match, flag a clean boot, and skip to the self-signing check.
3. Check that dev key boots have not been disabled; if they have been, display an error condition and idle the device in a mode that can accept a firmware update.
4. If the third party key does not check out, attempt to validate with the dev key. If it checks out, skip to the self-signing check.
5. If nothing checks out, display an error condition and idle the device in a mode that can accept a firmware update.
6. If the self-signing key is not 0, the loader is also checked against the self-signing key. If it checks out, or self-signing is 0, load the loader and run it. If it fails, display an error condition. This failure is unrecoverable, as at this point, the self-signing key is inaccessible; the ROM must be re-imaged using a failsafe burning procedure. However, if the device is _also_ fused to boot using the eFuse AES key _and_ the eFuse key is lost, then the device is effectively a brick, and unrecoverable.

