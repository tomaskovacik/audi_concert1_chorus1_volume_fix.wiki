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
82 23 5A 99 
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
```
8 81 23 
82 AD 2A E3 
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



comunication for 2B adress:


```