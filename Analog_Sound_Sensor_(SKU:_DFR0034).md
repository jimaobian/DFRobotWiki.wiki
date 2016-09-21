---
title: Analog Sound Sensor (SKU: DFR0034)
permalink: /Analog_Sound_Sensor_(SKU:_DFR0034)/
---

Introduction
------------

![Analog Sound Sensor (SKU: DFR0034)](image/Analog_Sound_Sensor.jpg "wikilink") This small breakout board couples a small electret microphone with a 100x opamp to amplify the sounds of voice, door knocks, etc loud enough to be picked up by a microcontroller's Analog to Digital converter.

Pin Definition
--------------

The definition of sound sensor pin is

1.  Signal Output
2.  GND
3.  Power

![Analog Sensor Pin Definition](image/Analog_Sound_Sensor.png "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/Analog_Sound_Sensor_Connection_Diagram.png "wikilink")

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
      val=analogRead(0);   //connect mic sensor to Analog 0
      Serial.println(val,DEC);//print the sound value to serial
      delay(100);
}
```

Projects
--------

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Sound Sensor (SKU: DFR0034)](http://www.dfrobot.com/index.php?route=product/product&keyword=DFR0034&category_id=0&description=1&model=1&product_id=83)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")