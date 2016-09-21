---
title: Analog Grayscale Sensor V2 SKU:DFR0022
permalink: /Analog_Grayscale_Sensor_V2_SKU:DFR0022/
---

![Analog Grayscale Sensor V2](image/DFR0022_pic.JPG "wikilink")

Introduction
------------

Here comes DFRobot's new Analog Ambient Light Sensor. Brand new design and much more convenient to use.This module help you to detect the light density and reflect the analog voltage signal back to Arduino controller. You can set the threshold of voltage level to trigger motors, relays or other actuators.

Specification
-------------

-   Supply Voltage: 3.3V to 5V
-   Interface: Analog
-   Size:22x30mm

Connection Diagram
------------------

![Analog Grayscale Sensor Diagram](image/DFR0022_Diagram.png "wikilink")

Sample Code
------------


``` cpp
void setup()
{
  Serial.begin(9600); // open serial port, set the baud rate to 9600 bps
}
void loop()
{
      int val;
      val=analogRead(0);   //connect grayscale sensor to Analog 0
      Serial.println(val,DEC);//print the value to serial
      delay(100);
}
```

Version History
---------------

[Analog Grayscale Sensor(SKU:DFR0022)](http://www.dfrobot.com/wiki/index.php?title=DFRobot_Grayscale_Sensor_(SKU:DFR0022))
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Grayscale Sensor V2](http://www.dfrobot.com/index.php?route=product/product&product_id=81#.UoQ0NfmVNU0)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")