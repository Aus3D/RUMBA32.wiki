# Method 1: Upload via USB
WIP depending on STM32 core

# Method 2: Upload via Serial
Notes:
* Requires USB to Serial adaptor
* Board can be powered externally (12/24V etc.) or from USB-UART adaptor

Arduino IDE setup:
1. Set Upload Method to Serial (Tools > Upload Method > Serial)
2. Connect USB-UART adaptor and identify+select the COM port it presents as (Tools > Port > COMX)

Hardware setup:
1. Connect USB-UART adaptor to pins on EXP3 header as shown.
2. Ensure board is powered, either via USB-UART adaptor, USB, or external power.

Upload process:
3. Press and hold RUMBA32 BOOT button.
4. Press and release RUMBA32 RESET button.
5. Release RUMBA32 BOOT button.
6. RUMBA32 is now in hardware bootloader mode and will accept firmware upload via USART1 on EXP3 header. Press "Upload" in Arduino IDE.
7. If correctly configured and connected, the upload should be successful:





Place jumper across BOOT0 and 3V3.
Connect USB-UART adaptor to USB port on computer.
