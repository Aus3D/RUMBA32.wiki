1. Open Device Manager (Windows Search > Device Manager) and look for the Ports (COM & LPT) section.
2. You should see an entry under that heading corresponding to your RUMBA32 board. You can disconnect/reconnect RUMBA32 from USB to see if the entries in the list change.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006212-0b8b2d80-6c1e-11e9-8063-8a9332052092.png">

3. If you see RUMBA32 in the Ports (COM & LPT) list, then it should be working - double check your Arduino/Marlin settings, check your terminal/host software configuration, and try again.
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