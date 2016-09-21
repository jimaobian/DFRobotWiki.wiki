---
title: Line Tracking Sensor for Arduino (SKU:SEN0017)
permalink: /Line_Tracking_Sensor_for_Arduino_(SKU:SEN0017)/
---

![Line Tracking Sensor for Arduino (SKU:SEN0017)](image/42-103.jpg "wikilink")

Introduction
------------

The DFRobot Line Tracking Sensor for Arduino can detect the white lines in black and black lines in white. The single line-tracking signals can provide a stable output signals TTL, so look for more accurate and more stable line. Optional multi-channel mix is easy to install with the necessary line-tracking robot sensors.

Features
--------

-   Power supply: +5V
-   Operating current: &lt;10mA
-   Operating temperature range: 0°C ~ + 50°C
-   Output interface: 3-wire interface (1 - signal, 2 - power, 3 - power supply negative)
-   Output Level: TTL level (black line of low effective, high efficient white line)
-   Module Size: 10mm×35mm
-   Module Weight: About 1g

Installation
------------

The best distance between objects such as ground and the sensor is 1-2 cm.

Connection Diagram
------------------

![Line Tracking Sensor connection](image/SEN0017connectionD.jpg "wikilink")

Sample Code
-----------

``` cpp

///Arduino Sample Code
void setup()
{
  Serial.begin(9600);
}
void loop()
{
  Serial.println(digitalRead(2)); // print the data from the sensor
  delay(500);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Line Tracking Sensor for Arduino (SKU:SEN0017)](http://www.dfrobot.com/index.php?route=product/product&keyword=sen0017&category_id=0&description=1&model=1&product_id=85)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category: source](/category:_source "wikilink") [category: Diagram](/category:_Diagram "wikilink")