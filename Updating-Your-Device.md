# USB Method
Precursor supports firmware updates over USB, assuming you have not spoiled the base FPGA and firmware images (if you have, see the "Failsafe Method" below). 

There are two FPGAs inside Precursor. The SoC FPGA can be updated directly by USB, while the EC FPGA requires a two-stage update which is mediated by the SoC FPGA. 

## Updating the SoC FPGA

There are two components to the SoC FPGA: the gateware, and the firmware. The gateware is the FPGA bitstream itself. Re-imaging this can radically reshape the capabilities of your device, and also brick it if you do it wrong. The good news is that the gateware is not "execute in place" (XIP), in that you can update the gateware image, and it will not affect the current FPGA's operation until your next reboot. Thus if you botch the update, as long as you don't cold boot the device you can try to redo the update. On the other hand, the firmware is XIP; because you are changing "live" code, in order to update it the CPU is effectively halted and rebooted after the update. The good news is that the USB update process is entirely done using the FPGA. So long as the firmware hasn't crashed the Wishbone bus controller, you can redo the firmware update.

**Assumption**: you've got https://github.com/betrusted-io/betrusted-soc cloned, and you can build the gateware or firmware as needed, so your problem is how do you get your build onto the device. In particular, you will need a copy of the `csr.csv` file that corresponds to the *current* version of the FPGA on your device. This file tells the flasher where the updating hardware exists in your current FPGA.

**Compatibility**: these instructions have only been tested for Ubuntu Linux.

1. Install (or build) `wishbone-tool`: https://wishbone-utils.readthedocs.io/en/latest/wishbone-tool/
2. Plug your device into your computer via USB. Linux users can use `lsusb` to see a device with an entry similar to `Bus 003 Device 071: ID 1209:5bf0 InterBiometrics` to confirm it's plugged in and working correctly.
3. To flash the firmware: `sudo wishbone-tool --csr-csv $CSR_CSV --load-name $KERNEL_IMAGE --load-address 0x500000 --load-flash`, where `$CSR_CSV` is a file typically found in `build/csr.csv`, and `$KERNEL_IMAGE` is the path to your firmware image. `csr.csv` must correspond to the *current* FPGA image on your device.
4. To flash the gateware: `sudo wishbone-tool --csr-csv $CSR_CSV --load-name $FPGA_IMAGE --load-address 0x0 --load-flash`, where `$FPGA_IMAGE` is the path to the FPGA gateware. If you have burned encryption fuses on your FPGA, this gateware image may need to be encrypted to match the burned key (depending on how strict your security settings are). See https://github.com/betrusted-io/encrypt-bitstream-python for more details on bitstream encryption.

Note that after you have flashed the gateware, you need to insert a paperclip into the hole on the right hand side of the device to load it into the FPGA. Alternatively, if the new gateware didn't crash your existing firmware, you can issue commands to the EC to do the reboot cycle.

## Updating the EC FPGA

**Assumption**: you've got https://github.com/betrusted-io/betrusted-ec cloned, and you can build the gateware or firmware as needed, so your problem is how do you get your build onto the device. You will also need to have your SoC running the validation firmware image for Precursor, as Xous does not yet have the functions built into it to do the update of the EC.

1. Install (or build) `wishbone-tool`: https://wishbone-utils.readthedocs.io/en/latest/wishbone-tool/
2. Plug your device into your computer via USB. Linux users can use `lsusb` to see a device with an entry similar to `Bus 003 Device 071: ID 1209:5bf0 InterBiometrics` to confirm it's plugged in and working correctly.
3. Load the EC ROM image into the device RAM: `sudo wishbone-tool 0x40080000 --burst-source $EC_IMAGE` where `$EC_IMAGE` is the path to your fully-built EC image (typically called `bt-ec.bin`). This image is the concatenation of the gateware + firmware, and it's small enough and fast enough to upload that we always stage both.
4. *On the Precursor device*, type `ecup all` if you want to update everything, `ecup fw` to just update the firmware, and `ecup gw` if you just want to update the gateware. The update takes ~1 minute to do the "all", and the UI will go a little staccato as the system locks out events to make the update process safer.
5. Once you have burned the new FPGA image, you need to issue the `ecreset` command on the Precursor device to reset the EC and get the code and gateware to load. 

Note that the EC is *not* XIP for either gateware or firmware, and so the reset is mandatory for any changes to show up. Also note that if you bork either the fw or gw for the EC, you may not be able to update it again, and you'll have to fall back to the Failsafe Method below to recover your device.

# Failsafe Method
In the case that you have bricked your device with a bad FPGA base image, the "failsafe" method for updating a Precursor device is to insert the JTAG programming cable into the debug header, and then connect the other end of the cable into the debug Raspberry Pi hat. This is the method used to provision the devices in the factory. 

Provisioning is done by through scripts contained inside the https://github.com/betrusted-io/betrusted-scripts repository. The README for the page documents how to use these commands. 


