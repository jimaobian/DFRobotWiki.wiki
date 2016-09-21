---
title: IIC to GPIO Shield V2.0 SKU: DFR0013
permalink: /IIC_to_GPIO_Shield_V2.0_SKU:_DFR0013/
---

![IIC to GPIO Shield V2.0](image/DFR0013_V2.jpg "wikilink")

Introduction
------------

Having troubles with inadequate digital I/O when using Arduino with robots or interactive media? This IIC to GPIO shield helps you solve the problem, Arduino has only two data lines (SCL-Analog PIN5, SDA-Analog PIN4) and IIC can transfer I / O module communication, to convert the 16 digital IO ports, read-write. 8 simultaneous parallel modules, each module can be set to address.​

Specification
-------------

-   Module power supply: +5 V
-   16 Digital I/O port comes with internal pull-up
-   Can be set to eight addresses (address range of 0x20 ~ 0x27)
-   8 modules simultaneously in parallel (IIC bus need to pull together)
-   Module Size: 56x53mm (2.21x2.08 in)

Board Overview
--------------

![IIC to GPIO Shield V2.0](image/DFR0013_SVG.png "wikilink")

**Plug** = **0**
**Unplug** = **1**

|     |     |     |                |
|:---:|:---:|:---:|:--------------:|
|  A2 |  A1 |  A0 |   IIC Address  |
|  0  |  0  |  0  | 0x20 (Default) |
|  0  |  0  |  1  |      0x21      |
|  0  |  1  |  0  |      0x22      |
|  0  |  1  |  1  |      0x23      |
|  1  |  0  |  0  |      0x24      |
|  1  |  0  |  1  |      0x25      |
|  1  |  1  |  1  |      0x26      |
|  1  |  1  |  1  |      0x27      |

Tutorial
--------

### Requirements

-   **Hardware**
    -   [DFRduino UNO](http://www.dfrobot.com/index.php?route=product/product&product_id=838&search=uno&description=true#.Vu_Li_mqqAw) x1
    -   [IIC to GPIO Shield V2.0](http://www.dfrobot.com/index.php?route=product/product&product_id=294&search=DFR0013&description=true#.Vu_LsfmqqAw) x1
    -   [Button module](http://www.dfrobot.com/index.php?route=product/product&product_id=73&search=button&description=true#.Vu_LyvmqqAw)
    -   [LED module](http://www.dfrobot.com/index.php?route=product/product&product_id=232&search=LED+module&description=true&category_id=48&page=2#.Vu_MAPmqqAw)

<!-- -->

-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

## Connection Diagram
 ![IIC to GPIO Shield V2.0](image/DFR0013_connection.png "wikilink")

### Sample Code

In this section, we will use an Arduino library written by nicoverduin
[Github Library.](https://github.com/nicoverduin/PCA9555) [About Library installation.](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

``` cpp
#if defined(ARDUINO) && ARDUINO >= 100
#include "Arduino.h"
#else
#include "WProgram.h"
#endif

#include "clsPCA9555.h"
#include "Wire.h"


PCA9555 ioport(0x20);

void setup()
{
  ioport.pinMode(7, OUTPUT); //Set GPIOs pinMode LED
  ioport.pinMode(8, INPUT);  //Button
}

void loop()
{
  if (ioport.digitalRead(ED8) == LOW) {
    ioport.digitalWrite(7, LOW);                  //Turn off Led
  }

  if (ioport.digitalRead(ED8) == HIGH) {
    ioport.digitalWrite(7, HIGH);                 //Turn on Led
  }

}
```

Library Explanation
------------


### Library Functions

-   **pinMode()** same as standard Arduino
-   **digitalRead()** same as Arduino
-   **digitalWrite()** same as Arduino

### Pin map

P0.0~P0.7 map to GPIO 0 ~ 7 or ED0 - ED7
P1.0~P1.7 map to GPIO 8 ~ 15 or ED8 - ED15

FAQ
---

There are no questions about this product yet. If you have any problems or suggestions, you are welcome to email us or post on the DFRobot forum!

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

[history wiki page V1.0](http://www.dfrobot.com/wiki/index.php?title=Arduino_I2C_to_GPIO_Module_(SKU:DFR0013)#Discussion)
[datasheet.pdf PCA9555 datasheet](http://www.dfrobot.com/image/data/DFR0013/PCA9555)
[Schematic V2.0](https://github.com/Arduinolibrary/DFRobot_IIC_to_GPIO_Shield_V2.0/raw/master/IIC%20to%20GPIO%20Shield%20V2.pdf)
[Layout V2.0](https://github.com/Arduinolibrary/DFRobot_IIC_to_GPIO_Shield_V2.0/raw/master/IIC%20to%20GPIO%20Shield%20V2%20Layout.pdf)
[svg files](https://github.com/Arduinolibrary/DFRobot_IIC_to_GPIO_Shield_V2.0/raw/master/DFR0013.svg)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=294&search=dfr0013&description=true#.Vu-2XfmqqAw) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

