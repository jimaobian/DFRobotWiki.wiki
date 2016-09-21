---
title: Digital Infrared motion sensor (SKU:SEN0018)
permalink: /Digital_Infrared_motion_sensor_(SKU:SEN0018)/
---

![Digital Infrared motion sensor (SKU:SEN0018)](image/DSC4819-600x600.jpg "wikilink")

Introduction
------------

This is a simple to use motion sensor. Power it up and wait 1-2 seconds for the sensor to get a snapshot of the still room. If anything moves after that period, the 'alarm' pin will go low.

Specification
-------------

-   Type: Digital
-   Supply Voltage:3～5V
-   Current:50μA
-   Working temperature:0℃～＋70℃
-   Output level(HIGH):4V
-   Output level(LOW):0.4V
-   Detect angle:110 Degree
-   Detect distance:7 meters
-   Size:28mm×36mm
-   Weight:25g

Application
-----------

-   Automatic door
-   Infrared burglar alarm
-   The highway vehicle traffic counter

Pinout
------

|                                                      |                                                                                            |
|------------------------------------------------------|--------------------------------------------------------------------------------------------|
| ![border](image/Infrared_Sensor_new1.jpg "wikilink") | |         |                                                                              |
                                                        |---------|------------------------------------------------------------------------------|
                                                        | **Num** | **Label**                                                                    |
                                                        | 1       | Digital Signal Out                                                           |
                                                        | 2       | VCC                                                                          |
                                                        | 3       | GND                                                                          |
                                                        | 4       | **Jumper Selection**: Repeatable trigger and unrepeatable trigger selection.

                                                                   -   **H**: Repeatable trigger
                                                                   -   **L**: Unrepeatable trigger                                               |
                                                        | 5       | **Potentiometer**: To adjust trigger latency from 0.5s to 50s.               |  |

Tutorial
--------

### Connection Diagram

![Motion sensor Connection diagram](image/Connect_SEN0018_new.png "wikilink")

### Sample Code

``` cpp

 const int buttonPin = 2;
  const int ledPin =  13;
  void setup() {
    pinMode(ledPin, OUTPUT);
    pinMode(buttonPin, INPUT);
  }
  void loop()
  {
     if (digitalRead(buttonPin) == HIGH)
     {
       digitalWrite(ledPin, HIGH);
     }
     else {
       digitalWrite(ledPin, LOW);
     }
  }


```

### Result

When sensors detect people closed, the light will be lighted.

FAQ
---

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Clike [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any question/advice/cool idea to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

-   [Schematic SEN0018](https://github.com/leffhub/Storage4Share/blob/master/DFRobot%20SEN0018%20PIR%20Motion%20sensor%20%20SCH.pdf)

:![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&keyword=sen0018&category_id=0&description=1&model=1&product_id=119) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")