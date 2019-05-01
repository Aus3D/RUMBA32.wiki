# Outline
1. Install and configure Arduino IDE + stm32duino core
2. Test uploading to RUMBA32
3. Download and configure Marlin
4. Upload Marlin to RUMBA32

# 1. Install and configure Arduino IDE + stm32duino core
Follow the steps on the stm32duino wiki [here](https://github.com/stm32duino/wiki/wiki/Getting-Started). This covers installing the Arduino IDE, and installing the stm32duino core.

## Enable USB Upload 
If you want to upload firmware to RUMBA32 over USB (which we recommend, the alternative is using a USB to serial adaptor), you will need to do these additional steps:

### Edit the stm32duino platform.txt file to add dfu-upload the core. 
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

### Edit the stm32duino boards.txt file to enable dfu upload on RUMBA32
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

### Confirm DFU is Enabled
USB upload via DFU should now be enabled. To verify this, open the Arduino IDE (close and re-open it if it was open), and in Tools, confirm that you can select the following options:
- Board: `3D printer boards`
- Board part number: `RUMBA32`
- Upload method: `DFU Upload`

# 2. Test uploading to RUMBA32
Run through the steps on this page and check that you are able to successfully compile and upload to your board.

# 3. Download and configure Marlin
RUMBA32 is supported by the latest version of Marlin bugfix-2.0. Download Marlin and extract it somewhere you can access the files.

Select RUMBA32 as the control board in Configuration.h.

Otherwise configure as necessary.

# 4. Upload Marlin to RUMBA32
Repeat the upload process as tested in step 2.
