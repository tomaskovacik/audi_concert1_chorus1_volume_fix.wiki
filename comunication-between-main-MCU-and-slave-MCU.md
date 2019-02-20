I2C comunication, slave address is 0x55

snifed by this code for stm32:

```c
#include <Wire_slave.h> //wireslave for stm32, there is no single lib for slave/master

#define I2C_7BITADDR 0x55
const byte MY_ADDRESS = I2C_7BITADDR;

void setup() {
  // put your setup code here, to run once:
  Wire.begin (MY_ADDRESS);
  Wire.onReceive (receiveEvent);
  Serial.begin(115200);
}

void loop() {
  // put your main code here, to run repeatedly:

}

void receiveEvent (int howMany)
{
  //Serial.print(F("grabing i2c: wdp: ")); Serial.print(wdp);// Serial.print(F(" howmany: "); Serial.println(howMany);
  for (uint8_t i = 0; i < howMany; i++) {

    Serial.print(Wire.read(),HEX);
    Serial.print(" ");
  }
Serial.println();
}  // end of receiveEvent
```

sniffed comunication:

SLAVE adress is 0x55
MASTER address is 0x2B

examples of comunication:

master to slave:

![master to slave](master_to_slave_i2c.png)


slave to master:

![slave to master](slave_to_master_i2c.png)


Show frequency:
```
8 81 23 
```
Actual frequency packet:
```
82 C9 1A FF
/*
for 107.6MHz:
0xC9 = 201 (875+201)/10 = 107,6
0x1A = memory 1
0xFF = crc? or somehthing ..?
*/
```

Show text:
```
8 82 24 //text mode
```

Actual packet with ascii data:
```
A4 52 41 44 49 4F 5F 46 4D 6F
/* RADIO FM 
0x6F = some sort of crc?
*/
```

cd mode:
```
8 85 27
```

here is i2c dump for 0x55 slave:

FIS is showing : 


107.6

FM1-1
```
8 82 24 
82 C9 1A FF 
8 81 23 
```

SEARCH
```
82 12 A 38 
82 12 A 38 
82 12 A 38 
8 81 23 
82 12 A 38 
82 12 A 38 
82 12 A 38 
8 81 23 
82 12 A 38 
8 81 23 
82 12 A 38 
82 12 A 38 
8 81 23 
82 12 A 38 
```

RADIO FM

FM1
```
8 82 24 
8 82 24 
A4 52 41 44 49 4F 5F 46 4D 6F 
8 82 24 
````

91.0

FM1-5
```
82 23 5A 99 //875+35=910/10=91,0 // memory position 5
8 81 23 
82 23 5A 99 
8 81 23 
82 23 5A 99 
82 23 5A 99 
8 81 23 
82 23 5A 99 
8 81 23 
```

RADIO FM

FM1-6
```
8 81 23 
82 12 6A 98 
8 81 23 
82 12 6A 98 
8 81 23 
82 12 6A 98 
8 81 23 
82 12 6A 98 
82 12 6A 98 
8 81 23 
82 12 6A 98 
82 12 6A 98 
8 81 23 
A4 52 41 44 49 4F 5F 46 4D 6F 
8 82 24 
```

EUROPA 2

FM1-2

(pref: 104.8Mhz)
```
8 81 23 
82 AD 2A E3 //875+173=1048/10=104.7 memory 2
8 81 23 
A4 45 55 52 4F 50 41 20 32 4C 
8 82 24 
```


CD01

TR01

```
8 85 27 
2 8D 29 
8 85 27 
8 85 27
```

CD06

TR01

```
8 85 27 
2 C6 62 
8 85 27 
```

CD02

TR01

```
8 85 27 
2 C2 6E 
8 85 27 
```

CD02

TR01

```
CD02

TR02

```
8 85 27 
2 85 21  << probably only ACK of some sort for change of track goes UP/RIGHT
8 85 27
``` 
```
8 85 27 
2 84 20 << probably only ACK of some sort for change of track goes DOWN/LEFT
8 85 27
```



comunication for 2B adress (using https://github.com/rricharz/i2c-sniffer-100kBaud-Arduino-Mega THX!)

but this output is strange, did not correlate with picture above (logic analyzer output on i2c, when are data transfered to 2B device) 

this is in CD mode, on chorus radio (hacked, should not be problem ... )

CD1 TR68 -> pressing button "FR"  -> CD1 TR67
```
Dev=55 W Data=02 42 10 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 00*33*00 00 41 25 
Dev=2B W Data=D6 00 28*7F*00 36 2A*
Dev=55 W Data=08 42*13*
```

CD1 TR67 -> pressing button "FR"  -> CD1 TR66
```
Dev=55 W Data=02 42 10 25 
Dev=2B W Data=46 3A 00 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=D4 00*33 00 00 40*
Dev=2B W Data=D6 00 28*7F*00 36 2A*
Dev=55 W Data=08 42*13*
```

CD1 TR01 -> CD1 TR02
```
Dev=55 W Data=02 42*10*
Dev=2B W Data=46 3A 00 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=D4 00*01 00 00 16*
Dev=2B W Data=D6 00 28*7F*00 36 2A*
Dev=55 W Data=08 42*13*
```

CD1 TR02 -> CD1 TR03
```
Dev=55 W Data=02 42*10*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 00*01*00 00 17 25 
Dev=2B W Data=D6 00 28*7F*00 36 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06
```

CD1 TR03 -> CD1 TR02
```
Dev=55 W Data=02 42 10 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 00*01 00 00 16*
Dev=2B W Data=D6 00 28*7F*00 36 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06
```

CD1 TR01 -> CD2 TR01 -> CD3 TR01 -> CD4 TR01 -> CD5 TR01 -> CD6 TR01
```
Dev=55 W Data=02 61 37 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 01 00*00 1C 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06 25 
Dev=2B W Data=D6 00 08 7F*00 15*
Dev=55 W Data=08 42*13*

Dev=2B W Data=D6 00 18 7F*00 25*
Dev=55 W Data=08 42*13*

Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 01*00*00 0A 19 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06 25 
Dev=2B W Data=D6 00 08 7F*00 15*
Dev=55 W Data=08 42*13*

Dev=2B W Data=D6 00 18 7F*00 25*
Dev=55 W Data=08 42*13*

Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 02 00*00 11 20*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06 25 
Dev=2B W Data=D6 00 08 7F*00 15*
Dev=55 W Data=08 42*13*

Dev=2B W Data=D6 00 18 7F*00 25*
Dev=55 W Data=08 42*13*

Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 02*00*00 11 21 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06 25 
Dev=2B W Data=D6 00 08 7F*00 15*
Dev=55 W Data=08 42*13*

Dev=2B W Data=D6 00 18 7F*00 25*
Dev=55 W Data=08 42*13*

Dev=55 W Data=08 42*13*
Dev=2B W Data=46 3A 00 25 
Dev=2B W Data=D4 02*00*00 11 21 2A*
Dev=55 W Data=08 42*13*
Dev=2B W Data=46 38 06 25 
Dev=2B W Data=D6 00 08 7F*00 15*
Dev=55 W Data=08 42*13*
```