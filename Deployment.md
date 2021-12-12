# How To
As of release 3.0, UF2 files can be used to deploy prebuilt  software to the devices.

Steps: 
- Download the Mainboard and (optionally) the Bluetooth artifacts for the release.
- Extract the artifact zip file (there should be a single UF2 file in each).
- Plug a device into your computer using a USB cable.
- Place the device into boot loader mode by pressing the reset button on the device twice. This will cause your computer to see a new USB hard drive.
- Copy the extracted UF2 file to the root of the USB hard drive. The device should automatically restart after the copy completes.