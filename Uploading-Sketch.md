# Method 1: Upload via USB DFU
This method uploads from the Arduino IDE over a USB connection using the DFU protocol. This upload method is supported by a bootloader built-in to the STM32 microcontroller, and does not require any special bootloader to be running. The RUMBA32 board needs to be reset into bootloader mode for the upload to work.

Arduino IDE setup:
1. Set Upload Method to USB DFU (Tools > Upload Method > USB DFU)

Hardware setup:
1. Connect RUMBA32 to computer via a micro USB cable.

Upload process:
1. Press and hold RUMBA32 BOOT button.
2. Press and release RUMBA32 RESET button.
3. Release RUMBA32 BOOT button.
4. RUMBA32 is now in hardware bootloader mode and will accept firmware upload via USB DFU. 
5. Press "Upload" in Arduino IDE. If correctly configured and connected, the upload should be successful:

# Method 2: Upload via Serial
Notes:
* Requires USB to Serial adaptor
* Board can be powered externally (12/24V etc.) or from USB-UART adaptor

This method uploads from the Arduino IDE using one of the serial interfaces on the RUMBA32 board. This upload method is supported by a bootloader built-in to the STM32 microcontroller, and does not require any special bootloader to be running. The RUMBA32 board needs to be reset into bootloader mode for the upload to work.

Arduino IDE setup:
1. Set Upload Method to Serial (Tools > Upload Method > Serial)
2. Connect USB-UART adaptor and identify+select the COM port it presents as (Tools > Port > COMX)

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/55682035-d700ba80-596c-11e9-9a7d-da5e9c9765a7.png">
</p>

Hardware setup:
1. Connect USB-UART adaptor to pins on EXP3 header as shown.
2. Ensure board is powered, either via USB-UART adaptor, USB, or external power.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/55682020-5e016300-596c-11e9-8b6d-fba2d716d2ff.png">
</p>

Upload process:
1. Press and hold RUMBA32 BOOT button.
2. Press and release RUMBA32 RESET button.
3. Release RUMBA32 BOOT button.
4. RUMBA32 is now in hardware bootloader mode and will accept firmware upload via USART1 on EXP3 header. 
5. Press "Upload" in Arduino IDE. If correctly configured and connected, the upload should be successful:

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/55682046-07e0ef80-596d-11e9-9079-9531e01a63ff.png">
</p>