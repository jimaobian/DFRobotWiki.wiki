---
title: Fan Module DFR0332
permalink: /Fan_Module_DFR0332/
---

![right](image/DFR0332.jpg "wikilink")

Introduction
------------

This is a Fan module. You could make some interesting project with this module.

Specification
-------------

-   Working Voltage：3~6V
-   Working Temperature：-20~85℃
-   Speed (no load)：15000 rpm
-   Speed (6V)：8000 rpm
-   Current (6V)：40mA
-   Stall current (6V)：360mA
-   Torque (6V):0.111kg/cm
-   Size: 36\*27\*13 mm
-   Weight: 22g

Connection Diagram
------------------

![center](image/DFR0332_connection.png "wikilink")

Sample Code
-----------

``` cpp

//Arduino Sample Code for Fan Module
//www.DFRobot.com
//Version 1.0

#define Fan 3    //define driver pins

void setup()
{
  pinMode(Fan,OUTPUT);
  Serial.begin(9600);    //Baudrate: 9600
}
void loop()
{
  int value;
  for(value = 0 ; value <= 255; value+=5)
  {
    analogWrite(Fan, value);   //PWM
    Serial.println(value);
    delay(30);
  }
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Fan Module (DFR0332)](http://www.dfrobot.com/index.php?route=product/product&product_id=1227&search=DFR0332&description=true#.VqdHGBWF6Uk)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Hardware-Mechanical](/category:_Hardware-Mechanical "wikilink")