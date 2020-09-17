To remove upper metal cover use screwdriver to pry it out at corners:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/opening_top_step1.jpg)

Then using Torx T-8 bit remove four screws at these locations:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/removing_tape_deck1.jpg)

After screws are removed, gently lift the circuit board on the left side of the deck

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/removing_tape_deck2.jpg)

Gently lift the left side of the tape deck an move it slightly to the left, exposing flat flex cable from heads, then remove the brown board with flex cable which goes to the mainboard:

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/removing_tape_deck3.jpg)

Desolder two resistors marked on next picture (I tape them inside the radio, I case I will need them for reverting to original state0

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/removing_resistors.jpg)

Solder two wires from the module as shown in this picture, wires are not always the same colour as shown, trace wires to holes on the module. Holes are marked on the upper side of the module (SDA and SCL). The wire from SDA must go to lower pad and the wire form SCL to the upper pad, they cannot be swapped!. This picture is with HW revision 1, pins on V2 and up are swapped so upper cable goes to upper resistor pad and so on) 

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/soldering_wires.jpg)

After the wires are connected, press module on Motorola MCU, the module must be installed almost all the way down to the mainboard.

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/soldering_wires2.jpg)

After powering radio with 12V, LED on the module will light up, if not then module did not have 5V supply from main MCU, check voltages based on this picture.

![](https://raw.githubusercontent.com/wiki/tomaskovacik/audi_concert1_chorus1_volume_fix/voltages.jpg)

If there is no 5V then 3.3V will not be present also. Missing 5V supply can be 2 whings: bad contact on 5V pin or on the ground pin, try pushing the module down more. If it pops out, put layers of cardboard on the module and then screw down tape deck, which will hold module down and you can test it. Another problem can be corroded pins on main MCU, clean them. Another problem can be solder or other debris on pins, also cleaning Motorola MCU will solve the problem.