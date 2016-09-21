---
title: Analog Sound Sensor SKU: DFR0034
permalink: /Analog_Sound_Sensor_SKU:_DFR0034/
---

![Analog Sound Sensor SKU:DFR0034](image/DFR0034.JPG "wikilink")

Introduction
------------

This is an updated version of the Analog Sound Sensor. Analog Sound Sensor is typically used in detecting the loudness in ambient, the Arduino can collect its output signal by imitating the input interface. You may use it to make some funny interactive works such as a voice operated switch.

As one of our new version of breakout boards, we have improved the analog sound sensor in below:

-   Wide voltage range from 3.3V to 5V
-   Standard assembling structure (two 3mm holes with multiple of 5cm as interval)
-   Easily recognitive interfaces of sensors ("A" for analog and "D" for digital)
-   Icons to simplely illustrate sensor function
-   High quality connector
-   Immersion gold surface

Specification
------------


-   Supply Voltage: 3.3V to 5V
-   Detects the sound intensity
-   Interface: Analog
-   Size:22x30mm

PinOut
------

![center](image/Pinout_DFR0034new.jpg "wikilink")

Blue：Analog signal output

Red：VCC

Black：GND

Tutorial
--------

### Connection Diagram

![ Digital magnetic sensor Diagram](image/DFR0034_CONNECT_new.png "wikilink")

### Sample Code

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

### Result

Open the Serial monitor, Baud rate: 9600.

![center](image/Result_DFR0034_new.png "wikilink")

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/forum/)

More
----

-   Version History

[Analog Sound Sensor (SKU: DFR0034)](http://www.dfrobot.com/wiki/index.php?title=Analog_Sound_Sensor_(SKU:_DFR0034))
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0034&product_id=83#.UiBNNRunpfQ)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")