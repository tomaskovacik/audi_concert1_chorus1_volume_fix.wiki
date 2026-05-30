There are a few options for how to do it. The preferred method is to use an **ST-Link v2** programmer ([clone works fine](https://www.aliexpress.com/item/32887597480.html)) with **OpenOCD** (bundled with the official STM32 core).

First install Arduino IDE and the official STM32 core — follow this [how-to](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Instalation-of-Arduino-and-support-for-stm32-(stm32duino)).

The first step is to identify which version of the board you have. This [article](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Identification-of-the-module-version) helps you with it.

The second step is to download the firmware binary for HWv5:

[firmware binary for v5 boards (with serial debug)](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/blob/master/SW/bins/audi_volume_fix_stm32_h5_withSERIAL.bin)

Connect ST-Link v2 pins to the module SWD header: **3.3V, GND, SWDIO, SWCLK**. The SWD header is on the right side of the board:

![](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/Pics/20180920_154234_comments.jpg)

Flash using OpenOCD (bundled with the official STM32 core at `~/.arduino15/packages/STMicroelectronics/`):

```bash
openocd \
  -f interface/stlink.cfg \
  -f board/stm32f103c8_blue_pill.cfg \
  -c "program audi_volume_fix_stm32_h5_withSERIAL.bin verify reset exit 0x08000000"
```

Or using the Makefile from the repository (handles all paths automatically):

```bash
cd SW/audi_volume_fix_stm32
make upload
```
