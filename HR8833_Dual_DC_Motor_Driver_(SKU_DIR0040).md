---
title: HR8833 Dual DC Motor Driver (SKU:DIR0040)
permalink: /HR8833_Dual_DC_Motor_Driver_(SKU:DIR0040)/
---

![HR8833 Dual DC Motor Driver](image/DRI0040_Motor_Driver.jpg "wikilink")

Introduction
------------

This is a ultra compact size Dual-H-Bridge dc motor driver (Based on HR8833), which could drive two way 1.5A DC brush motors up to 10V . It has the same footprint as your thumbnail suitable for projects with limited spaces.
Both sides of the module are desgined with standard XH2.54 pins, which allows you to plug it on a breadboard or prototype board.

Specifications
--------------

-   The logic part of the input voltage: 3.3-5V
-   Driven part of the input voltage Vs: 3.3-10V
-   Maximum continuous operating current: 1500mA(Single)
-   Support PWM speed control mode
-   Maximum power dissipation: 25W (T = 75 degree Celsius)
-   Working temperature:-20~85℃
-   Module Size: 18mm × 13mm

Pin Out
------------


|                                                            |                                                                 |
|------------------------------------------------------------|-----------------------------------------------------------------|
| ![center](image/200px-DRI0040_HR8833.png "wikilink") | |           |          |                                      |
                                                              |-----------|----------|--------------------------------------|
                                                              | **Grade** | **name** | **Functional Description**           |
                                                              | 1         | VCC      | Power 3.3V-5V or IO port output high |
                                                              | 2         | GND      | Negative power supply                |
                                                              | 3         | IB2      | B channel logic input 2              |
                                                              | 4         | IB1      | B channel logic input 1              |
                                                              | 5         | IA2      | A channel logic input 2              |
                                                              | 6         | IA1      | A channel logic input 1              |
                                                              | 7         | VM       | Motor drive power 3.3V-10V           |
                                                              | 8         | GND      | Negative power supply                |
                                                              | 9         | MB1      | B Output 1                           |
                                                              | 10        | MB2      | B Output 2                           |
                                                              | 11        | MA2      | A Output 2                           |
                                                              | 12        | MA1      | A Output 1                           |  |

Tutorial
--------

### ready

-   **hardware**
    -   UNO x1
    -   Motor driver-HR8833 x1
    -   Several DuPont line
-   **software**
    -   Arduino IDE version 1.6.8 [click to download Arduino IDE](https://www.arduino.cc/en/Main/Software)

## Wiring diagram
 ![Arduino Connection](image/800px-DRI0040_Arduino_Connection.png "wikilink")
{|border="1" cellspacing="0" align="center" cellpadding="5" width="500px" |- !style="background:\#7dc2f5"|channel logic input !style="background:\#7dc2f5"|digital port |- |align="center"|IA1 |align="center"|10 |- |align="center"|IA2 |align="center"|12 |- |align="center"|IB1 |align="center"|11 |- |align="center"|IB2 |align="center"|13 |}

### Sample code

``` cpp
/*
* @file Motor driver HR8833-Test.ino
* @brief HR8833-Test.ino  Motor control program
*
* control motor positive inversion
*
* @author lei.wu@dfrobot.com
* @version  V1.0
* @date  2016-4-13
*/
const int IA1=10;
const int IA2=12;
const int IB1=11;
const int IB2=13;

void setup() {
     pinMode(IA1, OUTPUT);
     pinMode(IA2, OUTPUT);
     pinMode(IB1, OUTPUT);
     pinMode(IB2, OUTPUT);
}

void loop() {
 MA1_Forward(200);//MA 1 road motor is transferred, PWM speed control
 delay(1000);
 MA2_Backward(200);//MA 2 road motor is transferred, PWM speed control
 delay(1000);
}

void MA1_Forward(int Speed1)
{
     analogWrite(IA1,Speed1);
     digitalWrite(IA2,LOW);
  }

void MA2_Backward(int Speed1)
{
    int Speed2=255-Speed1;
    analogWrite(IA1,Speed2);
    digitalWrite(IA2,HIGH);
  }

void MB1_Forward(int Speed1)
{
     analogWrite(IB1,Speed1);
     digitalWrite(IB2,LOW);
  }

void MB2_Backward(int Speed1)
{
    int Speed2=255-Speed1;
    analogWrite(IB1,Speed2);
    digitalWrite(IB2,HIGH);
  }
```

### result

Motor reversing

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)
More
------------


\[Schematic\]
\[HR8833 Datasheet\]
\[SVG file\]

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&keyword=DRI0002&category_id=0&description=1&model=1&product_id=66)
[DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DRI Series](/category:_DRI_Series "wikilink") [category: Motor Controllers](/category:_Motor_Controllers "wikilink") [category: source](/category:_source "wikilink") [category: Diagram](/category:_Diagram "wikilink")