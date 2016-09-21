---
title: Analog Voltage Divider SKU: DFR0051
permalink: /Analog_Voltage_Divider_SKU:_DFR0051/
---

![Analog Voltage Divider V2](image/DFR0051_pic.JPG "wikilink")

Introduction
------------

Analog Voltage Divider (SKU: DFR0051) The Voltage Divider can detect the supply voltage up to 25V. The DFRobot Voltage Divider module is based on resistor divider principle. The voltage detection module allows the input voltage to reduce 5 times. As the Arduino analog input voltage is up to 5V, so voltage detection module's input voltage can not be greater than the 5Vx5 = 25V.

Specification
-------------

-   Interface: Analog
-   Input voltage (DC): Maximum 25V, Minimum 0.0245V
-   Detects the supply voltage upto 25V
-   Size:22x30mm

Connection Diagram
------------------

![ Analog Voltage Divider diagram](image/DFR0051_Dia.png "wikilink")

Sample Code
-----------

``` cpp
void setup()
{
  Serial.begin(9600);
}
void loop()
{
      int val;
      float temp;
      val=analogRead(0);//This divider module will divide the measured voltage by 5, the maximum voltage it can measure is 25V.
      temp=val/40.92; //
      val=(int)temp;//
      Serial.println(val);
      delay(100);
}
```

Version history
---------------

[Analog Voltage Divider](http://www.dfrobot.com/wiki/index.php?title=Analog_Voltage_Divider_(SKU:_DFR0051))
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Voltage Divider V2_SKU:DFR0051)](http://www.dfrobot.com/index.php?route=product/product&product_id=90#.UoGd1_mVNU1)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")