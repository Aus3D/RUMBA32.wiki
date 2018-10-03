1. Flash bootloader
2. Arduino IDE + Requirements
3. Marlin Configuration

# Flash bootloader to board
Boards sold will come with the bootloader pre-installed. In most cases, these steps will not be necessary - but can be used to reflash the bootloader if required.

No special hardware tools are required to flash the bootloader, though you will need to jumper two pins on the board.

We will use the dfu-util software to flash the board, as it can be easily downloaded and should run on Windows, OSX and Linux. This guide will focus on Windows, but similar steps should work on other operating systems.

1. Download a copy of [dfu-util](http://dfu-util.sourceforge.net/releases/) suitable for your OS. (v0.9 is current at the time of writing)
2. Extract dfu-util to a known location - e.g., "C:\dfu-util-0.9-win64":

![dfu_extracted](https://user-images.githubusercontent.com/5538631/46409135-902ecf80-c753-11e8-98eb-2aa129771b5b.PNG)

3. Open a Command Prompt window (Start Menu > Command Prompt) and navigate to the newly extracted files:

![terminal1](https://user-images.githubusercontent.com/5538631/46409241-ee5bb280-c753-11e8-965a-02c6aeba1298.PNG)

4. Jumper the BOOT0 and 3.3V pins together on the programming header, as shown.

![boot_jumper](https://user-images.githubusercontent.com/5538631/46409429-aee19600-c754-11e8-9a3e-65d0fd741a11.jpg)

5. Connect the board via USB. LEDs on the board should turn on indicating 5V / 3V power, and your computer should play the "Device Connected" sound.

6. Download and open [Zadig](https://zadig.akeo.ie/). In the "Options" menu, tick "List All Devices". You should then be able to find "STM32 BOOTLOADER" (or some variation) in the list of devices:

![zadig](https://user-images.githubusercontent.com/5538631/46409689-9756dd00-c755-11e8-9b6e-aabdb16e19f6.PNG)

7. Ensure the driver selected on the right is WinUSB (as shown above), and click the large "Install Driver" / "Reinstall Driver" button. After a short time, the driver should be updated successfully.

8. Return to the command prompt opened earlier, and enter `dfu-util -l`. You should see one or more entries found:

![terminal2](https://user-images.githubusercontent.com/5538631/46409888-3b408880-c756-11e8-9f06-a02e005d4bfc.PNG)

9. If no entries are found, or if dfu-util reports that it cannot open the DFU device, double-check the drivers installed and try using Zadig to ensure the WinUSB drivers are running. Otherwise, try a different USB port and repeat the process.

10. Once the device is being found by dfu-util, download the bootloader .bin file from [this page](https://github.com/chrissbarr/PicoPrint-Bootloader/releases) (currently "PicoPrint-Bootloader-v0.1.1.bin").

11. Copy the downloaded .bin file into the dfu-util folder:

![dfu_downloaded](https://user-images.githubusercontent.com/5538631/46410072-bdc94800-c756-11e8-8083-1a4de3cad944.PNG)

12. Return to the command prompt and enter the line `dfu-util -a 0 -s 0x08000000:leave -D PicoPrint-Bootloader-v0.1.1.bin` - if the downloaded bootloader file name is different, be sure to change it.

![terminal3](https://user-images.githubusercontent.com/5538631/46410213-2f08fb00-c757-11e8-872f-dcc6a1b06cba.PNG)

13. After the download is completed succesfully, the status LED on the board should start to pulse repeatedly. This indicates the bootloader is now running correctly.

