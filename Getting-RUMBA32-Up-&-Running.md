1. Flash bootloader
2. Arduino IDE + Requirements
3. Marlin Configuration

# Flash bootloader to board
Boards sold will come with the bootloader pre-installed. In most cases, these steps will not be necessary - but can be used to reflash the bootloader if required.

No special hardware tools are required to flash the bootloader, though you will need to jumper two pins on the board.

We will use the dfu-util software to flash the board, as it can be easily downloaded and should run on Windows, OSX and Linux. This guide will focus on Windows, but similar steps should work on other operating systems.

1. Download a copy of [dfu-util](http://dfu-util.sourceforge.net/releases/) suitable for your OS. (v0.9 is current at the time of writing).
2. Extract dfu-util to a known location - e.g., "C:\dfu-util-0.9-win64".


1. Disconnect the board from any power supply.
2. Jumper the BOOT0 and 3.3V pins together on the programming header, as shown.
