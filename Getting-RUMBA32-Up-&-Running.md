# Outline
1. Install and configure Arduino IDE + stm32duino core
2. Test uploading to RUMBA32
3. Download and configure Marlin
4. Upload Marlin to RUMBA32

# 1. Install and configure Arduino IDE + stm32duino core
Follow the steps on the stm32duino wiki [here](https://github.com/stm32duino/wiki/wiki/Getting-Started). This covers installing the Arduino IDE, and installing the stm32duino core.

If you want to flash RUMBA32 over USB (recommended), you will need to do these additional steps:

1. Download this dfu upload patch
2. Extract the files
3. Copy them over the stm32duino install

# 2. Test uploading to RUMBA32
Run through the steps on this page and check that you are able to succesfully compile and upload to your board.

# 3. Download and configure Marlin
RUMBA32 is supported by the latest version of Marlin bugfix-2.0. Download Marlin and extract it somewhere you can access the files.

Select RUMBA32 as the control board in Configuration.h.

Otherwise configure as necessary.

# 4. Upload Marlin to RUMBA32
Repeat the upload process as tested in step 2.
