exactly as it is mentioned here credits to roger:

https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Programming-an-STM32F103XXX-with-a-generic-%22ST-Link-V2%22-programmer-from-Linux

You need stlink (cheap one for 2$ from ebay will do, I try blackmagic probe on bluepill but it did not work.... i also try changing usb ids of BMP and it did not help... so cheap stlink is way to go

Second option is buy bluepill from china, put bootloader for stm32duino on int, flash sketch from arduino IDE and then use  chip from bluepill board in this module. 

basicaly:

connect stlink SWD to module, so this pins: 5V, GND, SWDIO, SWCLK

then you need openocd, first uninstall one installed from repository(in case using linux) apt purge openocd for example, then:

`git clone git://repo.or.cz/openocd.git`

`cd openocd`

`sudo apt-get install make libtool pkg-config autoconf automake texinfo libusb-1.0-0-dev`

`./bootstrap`

`./configure`

`make`

`sudo make install`

for actual flashing bootloader you can use this command:

`openocd -f /usr/local/share/openocd/scripts/interface/stlink.cfg -f /usr/local/share/openocd/scripts/target/stm32f1x.cfg -c init -c 'reset halt' -c 'flash write_image erase /home/nail/Downloads/generic_boot20_pc13.bin 0x8000000;reset run'`


When stm32 has stm32duino bootloader flashed, connect it to USB and serial device should be recognized, then standard upload in arduino IDE will upload firmware for volume fix.

Module has USB exposed so updating module with new version of SW is without problem.

