This howto is mentioned for these who build module with not programed STM32 chip and have V1 board. From revision v2 standard serial upload of bootloader is supported as serial pins are exposed to terminal: https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/stm32duino-bootloader

If you have module in car you can upgrade firmware following this [howto](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Firmware-upgrade)


exactly as it is mentioned here credits to roger:

https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Programming-an-STM32F103XXX-with-a-generic-%22ST-Link-V2%22-programmer-from-Linux

You need stlink (cheap one for 2$ from ebay will do, I try blackmagic probe on bluepill but it did not work.... i also try changing usb ids of BMP and it did not help... so cheap stlink is way to go

Second option is buy bluepill from china, put bootloader for stm32duino on int, flash sketch from arduino IDE and then use  chip from bluepill board in this module. 

# How to connect it

connect stlink SWD to module, so this pins: 5V, GND, SWDIO, SWCLK, for this purpose where are pins on right side of board:

![](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/Pics/20180920_154234_comments.jpg)

then you need openocd, first uninstall one installed from repository(in case using linux) apt purge openocd for example, then:

```
git clone git://repo.or.cz/openocd.git

cd openocd

sudo apt-get install make libtool pkg-config autoconf automake texinfo libusb-1.0-0-dev

./bootstrap

./configure

make

sudo make install
```

for actual flashing bootloader you can use this command:

```
openocd -f /usr/local/share/openocd/scripts/interface/stlink.cfg -f /usr/local/share/openocd/scripts/target/stm32f1x.cfg -c init -c 'reset halt' -c 'flash write_image erase ./generic_boot20_pc13_fastboot.bin 0x8000000;reset run'
```


When stm32 has stm32duino bootloader flashed, connect it to USB (module has USB pins exposed) and serial device should be recognized, then use upload in arduino IDE to flash firmware for volume fix to module.

Note 2021:

precompiled binary files are published with some scripts used in production [here](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/tree/master/SW/bins)


for upgrading firmware you need to run this command:

```
${HOME}/.arduino15/packages/stm32duino/tools/stm32tools/2021.5.31/linux/maple_upload ttyACM0 2 1EAF:0003 path_to_binary_file
```


Files for V1 and V2 boards:

Firmware without debug serial support: [current_24.10.21_no_serial_HWv2.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_no_serial_HWv2.bin)
Firmware without debug serial support: [current_24.10.21_with_serial_enabled_HWv2.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_with_serial_enabled_HWv2.bin)

Files for V3 boards:

Firmware without debug serial support: [current_24.10.21_no_serial_HWv3.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_no_serial_HWv3.bin)
Firmware without debug serial support: [current_24.10.21_with_serial_enabled_HWv3.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_with_serial_enabled_HWv3.bin)

Files for V4 boards:

Firmware without debug serial support: [current_24.10.21_no_serial_HWv4.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_no_serial_HWv4.bin)
Firmware without debug serial support: [current_24.10.21_with_serial_enabled_HWv4.bin](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/raw/master/SW/bins/current_24.10.21_with_serial_enabled_HWv4.bin)

[How to identify which verson you have.](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Identification-of-the-module-version)




