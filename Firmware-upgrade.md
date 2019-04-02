# Requirements
 -  [Arduino SW](https://www.arduino.cc/en/main/software) with [stm32duino addon](https://wiki.stm32duino.com/index.php?title=Installation) (module has bootloader)
 - Installed [SlowSoftWire](https://github.com/felias-fogg/SlowSoftWire)
 - USB cable which can be cut for connecting module to computer

# Instalation of Arduino and support for stm32 (stm32duino)

 - follow instruction for your OS: [Getting Started with Arduino and Genuino products](https://www.arduino.cc/en/Guide/HomePage)

 - follow instruction for installing [stm32 support in arduino](https://wiki.stm32duino.com/index.php?title=Installation)

 - download this and install [SlowSoftWire](https://github.com/felias-fogg/SlowSoftWire), here is [howto](https://www.arduino.cc/en/guide/libraries#toc4) do it

 - download current version of software from this repository, [here](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/SW/audi_volume_fix_stm32/audi_volume_fix_stm32.ino) ,save link on your computer as audi_volume_fix_stm32.ino.

 - open audi_volume_fix_stm32.ino with arduino, arduino will ask if you like to put in folder "audi_volume_fix_stm32", hit OK

 ![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/question_ard.png)

 - then select stm32 generic mcu: menu `Tools` -> `Board` -> under `STM32F1 Boards (STM32duino.com)` select `Generic STM32F103C series`"

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_select_stm32.png) 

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