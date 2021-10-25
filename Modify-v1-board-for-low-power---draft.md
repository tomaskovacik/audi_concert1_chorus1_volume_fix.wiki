tools required:
 - soldering station + solder
 - STlinkv2, [clone will do fine](https://www.aliexpress.com/item/32887597480.html)
 - wire

this mode can be split into 2 main steps:
 - upgrade SW 
 - modify HW

# SW upgrade

The first step is to change the bootloader for fastboot version which does not wait three seconds after reset to run user code instead, it starts it almost immediately. The first step is to connect the [STlink programmer](https://www.aliexpress.com/item/32887597480.html) to the module. The module has four exposed pins on one side which are marked JLINK. Pin description is on the next picture, connect pins to the corresponding pin on the STLIK. 

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/V1_power_fix.png)



todo: add picture with connection

Then download fastboot version of bootloader from **[here](https://github.com/rogerclarkmelbourne/STM32duino-bootloader/blob/master/bootloader_only_binaries/generic_boot20_pc13_fastboot.bin)**. Then download stlink software [here](https://www.st.com/en/development-tools/stsw-link004.html) and install it.

Start stlink software, and follow this series of picture to burn new bootloader :

todo: add windows pictures

if you are using Linux, you can use this [script](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/blob/master/SW/bins/flash_bootloader_stlink_fastboot.sh).




