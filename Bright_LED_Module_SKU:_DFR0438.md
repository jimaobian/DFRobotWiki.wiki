---
title: Bright LED Module SKU: DFR0438
permalink: /Bright_LED_Module_SKU:_DFR0438/
---

![Bright LED Module SKU: DFR0438](image/DFR0438.jpg "wikilink")

Introduction
------------

The Bright LED module is designed for some special application. It's using a very bright LED component as its light source. Compatible with DFRobot gravity 3-Pin interface, plug and play. What you need is just a digital signal, you can drive it directly. Besides, the LED is so bright that do not look directly at the light.

Specification
-------------

-   Operating Voltage: 5VDC
-   Opearting Current: 20mA (Max)
-   Dimension: 30\*22(mm)/1.18\*0.86 (in)

Board Overview
--------------


![450px](image/Bright_LED_Module_DFR0438_Pin_def.png "wikilink")

Tutorial
--------

### Requirements

-   **Hardware**
    -   UNO x1
    -   Bright LED Module x1
    -   Some wires
-   **Software**
    -   Arduino IDE [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

## Connection Diagram



![600px](image/Bright_LED_Module_DFR0438_wiring_UNO.png "wikilink")

### Sample Code

``` cpp
void setup() {
  // initialize digital pin 13 as an output.
   pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);    // turn the LED on (HIGH is the voltage level)
   delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

### Result

This simple sample code will turn on and off this LED module every one second. And the brightness is depend on the voltage it gets from Arduino. (Maximum is 5V.)

FAQ
---

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Click [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

:{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any question/advice/cool idea to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More Documents
--------------

-   [Schematic](https://github.com/Arduinolibrary/DFRobot_Bright_LED_Module/raw/master/Bright%20LED%20Schematic.pdf)
-   [3528 LED datasheet](https://github.com/leffhub/Storage4Share/raw/master/DFR0438%20%203528CWD-19(1210%20white).pdf)
-   [SVG file (Github, right click to save SVG pic)](https://github.com/leffhub/Storage4Share/blob/master/DFR0438%20wiring.svg)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1511&search=DFR0438&description=true#.V7arqfmqqAx) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)