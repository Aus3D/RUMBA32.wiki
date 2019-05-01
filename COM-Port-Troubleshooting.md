## Upload Test Sketch
This is a quick and simple test sketch that can be used to test that USB serial communications are working.
```
int count = 0;

void setup() {
  SerialUSB.begin(9600);
  while (!SerialUSB) { ; } // wait for serial port to connect. 
}

void loop() {
  SerialUSB.print("Counted up to ");
  SerialUSB.println(count);
  count++;
  delay(1000);
}
```

1. Open the Arduino IDE, and paste the above code into a blank sketch window, overwriting anything there.
2. Save the sketch somewhere (Arduino IDE will ask for this before compiling / uploading).
3. Ensure that the settings in Tools match the following:
   - `Board`: `3D printer boards`
   - `Board part number`: `RUMBA32`
   - `U(S)ART support`: `Enabled (generic 'Serial')`
   - `USB support (if available)`: `CDC (no generic 'Serial')`
   - `USB speed (if available)`: `Low/Full Speed`
   - `Optimize`: `Smallest (-Os default)`
   - `C Runtime Library`: `Newlib Nano (default)`
   - `Upload method`: `DFU Upload` or `Serial`, depending on chosen upload method
4. Take note of the entries in the Tools > Port menu - in a few steps, RUMBA32 will appear in that list, so it's handy to know which entries are already there.
5. Put RUMBA32 into bootloader mode (as described in [[Uploading Sketch|Uploading-Sketch]].
6. Press the Upload button and wait for the sketch to upload. If the upload fails, run through the steps in [[Uploading Sketch|Uploading-Sketch]] to confirm the correct upload process.
7. Once the sketch is uploaded, we are ready to test if the COM port is presenting correctly. Look in Tools > Port, and see if there is a new COM port entry there. If there is select it and open the Arduino Serial Monitor. Make sure the baud rate is 9600. You should see the Arduino sketch counting up:

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006689-d680da00-6c21-11e9-830e-f91a24d67fae.png">

If you can see this, then your Arduino IDE settings are correct, your drivers are correct, and you have RUMBA32 connected correctly. If you are having trouble connecting to Marlin, check your Marlin configuration.

If no COM port appears in the Arduino IDE after upload, or if you cannot see anything being transmitted, continue with the below steps to ensure the correct driver is loaded.

## Configure Drivers

1. Open Device Manager (Windows Search > Device Manager) and look for the Ports (COM & LPT) section.
2. You should see an entry under that heading corresponding to your RUMBA32 board. You can disconnect/reconnect RUMBA32 from USB to see if the entries in the list change.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006212-0b8b2d80-6c1e-11e9-8063-8a9332052092.png">

3. If you see RUMBA32 in the Ports (COM & LPT) list, then it should be working - try the test sketch process again.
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