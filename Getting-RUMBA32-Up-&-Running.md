# Outline
1. Flash bootloader (only required if board did not come with bootloader or bootloader erased)
2. Install Arduino IDE 1.8+
3. Install STM32GENERIC Core with F446 Support
4. Download Marlin with RUMBA32 Support
5. Configure Marlin 
6. Upload Marlin to RUMBA32

# Flash Bootloader
Normally it is not necessary to flash the bootloader - this is done to boards before they are sold. However, if you need to re-flash the bootloader for any reason, instructions for doing so are [here](https://github.com/Aus3D/RUMBA32/wiki/Flash-Bootloader).

# Install Arduino IDE 1.8+
If not already installed, download and install a recent version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software). This guide was written with version 1.8.5.

# Install STM32GENERIC Core with F446 Support
1. Download the STM32GENERIC Core from [this page](https://github.com/chrissbarr/STM32GENERIC/tree/F446VE) ("Clone or Download" > "Download ZIP").
2. Extract the folder, and place it in the Arduino Hardware folder (default "User\Documents\Arduino\Hardware"):

![stm32generic](https://user-images.githubusercontent.com/5538631/46410701-eb16f580-c758-11e8-979b-cd4668fc5757.PNG)

3. Open the Arduino IDE. 

4. We need to install the Arduino SAMD core, for the compiler that it includes. Open the board manager ("Tools" > "Board" > "Boards Manager"), and locate "Arduino SAMD Boards" - install the latest version:

![samd_install](https://user-images.githubusercontent.com/5538631/46449069-2cdf8480-c7c9-11e8-9300-326cbd619217.PNG) 

5. In the "Tools" menu, configure the board:
    - Select `PICOPRINT F446VE` in the `Boards` list (`Board` > `STM32GENERIC for STM32 Boards`).
    - Set `USB` to `Serial [Virtual COM port, PA11/PA12 pins]`
    - Set `Serial communication` to `SerialUSB`
    - Set `Upload method` to `USB DFU - Custom Bootloader (0x10000)`

![arduino_settings](https://user-images.githubusercontent.com/5538631/46411047-ed2d8400-c759-11e8-9a04-6139cec9dc0a.PNG)

# Download Marlin with RUMBA32 Support

# Configure Marlin

# Upload Marlin to RUMBA32