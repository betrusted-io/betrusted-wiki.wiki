There are two methods for doing an update: [Failsafe](https://github.com/betrusted-io/betrusted-wiki/wiki/Updating-Your-Device#failsafe-method) and [USB](https://github.com/betrusted-io/betrusted-wiki/wiki/Updating-Your-Device#usb-method).

As of April 2021, Failsafe is the only stable method for updates. USB updates work, but they require you to know what you're doing, and there are numerous ways for you to shoot yourself in the foot doing them.

There are two FPGAs inside Precursor, each with different update paths. Read [this guide](https://github.com/betrusted-io/betrusted-wiki/wiki/How-Does-Precursor-Get-to-the-Reset-Vector%3F) or click on the overview block diagram below to understand the technical details of the update paths. 

<p align="center">
<a href="https://github.com/betrusted-io/betrusted-wiki/wiki/How-Does-Precursor-Get-to-the-Reset-Vector%3F">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/config-overview.png"  width="500" /></a>
</p>


# Failsafe Method

If you have a pre-release unit, you will want to use the Failsafe method to update your device. This is because neither the FPGA nor the firmware image have stabilized sufficiently for USB updates to be reliable. The "failsafe" method is exactly the method used in the factory to provision a blank device, and can recover a Precursor from almost any software misconfiguration.

## Prerequisites

* Precursor device
* "Debug cable" (the brownish-yellow, 5cm long flexible printed circuit (FPC))
* Raspberry Pi Debug HAT (the lavender-colored circuit board with a 40-pin header on the bottom)
* Associated standoffs and screws (nylon hardware in the kit)
* Raspberry Pi (not included)

Furthermore, these instructions assume you have not previously installed the anti-tamper RF shield over the trusted domain. If you have permanently installed the anti-tamper shield, well -- it was designed to make it impossible for you to install a debug cable. 

## Installing the Cable

### Open the Front Bezel
Remove the six screws on the bezel of the Precursor device using a T3 torx screwdriver. If you received a standard package from Crowd Supply, an appropriate screwdriver can be found inside the box.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-screws.jpg"  width="280" />
</p>
The locations of the six screws are indicated in the image above.

There is an antenna cable on the right-hand side of the bezel, so you will want to open the device ad lay the bezel to the right hand side.

### Remove the Keyboard

Remove the three screws that hold down the keyboard PCB plus overlay. The location of the three screws are indicated in the image below.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-kbd-screws.jpg"  width="360" />
</p>

Once the screws are undone, lift the PCB out of the case by prying up from underneath the "F1" key on the top left, near the USB-C connector. This will cause a vertical header on the left hand side of the keyboard which to snap apart, thus freeing the keyboard.

### Flip Open the FPC Connector Lock

There is a connector for the debug FPC that sits on the bottom edge of the Precursor. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-fpc-open.jpg"  width="600" />
</p>

There is a small, thin dark brown plastic piece on the rear edge of the connector. Flip the piece up using your fingernail or a similar non-conductive, somewhat pointed implement like a toothpick or a bamboo chopstick cut to a chisel tip.

### Insert the FPC Debug Cable

Insert the Debug FPC cable such that the conductors are facing down, and the Precursor logo is facing up with the arrow pointed into the device. The cable should be square with the body of the connector: **the biggest mistake you can make is to have the cable inserted off-square, which would cause adjacent pins to short out.**

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-fpc-open.jpg"  width="600" />
</p>

Note the depth of cable insertion, and the squareness of the cable's orientation relative to the connector body.

### Lock the FPC Debug Cable

Flip the dark brown tab on the back side of the FPC connector down again, to lock the cable in place. This is done by pressing down with your finger. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-pushclose.jpg"  width="600" />
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-cable-latchedclosed.jpg"  width="480" />
</p>

Above is an image of a properly inserted and latched FPC debug cable.

### Re-Assemble Device

Follow the disassembly instructions in reverse order:

* Attach the keyboard PCB
* Add the three keyboard PCB screws
* Flip the bezel over
* Add the six bezel screws

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-finished-cable.jpg"  width="600" />
</p>

Above is what the cable will look like, once it is installed.

### Attaching to the Pi Debug HAT

Attach the Debug HAT to the Raspberry Pi as shown below. The image below assumes you have a Model B, if you have a Model A, check the pin 1 alignment. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-pi-orientation.jpg"  width="600" />
</p>

If you purchased your device via Crowd Supply, some mounting hardware for the Pi HAT is included, consisting of nylon screws and standoffs. It's recommended you use the mounting kit to at least prop up the far edge of the Debug HAT, to relieve strain on the connectors.

Attach the Precursor to the FPC connector labelled "JTAG Debug" on the Pi HAT, as shown below. This connector is the same type as used on the  inside of the Precursor device, so likewise, you will need to:

1. Flip open the dark brown tab on the FPC connector using your fingernail or similar implement
2. Insert the debug cable squarely. It helps to lay the Precursor device flat on the table next to the HAT to assist with squaring the cable; if it is off to an angle you will need to hold the cable in place for the next step.
3. Press down on the dark brown tab on the FPC connector.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-pi-cable-inserted.jpg"  width="600" />
</p>

Above shows the finally assembled cable into the HAT.

## Performing the Update

Provisioning is done by through scripts contained inside the https://github.com/betrusted-io/betrusted-scripts repository. The [README](https://github.com/betrusted-io/betrusted-scripts#readme) for the page documents how to use these commands, but as a quick preview, you will need to:

0. Recursively clone `betrusted-scripts` (check the [README](https://github.com/betrusted-io/betrusted-scripts#readme) for details). You will also need to clone and build [`fomu-flash`](https://github.com/betrusted-io/fomu-flash) if you plan to update the EC.
1. Make sure your desired firmware update artifacts are in `../precursors` relative to the `betrusted-scripts` repository
2. Power on the Precursor device
3. Run the corresponding update script, e.g. `provision-xous.sh` if you're flashing Xous firmware.

## Storing the Unused Cable

If you need to carry around your Precursor device with the cable installed, you can do this by taping the cable to the back of the device.

First, add a piece of non-conductive tape to the back of your device, roughly where the exposed metal ends of the cable will touch the back of the device when folded over. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-cable-storage1.jpg"  width="600" />
</p>

Second, add a second piece of tape to hold the cable in place. This double-tape sandwich both products the conductive ends of the cable while ensuring there is no chance of accidental shorts against the metal back side of the case. 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/images/updating/updating-cable-storage2.jpg"  width="600" />
</p>

Note that if you have UART key injection turned on, you can get spurious characters showing up on your screen due to stray electrical fields interacting with the length of the cable. This feature [can be disabled in software](https://ci.betrusted.io/betrusted-soc/doc/keyinject.html). 


# USB Method
Precursor supports firmware updates over USB, assuming you have not spoiled the base FPGA and firmware images (if you have, see the "Failsafe Method"). This method is preferred for end users and will stabilize/improve over time.

The SoC FPGA can be updated directly by USB, while the EC FPGA requires a two-stage update which is mediated by the SoC FPGA. 

If you are updating from Windows, you may have to install a USB driver for Precursor. This can be done by visiting [Zadig](https://zadig.akeo.ie/). Download the application, and run it with the Precursor device plugged in. Select "Precursor PVT2", and the default should be "WinUSB" as the driver, and hit "install". The process will take a couple minutes, and then `wishbone-tool` should work.

## Updating the SoC FPGA

There are two components to the SoC FPGA: the gateware, and the firmware. The gateware is the FPGA bitstream itself. Re-imaging this can radically reshape the capabilities of your device, and also brick it if you do it wrong. The good news is that the gateware is not "execute in place" (XIP), in that you can update the gateware image, and it will not affect the current FPGA's operation until your next reboot. Thus if you botch the update, as long as you don't cold boot the device you can try to redo the update. On the other hand, the firmware is XIP; because you are changing "live" code, in order to update it the CPU is effectively halted and rebooted after the update. The good news is that the USB update process is entirely done using the FPGA. So long as the firmware hasn't crashed the Wishbone bus controller, you can redo the firmware update.

**Assumption**: you've got https://github.com/betrusted-io/betrusted-soc cloned, and you can build the gateware or firmware as needed, so your problem is how do you get your build onto the device. In particular, you will need a copy of the `csr.csv` file that corresponds to the *current* version of the FPGA on your device. This file tells the flasher where the updating hardware exists in your current FPGA.

**Compatibility**: these instructions have only been tested for Ubuntu Linux.

1. Install (or build) `wishbone-tool`: https://wishbone-utils.readthedocs.io/en/latest/wishbone-tool/
2. Plug your device into your computer via USB. Linux users can use `lsusb` to see a device with an entry similar to `Bus 003 Device 071: ID 1209:5bf0 InterBiometrics` to confirm it's plugged in and working correctly.
3. To flash the firmware: `sudo wishbone-tool --csr-csv $CSR_CSV --load-name $KERNEL_IMAGE --load-address 0x500000 --load-flash`, where `$CSR_CSV` is a file typically found in `build/csr.csv`, and `$KERNEL_IMAGE` is the path to your firmware image. `csr.csv` must correspond to the *current* FPGA image on your device.
4. To flash the gateware: `sudo wishbone-tool --csr-csv $CSR_CSV --load-name $FPGA_IMAGE --load-address 0x0 --load-flash`, where `$FPGA_IMAGE` is the path to the FPGA gateware. If you have burned encryption fuses on your FPGA, this gateware image may need to be encrypted to match the burned key (depending on how strict your security settings are). See https://github.com/betrusted-io/encrypt-bitstream-python for more details on bitstream encryption.

Note that after you have flashed the gateware, **you need to insert a paperclip into the hole on the right hand side of the device to load it into the FPGA**. Alternatively, if the new gateware didn't crash your existing firmware, you can issue commands to the EC to do the reboot cycle.

Alternatively, you can use the "buildpush.sh" convenience script located in the `xous-core` repository's root, but this script is currently in flux and makes a lot of assumptions about the csr.csv file corresponding to the FPGA.

## Updating the EC FPGA

**Assumption**: you've got https://github.com/betrusted-io/betrusted-ec cloned, and you can build the gateware or firmware as needed, so your problem is how do you get your build onto the device. You will also need to have your SoC running the validation firmware image for Precursor, as Xous does not yet have the functions built into it to do the update of the EC.

1. Install (or build) `wishbone-tool`: https://wishbone-utils.readthedocs.io/en/latest/wishbone-tool/
2. Plug your device into your computer via USB. Linux users can use `lsusb` to see a device with an entry similar to `Bus 003 Device 071: ID 1209:5bf0 InterBiometrics` to confirm it's plugged in and working correctly.
3. Load the EC ROM image into the device RAM: `sudo wishbone-tool 0x40080000 --burst-source $EC_IMAGE` where `$EC_IMAGE` is the path to your fully-built EC image (typically called `bt-ec.bin`). This image is the concatenation of the gateware + firmware, and it's small enough and fast enough to upload that we always stage both.
4. *On the Precursor device*, type `ecup all` if you want to update everything, `ecup fw` to just update the firmware, and `ecup gw` if you just want to update the gateware. The update takes ~1 minute to do the "all", and the UI will go a little staccato as the system locks out events to make the update process safer. **note** as of April 2021 this command has yet to be ported to Xous, but should arrive soon.
5. Once you have burned the new FPGA image, you need to issue the `ecreset` command on the Precursor device to reset the EC and get the code and gateware to load. 

Note that the EC is *not* XIP for either gateware or firmware, and so the reset is mandatory for any changes to show up. Also note that if you bork either the fw or gw for the EC, you may not be able to update it again, and you'll have to fall back to the Failsafe Method below to recover your device.

