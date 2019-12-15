# PLCC52 socket

For best contact with motorola mcu on main board of radio, inner part of PLCC socket need to be cut out. 

- cut small bridges between inner and outer part using small side cutters and cutout inner big plastic part of socket:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble1.jpg)

- using a knife or similar tool to break plastic bridges over metal pins, the tool has to be flat, so it is supported on plastic part of socket not on the springy part of the pins, this will cause deformation and later bad contact with motorola mcu leading to not working unit!

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble2.jpg)

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble3.jpg)

 - finished modified socket, ready to be soldered

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble4.jpg)

- start with one pin of socket, then on the opposite side solder second one, make sure the pins are aligned with PCB pads.

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble5.jpg)

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble6.jpg)

 - solder all 52 pins, inspect soldering for solder bridges!

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble7.jpg)

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/assemble8.jpg)

- solder other smd components with your preferred method:
  - crystals using hot-air, as they have pads only on the bottom, so they are difficult to solder using soldering iron. (If you have kit from my [tindie store](https://www.tindie.com/products/tomaskovacik/volume-fix-for-audi-concert1chorus1/) crystal are already solder on PCB).
  - STM32 mcu
  - resistors, capacitors, etc
  - Two wires for connection to TDA sound processor

For placement refer to assemble plan:

![](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/HW/audi_concert1_chorus1_volume_fix/assemble_plan1_0.png)

Two wires for connection to TDA sound processor (yellow and red ones)

![](https://raw.githubusercontent.com/tomaskovacik/audi_concert1_chorus1_volume_fix/master/Pics/20181003_170247.jpg)