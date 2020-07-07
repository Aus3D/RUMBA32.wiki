## Check USB Drivers

1. Open Device Manager (Windows Search > Device Manager) and look for the Ports (COM & LPT) section.
2. You should see an entry under that heading corresponding to your RUMBA32 board. You can disconnect/reconnect RUMBA32 from USB to see if the entries in the list change.

<p align="center">
  <img src="https://user-images.githubusercontent.com/5538631/86742670-708ab080-c077-11ea-989e-408c9b9b5438.png">
</p>

3. If you see RUMBA32 in the Ports (COM & LPT) list, then it should be working - try the test sketch process again.
4. If you do not see RUMBA32 in the Ports (COM & LPT) group, it is possible that the wrong COM port driver has been installed. Look for RUMBA32 elsewhere in the Device Manager - particularly, check Universal Serial Bus devices.

<p align="center">
  <img src="https://user-images.githubusercontent.com/5538631/86742845-93b56000-c077-11ea-9570-c2090c8c3d1e.PNG">
</p>

5. If you find RUMBA32 somewhere other than Ports (COM & LPT), as shown above, we just need to change the driver to the correct one. Right click on RUMBA32, and click Update Driver. When prompted, select "Browse my computer for driver software".

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006276-83595800-6c1e-11e9-968a-3e354bb56c1d.png">
</p>

6. "Let me pick from a list of available drivers on my computer"

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006291-a08e2680-6c1e-11e9-8d9f-68294a100dd1.png">
</p>

7. Look for an entry named either `USB Serial Device` or `STMicroelectronics Virtual COM Port`.

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/86742983-afb90180-c077-11ea-867d-b362d53a4401.PNG">
</p>

8A. If you have that entry, select it and click next. The driver should update, and you should see RUMBA32 listed under Ports (COM & LPT) in device manager:

<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/5538631/57006212-0b8b2d80-6c1e-11e9-8063-8a9332052092.png">
</p>

You should now be able to communicate with RUMBA32 from your host software.

8B. If you do not have either of these drivers available, you may need to download/install them. You can download the `STMicroelectronics Virtual COM Port` driver from [this](https://www.st.com/en/development-tools/stsw-stm32102.html) page - download and install the driver, then repeat this process.