---
title: Line Tracking Sensor for Arduino V4 SKU:SEN0017
permalink: /Line_Tracking_Sensor_for_Arduino_V4_SKU:SEN0017/
---

![Line Tracking Sensor for Arduino (SKU:SEN0017)](image/Sen0017.JPG "wikilink")

Introduction
------------

The DFRobot Line Tracking Sensor for Arduino can detect the white lines in black and black lines in white. The single line-tracking signals can provide a stable output signals TTL, so look for more accurate and more stable line. Optional multi-channel mix is easy to install with the necessary line-tracking robot sensors.

-   Version Update

The best distance between objects such as ground and the sensor is 1-2 cm.
V5 cancel the variable resistor, It is easy to use now.

Specification
-------------

-   Power supply: 3.3~5V
-   Detecting Range: 1~2cm
-   Operating current: &lt;10mA
-   Operating temperature range: 0°C ~ + 50°C
-   Output interface: 3-wire interface (1 - signal, 2 - power, 3 - power supply negative)
-   Output Level: TTL level (black line of low effective, high efficient white line)
-   Module Size: 10mm×28mm
-   Module Weight: About 10g

Tutorial
--------

### Connection Diagram

![Line Tracking Sensor connection](image/SKU_SEN0017_connectionD.png "wikilink")

### Sample Code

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

More
----

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&product_id=85&search=SEN0017&description=true#.VcR)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category: source](/category:_source "wikilink") [category: Diagram](/category:_Diagram "wikilink")