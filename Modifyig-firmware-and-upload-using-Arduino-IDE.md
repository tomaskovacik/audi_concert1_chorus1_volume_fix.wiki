# Requirements
 - [Arduino IDE](https://www.arduino.cc/en/main/software) with the [official STMicroelectronics STM32 core](https://github.com/stm32duino/Arduino_Core_STM32) (version 2.12+)
 - [FlexWire](https://github.com/felias-fogg/FlexWire) library installed in Arduino
 - ST-Link v2 programmer (clone works fine) connected via SWD

# Installation of Arduino and STM32 support

 - Install Arduino IDE and the official STM32 core following this [how-to](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/wiki/Instalation-of-Arduino-and-support-for-stm32-(stm32duino))

 - Install the **FlexWire** library: **Tools → Manage Libraries**, search for **FlexWire** and install it

 - Download the firmware files from the repository:
   - [audi_volume_fix_stm32.ino](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/SW/audi_volume_fix_stm32/audi_volume_fix_stm32.ino)
   - [audi_concert_panel.h](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/SW/audi_volume_fix_stm32/audi_concert_panel.h)

   Save both into a directory called `audi_volume_fix_stm32` and open the `.ino` file in Arduino IDE.

 - Select the correct board: **Tools → Board → STM32 MCU based boards → Generic STM32F1 series**

 - Set the board part number: **Tools → Board part number → BluePill F103C6**

 - Set the upload method: **Tools → Upload method → STM32CubeProgrammer (SWD)** or use `make upload` from the command line (OpenOCD)

 - try compile downloaded software, hit left icon  or in menu select `Sketch` -> `Verify/Compile` or use Ctrl+R. After successful compile arduino will write simple "Done compiling." and in lower status window will be no error messages, just white text, no orange text.

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_test_compile.png) 

# Connecting to computer

Then you need connect module to computer USB port, module has 4pin terminal marked USB:

![](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/Pics/20180920_154234_comments.jpg)

Unfortunetlly D+ and D- are swapped so direct connection of female USB-A connector is not posible. 

You can solder USB cable directly to module, or use long dupont male terminal for temporary connection:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/20190313_184959.jpg)

# Uploading new firmware

Connect module to computer (module can stay in radio, just disconnect radio from car wiring)

New device (serial port) should be created on computer, select this port for upload in arduino menu `Tools` -> `Port` -> `*DEVICE* (Maple Mini)`

Then hit upload, second icon in menu or `Sketch` -> `Upload` or use Ctrl+U

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_upload.png)

After successful upload, you can disconnect module and test it out. 

If you like to revert to previous version download [this source code](https://github.com/tomaskovacik/audi_concert1_chorus1_volume_fix/blob/4796c14f472055f080f250cccaf39e9ffe173761/SW/audi_volume_fix_stm32/audi_volume_fix_stm32.ino) and use same procedure.
