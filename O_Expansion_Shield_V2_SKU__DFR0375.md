---
title: Cookie I O Expansion Shield V2 SKU: DFR0375
permalink: /Cookie_I/O_Expansion_Shield_V2_SKU:_DFR0375/
---

![IO Expansion Shield V2 SKU:DFR0375](image/DFRXXXXXX.JPG "wikilink")

Introduction
------------

The Cookie I/O expansion shield is designed for beginners to electronics. The shield is directly compatible with the Boson kit. We have implemented fail-safe systems to prevent bad connections from destroying the board. The board is protected from reverse voltage input. And connector ports only accept connections the correct way around. These fail safes make the board ideal for beginners and classroom settings - no need to worry about your students making the wrong connections!

Features
--------

-   6 x PH2.0-3P interface digital ports: D3, D5, D6, D9, D10, D11
-   6 x PH2.0-3P Interface analog ports: A0 - A5
-   Two I2C ports, PH2.0-4P Interface
-   5V or 3.3V power supply (selected via power jumper cap)
-   Size: 58 \* 52 mm / 2.28 \* 2.04 inches

Pin Definitions
---------------

![850px](image/DFR0375注释图形.png "wikilink")

Details
-------

### Digital & Analog

![650px](image/DFR0375整个图形.png "wikilink")

**"D": represents digital signal**
**"A": represents analog signal**

One of the biggest benefits of the I/O expansion shield is increased power and GND pins, allowing you to connect more sensors.

    * Green: digital signal
    * Blue: analog signal
    * Red: VCC
    * Black: GND

![650px](image/dfr0375-senor.png "wikilink")

-   This is DFRobot's **Gravity Interface**. Digital and analog connections are easy to recognize and support most of DFRobot's I/O expansion shields and modules. Search **"Gravity"** in the DFRobot store to find compatible modules.

### 3.3V / 5V Power Switching

The shield is compatible with 3.3V and 5V logic. Select desired voltage by shorting either the 3.3 or 5v pins as pictured.

![450px](image/DFR0375电源切换.png "wikilink")

Cookie I/O Expansion Shield Applications
----------------------------------------

**You will need:**

-   **Hardware**
    -   UNO Dashboard x1
    -   DFR0375 Expansion Shield x1
    -   Analog Sensors (Ambient Light Sensor) x1
    -   Jumper Cables

<!-- -->

-   **Software**
    -   Arduino IDE V1.6.5 [click to download Arduino IDE](https://www.arduino.cc/en/Main/Software)

-   Sample Code

``` cpp

int light=0;

void setup() {
  // put your setup code here, to run once:
  pinMode(3,OUTPUT);
  Serial.begin(9600);
}
void loop() {
  // put your main code here, to run repeatedly:
  light=analogRead(0);
  Serial.println(light);
  if(light>100)
    digitalWrite(3,HIGH);
  else  digitalWrite(3,LOW);
  delay(100);
}
```

When there is low ambient light, the LED will turn ON. ![500px](image/DFR0375.png "wikilink")

FAQ
---

|                                                                                                                |
|----------------------------------------------------------------------------------------------------------------|
| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |

More
------------


[Schematic](https://github.com/Arduinolibrary/DFRobot_Cookie_IO_expansion_shield/raw/master/Cookie%20IO%20Expansion%20shield%20V2.0%20Schematic.pdf)
[Layout](https://github.com/Arduinolibrary/DFRobot_Cookie_IO_expansion_shield/raw/master/Cookie%20IO%20Expansion%20shield%20V2.0%20Layout.pdf)
[SVG file](https://github.com/Arduinolibrary/DFRobot_Cookie_IO_expansion_shield/raw/master/DFR0375.svg)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1447&sort=p.date_added&order=DESC#.V5G3yfmqqAw) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

