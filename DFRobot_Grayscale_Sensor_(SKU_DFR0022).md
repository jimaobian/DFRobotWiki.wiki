---
title: DFRobot Grayscale Sensor (SKU:DFR0022)
permalink: /DFRobot_Grayscale_Sensor_(SKU:DFR0022)/
---

Introduction
------------

![DFRobot Grayscale Sensor](image/sensors_for_arduino6.png "wikilink") The *DFRobot Grayscale Sensor* is an analog sensor. It is a special sensor with arduino expansion boards. The Gray-scale sensor interface uses PH 2.0 socket. The power supply needs the same controller, typically for 3.3V or 5V.

Specification
-------------

-   Analog sensors
-   Uses PH 2.0 socket
-   Special sensor with Arduino expansion boards

Pin Definition
--------------

The definition of gray-scale sensor pin is

1.  Signal Output
2.  GND
3.  Power

![Analog Sensor Pin Definition](image/Analoginputsensor.jpg "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/Analogsensor_CD.jpg "wikilink")

Sample Code
-----------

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

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Grayscale Sensor (SKU:DFR0022)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0022&category_id=0&description=1&model=1&product_id=81)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")