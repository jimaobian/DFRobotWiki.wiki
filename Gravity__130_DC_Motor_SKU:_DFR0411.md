---
title: Gravity: 130 DC Motor SKU: DFR0411
permalink: /Gravity:_130_DC_Motor_SKU:_DFR0411/
---

![Gravity: 130 DC Motor](image/DFR0411.JPG "wikilink")

Introduction
------------

Gravity 130 DC motor is a very interesting module, the module does not need additional motor driver board, you can use Arduino board to drive it easily. And the speed control could be realized with PWM　signal. Very popular with DIY project

Specification
-------------

-   Operating Voltage: 5v
-   Interface type: Gravity 3-pin digital sensor interface
-   Dimension: 52 \* 27 mm
-   Weight: 40 g

Tutorial
--------

We will use Arduino to control module speed.

{|style="width: 100%;background-color:\#F9E3B8;" |

#### Preparation

|}

-   **Hardware**
    -   [DFRduino UNO R3](http://www.dfrobot.com/index.php?route=product/product&product_id=838&search=uno&description=true#.Vt-KRPmqqAw) x1
    -   [IO Expansion Shield for Arduino V7.1](http://www.dfrobot.com/index.php?route=product/product&product_id=1009&search=7.1&description=true#.Vt-KXvmqqAw) x1
    -   130 DC motor module x1
-   **Software**
    -   Arduino IDE Version 1.6.5 [Download Arduino IDE](https://www.arduino.cc/en/Main/Software)

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Connection

|}

![connection diagram](image/DFR0411_Connection.png "wikilink")
{|style="width: 95%;background-color:\#FFEFCF;" |

#### Sample code

|} Copy the sample code, and paste it in the Arduino IDE

|                                                                  |
|------------------------------------------------------------------|
| /* 130 DC Motor
      by DFRobot <https:www.dfrobot.com>

     */

     int motorPin = 3;   //Motor drive pin D3
     int motorSpeed;     //Define motor speed

     void setup()
     {
       Serial.begin(9600);
     }

     void loop()
     {

       for(motorSpeed = 0 ; motorSpeed <= 255; motorSpeed+=5)
       {
         analogWrite(motorPin, motorSpeed);   //PWM speed control
         delay(30);
       }
       for(motorSpeed = 255 ; motorSpeed >= 0; motorSpeed-=5)
       {
         analogWrite(motorPin, motorSpeed);   //PWM speed control
         delay(30);
       }
     }                                                             |

FAQ
---

There are no questions about this product yet. If you have any problems or suggestions, you are welcome to email us or post on the DFRobot forum!

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

[Schematic](https://github.com/Arduinolibrary/DFRobot_130_DC_module/raw/master/130%20DC%20Motor%20Module.pdf)
[SVG file](https://github.com/Arduinolibrary/DFRobot_130_DC_module/blob/master/Connection%20diagram.zip)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1427&sort=p.date_added&order=DESC#.V5G5AfmqqAw) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

