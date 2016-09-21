---
title: UV Sensor (SKU:TOY0044)
permalink: /UV_Sensor_(SKU:TOY0044)/
---

![](image/TOY004401.jpg "wikilink")

Introduction
------------

This UV Sensor(Gadgeteer compatible)used GUVA-S12SD chip is suitable for detecting the UV raditation in sunlight.It can be used in UV Index Monitoring,DIY project,UV-A Lamp Monitoring,Plants growing Environmental monitoring...etc.
It can detect the UV wavelength of 200-370nm ,fast response,linear analog voltage signal output.Small size,easy for installing.With the diagram of the world health organization uv index grading standards,you can know the UV index by the sensor directly.

### Applications

-   UV-A Lamp Monitoring
-   UV Index Monitoring
-   DIY UV electronic project,etc...

Specification
-------------

-   Input voltage:5V
-   Output voltage:DC 0-1V(Corresponding 0-10 UV index)
-   Working current:0.06mA(0.1mA max)
-   UV wavelength detect:200-370nm
-   Test accuracy:±1UV INDEX
-   Response time:&lt;0.5s
-   Operating temperature:-20℃-85℃
-   Interface:Anolog IO x1
    -   .NET gadgeteer connector (IDC10)Socket x1
-   Size:27 x 22mm

Documents
---------

-   [Schematic](http://www.dfrobot.com/image/data/TOY0044/UV%20Senser%20sch.pdf)
-   [GUVA-S12SD datasheet](http://www.dfrobot.com/image/data/TOY0044/guva-s12sd.pdf)
-   [Guide for UV sensor Appliction](http://www.dfrobot.com/image/data/TOY0044/UVS10.pdf)

Diagram
-------

![TOY0044 diagram](image/TOY004402.png "wikilink")
![UV index](image/UV_index.png "wikilink")

### Sample Code

``` cpp
/*
# This Sample code is for testing the UV Sensor .
#Connection:
    VCC-5V
    GND-GND
    OUT-Analog pin 0
*/

void setup()
{
  Serial.begin(9600);// open serial port, set the baud rate to 9600 bps
}
void loop()
{
  int sensorValue;
  sensorValue = analogRead(0);//connect UV sensors to Analog 0
  Serial.println(sensorValue);//print the value to serial
  delay(200);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [UV Sensor (SKU:TOY0044)](http://www.dfrobot.com/index.php?route=product/product&product_id=834)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")