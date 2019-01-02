exactly as it is mentioned here:

https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Programming-an-STM32F103XXX-with-a-generic-%22ST-Link-V2%22-programmer-from-Linux

You need stlink (cheap one for 2$ from ebay will do, I try blackmagic probe on bluepill but it did not work.... i also try changing usb ids of BMP and it did not help... so cheap stlink is way to go

Second option is buy bluepill from china, put bootloader for stm32duino on int, flash sketch from arduino IDE and then use  chip from bluepill board in this module. 

When stm32 has stm32duino bootloader flashed, connect it to USB and serial device should be recognized, then standard upload in arduino IDE will upload firmware for volume fix.

Module has USB exposed so updating module with new version of SW is without problem.

