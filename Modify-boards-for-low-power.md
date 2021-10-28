tools required:
 - soldering station + solder
 - STlinkv2, [clone will do fine](https://www.aliexpress.com/item/32887597480.html)
 - wire

this mode can be split into 2 main steps:
 - upgrade SW 
 - modify HW

# SW upgrade

The first step is to change the bootloader for fastboot version which does not wait three seconds after reset to run user code instead, it starts it almost immediately. Follow instruction on [this](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/how-to-upload-bootloader-to-empty-stm32-chip) page to upload bootloader to your module.

The second step is to re-upload SW to module, folow this [link](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Firmware-upgrade) instraction how to connect and compile your own firmware, or you can used precompiled binaries, links to these plus how-to do that, is on same page.


# HW modification

There are total four version of board, look at this [article](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Identification-of-the-module-version) to identify version of your module.


Fix for V1 board:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/p/V1_power_fix.png)

Fix for V2 board:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/p/V2_fix.jpg)

Fix for V3 board:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/p/V3_fix.jpg)

Fix for V4 board:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/p/V4_fix.jpg)


