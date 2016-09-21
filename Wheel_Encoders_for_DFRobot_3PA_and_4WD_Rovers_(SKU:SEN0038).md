---
title: Wheel Encoders for DFRobot 3PA and 4WD Rovers (SKU:SEN0038)
permalink: /Wheel_Encoders_for_DFRobot_3PA_and_4WD_Rovers_(SKU:SEN0038)/
---

![Wheel Encoders for DFRobot 3PA and 4WD Rovers SKU:SEN0038](image/FIT0029_AS_04.jpg "wikilink")

Introduction
------------

This encoders are designed for DFRobot 3PA and AWD Rovers. It can give you the rotation degree of the wheels. Encoder uses non-contact method to convert the angular displacement signals. Best fit with Micro DC Geared Motor.
It includes encoders, plastic tube, paper-mediated gasket etc.

### Specification

Voltage:+5V
Current:&lt;20mA
Resolution:20 PPR
Weight:20g

### Sample Code

``` cpp
// #
// # Editor     : Lauren from DFRobot
// # Date       : 17.01.2012

// # Product name: Wheel Encoders for DFRobot 3PA and 4WD Rovers
// # Product SKU : SEN0038

// # Description:
// # The sketch for using the encoder on the DFRobot Mobile platform

// # Connection for Uno or other 328-based:
// #        left wheel encoder  -> Digital pin 2
// #        right wheel encoder -> Digital pin 3
// # Note: If your controller is not 328-based, please check https://www.arduino.cc/en/Reference/AttachInterrupt for proper digital pins.


#define LEFT 0
#define RIGHT 1

long coder[2] = {
  0,0};
int lastSpeed[2] = {
  0,0};


void setup(){

  Serial.begin(9600);                            //init the Serial port to print the data
  attachInterrupt(LEFT, LwheelSpeed, CHANGE);    //init the interrupt mode for the digital pin 2
  attachInterrupt(RIGHT, RwheelSpeed, CHANGE);   //init the interrupt mode for the digital pin 3

}

void loop(){

  static unsigned long timer = 0;                //print manager timer

  if(millis() - timer > 100){
    Serial.print("Coder value: ");
    Serial.print(coder[LEFT]);
    Serial.print("[Left Wheel] ");
    Serial.print(coder[RIGHT]);
    Serial.println("[Right Wheel]");

    lastSpeed[LEFT] = coder[LEFT];   //record the latest speed value
    lastSpeed[RIGHT] = coder[RIGHT];
    coder[LEFT] = 0;                 //clear the data buffer
    coder[RIGHT] = 0;
    timer = millis();
  }

}


void LwheelSpeed()
{
  coder[LEFT] ++;  //count the left wheel encoder interrupts
}


void RwheelSpeed()
{
  coder[RIGHT] ++; //count the right wheel encoder interrupts
}
```

Assembly Guide
--------------

![center](image/FIT0029_AS_01.jpg "wikilink") Step1:

![center](image/FIT0029_AS_02.jpg "wikilink") Step2:

![center](image/FIT0029_AS_03.jpg "wikilink") Step3:

![center](image/FIT0029_AS_04.jpg "wikilink")

FAQ
---

![Serial monitor](image/SEN0038.png "wikilink")

|                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| '''Q. '''The feedback value is full that the Serial monitor is always printing value around 25903 and 25344, no matter of the motor running or not. |


'''A. '''The first parameter in the interrupt function ' attachInterrupt ' means the interrupt number that is just number 0 and 1, not the interrupt pin number.[read more](http://wiki.dfrobot.com.cn/index.php?title=Arduino%E7%BC%96%E7%A8%8B%E5%8F%82%E8%80%83%E6%89%8B%E5%86%8C#attachInterrupt.28.29)

Encoder Schematics
------------------

[Encoder Schematics](http://www.dfrobot.com/wiki/images/b/b9/FIT0029_Encoder_Schematics.png)
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Wheel Encoders for DFRobot 3PA and 4WD Rovers (SKU:SEN0038)](http://www.dfrobot.com/index.php?route=product/product&keyword=SEN0038&category_id=0&description=1&model=1&product_id=98) [category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Motors-Servos](/category:_Motors-Servos "wikilink") [category: source](/category:_source "wikilink")