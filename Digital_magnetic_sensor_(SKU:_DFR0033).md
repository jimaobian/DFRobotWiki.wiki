---
title: Digital magnetic sensor (SKU: DFR0033)
permalink: /Digital_magnetic_sensor_(SKU:_DFR0033)/
---

![Digital magnetic sensor (SKU: DFR0033)](image/Digital_magnetic_sensor.jpg "wikilink")

Introduction
------------

The *magnetic sensor* can be used on magnetic (magnet) detection, detection range up to about 3cm (detection range and the strength of the magnetic).

Specification
-------------

-   Voltage: +3.3-5V
-   Pin Definition :1 - Output 2 - Power 3 - to
-   Weight: 5g

Connection diagram
------------------

![Digital magnetic sensor (SKU: DFR0033)](image/magnetic_sensor_z.png "wikilink")

Sample code
-----------

``` cpp
#include <Wire.h>
int magPin=3;
void setup()
{
 Serial.begin(9600);
 Serial.println("magnet:");
 pinMode(magPin,INPUT);
}
 int val;
void loop()
{
  val=digitalRead(magPin);
  Serial.println(val);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Digital magnetic sensor (SKU: DFR0033)](http://www.dfrobot.com/index.php?route=product/product&keyword=DFR0033&category_id=0&description=1&model=1&product_id=233)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")