---
title: 15A Single DC Motor Driver SKU: DRI0042
permalink: /15A_Single_DC_Motor_Driver_SKU:_DRI0042/
---

![15A Single DC Motor Driver SKU: DRI0042](image/DRI0042_sample.JPG "wikilink")

Introduction
------------

This is an ultra small DC motor driver for small scale projects using the popular IC - LM2575. This provides a powerful way to drive 36V @ 15A motors. UVLO (Under Voltage Latch-Out) features a safe guard for your system. It is very considerate to own an 5V output for Arduino or any other devices, and its interface includes ESD (electro-static discharge) protection.

Specification
------------



![Dimension](image/DRI0042_dimension_hole.jpg "wikilink")

-   Voltage supply: DC 12 ~ 36 V
-   Voltage supply limit: 6.5 ~ 40 V
-   Control signal Level (Compatible 3.3V/5V)
    -   High: DC 2.0 ~ 5.5 V
    -   Low: DC0 ~ 0.8 V
-   Maximum continuous operating current:
    -   12A (no heat sink)
    -   15A (with simple heat sink)
    -   20A (with Thick Heat Sink/ Cooling System)
-   Peak current: 110 A
-   Speed control: PWM
    -   Minimum valid Pulse Width: 200 ns
-   Maximum Output Current @5V: 500 mA
-   Working Temperature: -25 ~ 85 °C
-   Mounting Hole: M3
-   Dimension (Length \* Width \* Height): 55 x 55 x 20(mm)/2.165 x 2.165 x 0.787 (in)
-   Weight: 42g

Board Overview
------------



![500px](image/DRI0042_overall.png "wikilink")

:{| style="width:500px; height:440px; " |-style="background-color:\#D8F6FF;"

|style="text-align:center;" |**Num**||**Label**||**Description** |- |style="text-align:center;" | 1 || 9 - 36V|| Power Supply, + |- style="background-color:\#F3FCFF; " |style="text-align:center;" | 2 || PGND || Power Supply, GND/ - |- |style="text-align:center;" | 3 || 5VO ||

5V Output, you can use this power to feed Arduino through Arduino's 5V port, NOT Vin which requires 7-12V input

|- style="background-color:\#F3FCFF;" |style="text-align:center;" | 4 || PWM || Speed control signal input 　 |- |style="text-align:center;" | 5 || IN1 || Motor steering control signal input 1, **Note1** |- style="background-color:\#F3FCFF;" |style="text-align:center;" | 6 || IN2 || Motor steering control signal input 2 |- |style="text-align:center;" | 7 || COM || GND |- style="background-color:\#F3FCFF;" |style="text-align:center;" | 8 || OUT2 || Motor_+ |- |style="text-align:center;" | 9 || OUT1 || Motor_- |}

**Control Method**

------------------------------------------------------------------------

:{| style="width:500px; height:260px; " |-style="background-color:\#D8F6FF;"

|style="text-align:center;"|**IN1**||**IN2** ||**PWM**||**OUT1, OUT2 Motor Behavior** |- |style="text-align:center;"| 0 || 0 || x || Stop |- style="background-color:\#F3FCFF; " |style="text-align:center;"| 1 || 1 || x || Vacant |- |style="text-align:center;"| 1 || 0 || 1 || Forward 100% |- style="background-color:\#F3FCFF;" |style="text-align:center;"| 0 || 1 || 1 || Reverse 100% |- |style="text-align:center;"| 1 || 0 || PWM || Forward at PWM speed |- style="background-color:\#F3FCFF;" |style="text-align:center;"| 0 || 1 || PWM || Reverse at PWM speed |}


**In this table**

-   "0": TTL_Low
-   "1": TTL_High
-   "PWM": PWM speed setting
-   "x": Any TTL, and it is default TTL_Low while no PWM signal.

:{|style="background-color:\#FCF8E3;color:\#8A6D3B;" |style="padding: 10px;"| **Note1**: IN1 & IN2

To protect your motor, before switching the motor steering direction, make sure firstly to BRAKE motor by setting **IN1 - 0 & IN2 - 0**, especially when the PWM was set as 100%, full speed. And the suggestion time to brake is &gt;0.1S, depending on your motor. |}

