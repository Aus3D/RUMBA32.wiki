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
tools.dfuutil_upload.path.windows={runtime.hardware.path}/tools/win/dfu-util
tools.dfuutil_upload.path.macosx={runtime.hardware.path}/tools/macosx/dfu-util
tools.dfuutil_upload.path.linux={runtime.hardware.path}/tools/linux/dfu-util
tools.dfuutil_upload.path.linux64={runtime.hardware.path}/tools/linux64/dfu-util
tools.dfuutil_upload.upload.params.verbose=-d
tools.dfuutil_upload.upload.params.quiet=
tools.dfuutil_upload.upload.pattern="{path}/{cmd}" -a {upload.protocol} -s "{upload.address}:leave" -D "{build.path}/{build.project_name}.bin"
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

If you can not connect to RUMBA32 from your host program, take the following steps:
1. Open Device Manager (Windows Search > Device Manager) and look for the Ports (COM & LPT) section.
2. You should see an entry under that heading corresponding to your RUMBA32 board. You can disconnect/reconnect RUMBA32 from USB to see if the entries in the list change.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006212-0b8b2d80-6c1e-11e9-8063-8a9332052092.png">

3. If you see RUMBA32 in the Ports (COM & LPT) list, then it should be working - double check your Marlin configuration, check your host software configuration, and try again.
4. If you do not see RUMBA32 in the Ports (COM & LPT) group, it is possible that the wrong COM port driver has been installed. Look for RUMBA32 elsewhere in the Device Manager - particularly, check Universal Serial Bus devices.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006232-34132780-6c1e-11e9-8ecc-150e05c1349e.png">

5. If you find RUMBA32 somewhere other than Ports (COM & LPT), as shown above, we just need to change the driver to the correct one. Right click on RUMBA32, and click Update Driver. When prompted, select "Browse my computer for driver software".

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006276-83595800-6c1e-11e9-968a-3e354bb56c1d.png">

6. "Let me pick from a list of available drivers on my computer"

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006291-a08e2680-6c1e-11e9-8d9f-68294a100dd1.png">

7. Look for an entry named STMicroelectronics Virtual COM Port.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006310-c61b3000-6c1e-11e9-80ec-dacd17010796.png">

8A. If you have that entry, select it and click next. The driver should update, and you should see RUMBA32 listed under Ports (COM & LPT) in device manager:

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006212-0b8b2d80-6c1e-11e9-8063-8a9332052092.png">

You should now be able to communicate with RUMBA32 from your host software.

8B. If you do not have a driver entry named STMicroelectronics Virtual COM Port, you will need to download this driver. You can download this driver from [this](https://www.st.com/en/development-tools/stsw-stm32102.html) page - download and install the driver, then repeat this process.