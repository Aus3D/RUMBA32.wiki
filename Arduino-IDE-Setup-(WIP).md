**Note:** _much of this documentation is borrowed from the [STM32duino wiki](https://github.com/stm32duino/wiki/wiki/Getting-Started), here. We have removed sections unrelated to RUMBA32 setup, and added additional steps where required. Eventually the only setup needed will be identical to the STM32duino process, and this page will not be needed._

# 1. Install Arduino IDE & STM32 board support via STM32duino core

## Install Arduino.cc IDE
Download and install [Arduino software (IDE)](https://www.arduino.cc/en/Main/Software) for the required OS.
([Windows](https://www.arduino.cc/en/Guide/Windows), [Linux](https://www.arduino.cc/en/Guide/linux) or [Mac](https://www.arduino.cc/en/Guide/MacOSX) instructions)

## Add STM32 boards support to Arduino
This is the needed step to get STM32 targets added to Arduino.
So carefully follow the following steps.

### Installing STM32 Cores

1- Launch Arduino.cc IDE. Click on "**File**" menu and then "**Preferences**".

[[https://raw.githubusercontent.com/wiki/stm32duino/wiki/img/preferences.png|alt=Preferences]]

The "**Preferences**" dialog will open, then add the following link to the "*Additional Boards Managers URLs*" field:

https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json

Click "**Ok**"

2- Click on "**Tools**" menu and then "**Boards > Boards Manager**"

[[https://raw.githubusercontent.com/wiki/stm32duino/wiki/img/menu_bm.png|alt="BoardsManager Menu"]]

The board manager will open and you will see a list of installed and available boards. 

Select "**Contributed**" type.

[[https://raw.githubusercontent.com/wiki/stm32duino/wiki/img/boardsmanager.png|alt="BoardsManager dialog"]]

Select the "**STM32 Cores**" and click on install.

[[https://raw.githubusercontent.com/wiki/stm32duino/wiki/img/boardsmanager2.png|alt="BoardsManager dialog"]]

After installation is complete an "*INSTALLED*" tag appears next to the core name. 

You can close the Board Manager.

[[https://raw.githubusercontent.com/wiki/stm32duino/wiki/img/boardslist.png|alt="Boards list"]]

Now you can find the STM32 boards package in the "**Board**" menu.

# 2. Update the STM32duino core with DFU-upload support 

## Find the stm32 core extracted package
Go to the installed package directory: [[Where-are-sources]]

Find the version directory: `<x.y.z>`

## Enter the directory, and delete all files/folders
Directory of step 2 is now deleted.<br>

## Extract

[[/img/Warning-icon.png|alt="Warning"]] The name of the new directory to clone into must be _**tools**_!

So, you should have two directories in `\<Arduino install directory\>/hardware/STM32/`<br>
`stm32` and `tools`

[[/img/Note-icon.png|alt="Note"]] If you do not have deleted the stm32 core extracted package (step [2.](https://github.com/stm32duino/wiki/wiki/Using-git-repository/_edit#2-delete-th