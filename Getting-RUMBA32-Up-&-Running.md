# Table of contents
1. [Install Arduino IDE & stm32duino Core](#arduino-setup)
2. [Enable USB DFU Upload](#usbdfu)
3. [Test Uploading](#uploading)
4. [Configure Marlin](#marlin)

<a name="arduino-setup"></a>
# 1. Install Arduino IDE & stm32duino Core
Follow the steps on the stm32duino wiki [here](https://github.com/stm32duino/wiki/wiki/Getting-Started). This covers installing the Arduino IDE, and installing the stm32duino core.

<a name="usbdfu"></a>
# 2. Enable USB DFU Upload 
Upload via USB is not supported by the stm32duino core at this time. If you want to upload firmware to RUMBA32 over USB (which we recommend, the alternative is using a USB to serial adaptor), you will need to do these steps to add this feature:

## Edit the stm32duino platform.txt file to add dfu-upload the core
1. Locate the stm32duino platform.txt file. By default, after installation this is located at:
   - Windows: `C:\Users\USERNAME\AppData\Local\Arduino15\packages\STM32\hardware\stm32\1.5.0\platform.txt`
2. Open the file in a text editor (notepad etc.) and add the following lines to the bottom of the file:
```
# DFU upload using dfu-util
tools.dfuutil_upload.cmd=dfu-util
tools.dfuutil_upload.path.windows={runtime.tools.STM32Tools.path}/tools/win/dfu-util
tools.dfuutil_upload.path.macosx={runtime.tools.STM32Tools.path}/tools/macosx/dfu-util
tools.dfuutil_upload.path.linux={runtime.tools.STM32Tools.path}/tools/linux/dfu-util
tools.dfuutil_upload.path.linux64={runtime.tools.STM32Tools.path}/tools/linux64/dfu-util
tools.dfuutil_upload.upload.params.verbose=-d
tools.dfuutil_upload.upload.params.quiet=
tools.dfuutil_upload.upload.pattern="{path}/{cmd}" -a {upload.protocol} -s "{upload.address}:leave" -D "{build.path}/{build.project_name}.bin" -d {upload.device}
```
3. Save and close the file.

## Edit the stm32duino boards.txt file to enable dfu upload on RUMBA32
1. Locate the stm32duino boards.txt file. By default, after installation this is located at:
   - Windows: `C:\Users\USERNAME\AppData\Local\Arduino15\packages\STM32\hardware\stm32\1.5.0\boards.txt`
2. Open the file in a text editor (notepad etc.) and add the following lines to the bottom of the file:
```
3dprinter.menu.upload_method.dfuutil_upload=DFU Upload
3dprinter.menu.upload_method.dfuutil_upload.upload.protocol=dfuutil_upload
3dprinter.menu.upload_method.dfuutil_upload.upload.tool=dfuutil_upload
3dprinter.menu.upload_method.dfuutil_upload.upload.protocol=0
3dprinter.menu.upload_method.dfuutil_upload.upload.address=0x08000000
3dprinter.menu.upload_method.dfuutil_upload.upload.device=,0483:df11
```
3. Save and close the file.

## Confirm DFU is Enabled
USB upload via DFU should now be enabled. To verify this, open the Arduino IDE (close and re-open it if it was open), and in Tools, confirm that you can select the following options:
- Board: `3D printer boards`
- Board part number: `RUMBA32`
- Upload method: `DFU Upload`

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57005638-a6810900-6c18-11e9-8c63-4563217470eb.png">

<a name="uploading"></a>
# 3. Test Uploading to RUMBA32

Run through the steps on the [[Uploading Sketch|Uploading-Sketch]] page and check that you are able to successfully compile and upload to your board.

<a name="marlin"></a>
# 4. Configure Marlin
RUMBA32 is supported by the latest version of [Marlin bugfix-2.0](https://github.com/MarlinFirmware/Marlin/tree/bugfix-2.0.x). 
1. Download [Marlin bugfix-2.0](https://github.com/MarlinFirmware/Marlin/tree/bugfix-2.0.x) and extract it somewhere you can access the files.
2. Open Marlin in the Arduino IDE.
3. In Tools, set the following options:
   - `Board`: `3D printer boards`
   - `Board part number`: `RUMBA32`
   - `U(S)ART support`: `Enabled (generic 'Serial')`
   - `USB support (if available)`: `CDC (no generic 'Serial')`
   - `USB speed (if available)`: `Low/Full Speed`
   - `Optimize`: `Smallest (-Os default)`
   - `C Runtime Library`: `Newlib Nano (default)`
   - `Upload method`: `DFU Upload`
4. Select the Configuration.h file:
   - Change `#define MOTHERBOARD BOARD_RAMPS_14_EFB` to `#define MOTHERBOARD BOARD_RUMBA32`
   - Change `#define SERIAL_PORT 0` to `#define SERIAL_PORT -1`
5. Make any other changes to the Marlin configuration as necessary (i.e. printer-specific configuration, dimensions, speeds, etc.)
6. Compile and upload. Compiling may take a minute or two, particularly the first time you are compiling Marlin for RUMBA32.
   - If you have trouble uploading, check the info in the [Test Uploading](#uploading) section for troubleshooting.
6. After uploading, RUMBA32 should be running Marlin and will connect as a COM port. You should be able to access RUMBA32 from your host software (Simplify3D, Pronterface, Cura, Octoprint, etc.) as usual.

If you can not connect to RUMBA32 from your host program, see the [[COM Port Troubleshooting|COM-Port-Troubleshooting]] page.
