This howto is mentioned for those who build modules with empty STM32 chip and have V1 board. From revision v2 upwards standard serial upload of the bootloader is supported as serial pins are exposed on the module: https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/stm32duino-bootloader. For using serial upload you need to change solder jumpers on the module. STlink upload should works always.

update 2021:

Install Arduino and stm32duino package as in [this howto](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Firmware-upgrade).

Arduino IDE supports upload of firmware using STlink, with utility stlink_upload, you found it in your arduino15 folder, more about it on official arduino site [here](https://support.arduino.cc/hc/en-us/articles/360018448279-Where-can-I-find-the-Arduino15-folder-)

you can use it then like this (2021.5.31 is installed version) to upload bootloader or combined binary which includes bootloader and the firmware:

uploading bootloader on linux box:

```
~/.arduino15/packages/stm32duino/tools/stm32tools/2021.5.31/linux/stlink_upload ./generic_boot20_pc13_fastboot.bin 
```

for windows it should be something like this:

```
 C:\Users\{username}\Documents\ArduinoData\packages\stm32duino\tools\stm32tools\2021.5.31\linux\stlink_upload ./generic_boot20_pc13_fastboot.bin
```

then use USB cable to upload your firmware binary (not combined one!) or compile firmware in arduio and upload it from there.

```
USB Status [unknown]
2021-11-01T17:54:35 INFO src/usb.c: -- exit_dfu_mode
2021-11-01T17:54:35 INFO src/common.c: Loading device parameters....
2021-11-01T17:54:35 INFO src/common.c: Device connected is: F1 Medium-density device, id 0x20036410
2021-11-01T17:54:35 INFO src/common.c: SRAM size: 0x5000 bytes (20 KiB), Flash: 0x10000 bytes (64 KiB) in pages of 1024 bytes
2021-11-01T17:54:35 INFO src/common.c: Attempting to write 7136 (0x1be0) bytes to stm32 address: 134217728 (0x8000000)
Flash page at addr: 0x08001800 erased
2021-11-01T17:54:35 INFO src/common.c: Finished erasing 7 pages of 1024 (0x400) bytes
2021-11-01T17:54:35 INFO src/common.c: Starting Flash write for VL/F0/F3 core id
2021-11-01T17:54:35 INFO src/common.c: Successfully loaded flash loader in sram
  6/6 pages written
2021-11-01T17:54:36 INFO src/common.c: Starting verification of write complete
2021-11-01T17:54:36 INFO src/common.c: Flash written and verified! jolly good!
```

If you have the module in the car you can upgrade the firmware by following this [howto](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Firmware-upgrade)


exactly as it is mentioned here credits to roger:

https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Programming-an-STM32F103XXX-with-a-generic-%22ST-Link-V2%22-programmer-from-Linux

You need stlink (a cheap one for few $ from ebay will do)

The second option is to buy bluepill from china, put the fastboot bootloader for stm32duino on int, flash sketch from Arduino IDE and then use the chip from this bluepill board in your newly build module. 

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


When stm32 has stm32duino bootloader flashed, connect it to USB (module has USB pins exposed) and the serial device should be recognized, then use upload in arduino IDE to flash firmware for volume fix to the module.

Note 2021:

precompiled binary files are published with some scripts used in production [here](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/tree/master/SW/bins) (NOTE: USB bootloader is still required!) 


for upgrading only firmware (not bootloader or combined binary) via USB you need to run this command, for this to work you must have 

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

[How to identify which version you have.](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Identification-of-the-module-version)




