---
title: Joystick Module For Arduino (SKU:DFR0061)
permalink: /Joystick_Module_For_Arduino_(SKU:DFR0061)/
---


Introduction
------------

![Joystick Module For Arduino (SKU:DFR0061)](image/Joystick_Module_For_Arduino.jpg "wikilink")

Lots of robot projects need joystick. This module provides a affordable solution to that. Simply connect to two analog inputs, the robot is at your commands with X,Y control. It also has a switch that is connected to a digital pin. This joystick module can be easily connect to Arduino by [IO Expansion Shield For Arduino(V5) (SKU: DFR0088)](/IO_Expansion_Shield_For_Arduino(V5)_(SKU:_DFR0088) "wikilink") with supplied cables.


Specification
-------------

-   Interface Type:Analog
-   Three axis (X,Y,Z(button))
-   Size:37x25x32mm
-   Weight:15gram


Sample Code
-----------

``` cpp
// #
// # Editor     : Lauren from DFRobot
// # Date       : 17.01.2012

// # Product name: Joystick Module
// # Product SKU : DFR0061
// # Version     : 1.0

// # Description:
// # Modify the Sample code for the Joystick Module

// # Connection:
// #        X-Axis  -> Analog pin 0
// #        Y-Axis  -> Analog pin 1
// #        Z-Axis  -> Digital pin 3
// #


int JoyStick_X = 0; //x
int JoyStick_Y = 1; //y
int JoyStick_Z = 3; //key

void setup()
{
  pinMode(JoyStick_Z, INPUT);
  Serial.begin(9600); // 9600 bps
}
void loop()
{
  int x,y,z;
  x=analogRead(JoyStick_X);
  y=analogRead(JoyStick_Y);
  z=digitalRead(JoyStick_Z);
  Serial.print(x ,DEC);
  Serial.print(",");
  Serial.print(y ,DEC);
  Serial.print(",");
  Serial.println(z ,DEC);
  delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Joystick Module For Arduino(SKU:DFR0061)](http://www.dfrobot.com/index.php?route=product/product&filter_name=DFR0061&product_id=349)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: TEL Series](/category:_TEL_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: source](/category:_source "wikilink")