Tutorial
--------

Here you will learn how to use PWM signal to control the motor through this motor driver, do some wiring according to the Connection Diagram below, and then upload the sample code below to the Arduino card, here we use a UNO as the controller, you could see your motor run forward for 3 second and then run reversely for another 3 seconds and repeat this behavior then.

This tutorial will cover how to use PWM to control a motor using the shield.

## Requirements


-   **Hardware**
    -   1 x DFRduino UNO (or similar)
    -   1 x DC Motor Driver
    -   1 x DC Motor
    -   1 x Fuse@20A
    -   Jumper wires

<!-- -->

-   **Software**
    -   Arduino IDE, \[<https://www.arduino.cc/en/Main/Software>| Click to Download Arduino IDE from Arduino®\]

### Connection Diagram


![650px](image/DRI0042_conection_with_mc.png "wikilink")

:{|style="padding:10px; " |-style="vertical-align:top;" |![left](image/warning_yellow.png "wikilink") |style="background-color:\#F2DEDE; color:\#B84442; padding: 5px; "|![Back view, conductive layer](image/DRI0042_conductive_layer_backside.png "wikilink")

-   **Facility Safety and the Personal Safety:**
    1.  Please add a fuse@20A between the Power source and the module (9-36V).
    2.  The **5VO** port is for 5V output for other module, can NOT be used as Power_In.

<!-- -->

-   **Installation Tips**
    1.  The module needs a cooling system once your motor runs over 15 amps, like [Electronics Blower Fan](http://www.dfrobot.com/index.php?route=product/product&product_id=793&search=cooling&description=true), [Heatsink](http://www.dfrobot.com/index.php?route=product/search&search=Heatsink%20&category_id=48&description=true), etc.
    2.  The [backside](http://www.dfrobot.com/wiki/images/b/b1/DRI0042_conductive_layer_backside.png) of the driver, as right-hand picture shows, that its conducting layer can be very wide, so you should take some measurements to ensure it won't **short-circuit**, like applying 1mm layer conductive epoxy or any other similar materials.

|}

**Important: Pluggable Connector**

------------------------------------------------------------------------

You may find that the connector is designed as pluggable type to adapt with Male or Female wires.


![pluggable connector](image/DRI0042_pluggable_connector.jpg "wikilink")

### Sample Code

``` cpp
/*
* @file Motor driver DRI0042_Test.ino
* @brief DRI0042_Test.ino  Motor control program
*
* control motor positive inversion
*
* @author bernie.chen@dfrobot.com
* @version  V1.0
* @date  2016-8-10
*/
const int IN1=5;
const int IN2=4;
const int PWM=6;

void setup() {
     pinMode(IN1, OUTPUT);
     pinMode(IN2, OUTPUT);
     pinMode(PWM, OUTPUT);
}

void loop() {
 Motor_Brake();
 delay(100);
 Motor_Forward(200);//Forward, PWM setting 0-255
 delay(3000);
 Motor_Brake();
 delay(100);
 Motor_Backward(200);//Reverse, PWM setting 0-255
 delay(3000);
}

void Motor_Forward(int Speed) {
     digitalWrite(IN1,HIGH);
     digitalWrite(IN2,LOW);
     analogWrite(PWM,Speed);
}

void Motor_Backward(int Speed) {
     digitalWrite(IN1,LOW);
     digitalWrite(IN2,HIGH);
     analogWrite(PWM,Speed);
}

void Motor_Brake(){
     digitalWrite(IN1,LOW);
     digitalWrite(IN2,LOW);
}
```

FAQ
---

|                                             |
|---------------------------------------------|
| '''Q1. '''General Arduino Problems/FAQ/Tips |


'''A. '''Click [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

:{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions, advice or cool ideas to share, please visit the [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1512&sort=p.date_added&order=DESC#.V7alabh96Uk) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

