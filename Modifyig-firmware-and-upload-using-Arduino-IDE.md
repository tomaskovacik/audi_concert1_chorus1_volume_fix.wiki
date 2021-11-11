# Requirements
 -  [Arduino SW](https://www.arduino.cc/en/main/software) with [stm32duino addon](https://github.com/rogerclarkmelbourne/Arduino_STM32/) (module has bootloader)
 - Installed [SlowSoftWire](https://github.com/felias-fogg/SlowSoftWire)
 - USB cable which can be cut for connecting module to computer

# Instalation of Arduino and support for stm32 (stm32duino)

 - follow instruction for your OS: [Getting Started with Arduino and Genuino products](https://www.arduino.cc/en/Guide/HomePage)

 - open Arduino, then in the menu go to "File->Preferencies"

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies.png)

 - in pref. dialogue click on "edit" icon next to "Aditional Board manager URLs:" and add new board manager url form stm32 support "https://dan.drown.org/stm32duino/package_STM32duino_index.json"

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies2.png)

 - click [OK] in all dialogues and open board manager (menu -> Tools -> Board: "XXXXXX"-> Boards Manager (at the top of list))
 - in Boards Manager, type into search dialoguq "stm32" and then press [Install] "STM32F1xx/GD32F1xx boards by stm32duino version xxxx.xx.xx" and hit [Close] button. 

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_preferencies3.png)

 - download and install [SlowSoftWire](https://github.com/felias-fogg/SlowSoftWire), here is [howto](https://www.arduino.cc/en/guide/libraries#toc4) do it

 - create directory audi_volume_fix_stm32

 - download two file from [here](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/SW/audi_volume_fix_stm32/audi_volume_fix_stm32.ino) save link on your computer as audi_volume_fix_stm32.ino in directory audi_volume_fix_stm32 and [here](ihttps://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/SW/audi_volume_fix_stm32/audi_concert_panel.h) save as audi_concert_panel.h in directory audi_volume_fix_stm32

 - open audi_volume_fix_stm32.ino with arduino

 - then select stm32 generic mcu: menu `Tools` -> `Board: "XXXXXX" ` -> under `STM32F1 Boards (Arduino_STM32)` select `Generic STM32F103C series`"

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/arduino_select_stm32_new.png) 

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
