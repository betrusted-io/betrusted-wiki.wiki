# Intro
Firmware signing is all the rage. Everyone's doing it, so we are too.

However, let's be clear on our objectives before we get into it too far. Here is what we hope to achieve with firmware signing:

* Verify that the most vulnerable "code at rest" has not been tampered with.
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


