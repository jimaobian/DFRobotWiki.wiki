---
title: UV sensor SKU: SEN0162
permalink: /UV_sensor_SKU:_SEN0162/
---

![](image/SEN0162.jpg "wikilink")

Introduction
------------

This UV Sensor used GUVA-S12SD chip is suitable for detecting the UV raditation in sunlight. It can be used in UV Index Monitoring, DIY project, UV-A Lamp Monitoring, Plants growing Environmental monitoring...etc.
It can detect the UV wavelength of 200-370nm, fast response, linear analog voltage signal output. Small size, easy for installing. With the diagram of the world health organization UV index grading standards, you can know the UV index from the sensor directly.

### Applications

-   UV-A Lamp Monitoring
-   UV Index Monitoring
-   DIY UV electronic project,etc...

Specification
-------------

-   Operating Voltage: 5V
-   Output voltage: DC 0-1V(Corresponding 0-10 UV index)
-   Operating Current: 0.06mA(0.1mA max)
-   UV wavelength detect: 200-370nm
-   Test accuracy: ±1UV INDEX
-   Response time: &lt;0.5s
-   Operating temperature: -20℃-85℃
-   Dimension: 30 x 22mm

Diagram
-------

![SEN0162 Connection diagram](image/SEN0162_UV_Arduino_Connection.png "wikilink")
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
  int analogValue = analogRead(0);//connect UV sensors to Analog 0
  if (analogValue<20)
  {
    sensorValue = 0;
  }
  else
  {
    sensorValue = 0.05*analogValue-1;
  }
  Serial.println(sensorValue);//print the value to serial
  delay(200);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [UV Sensor (SKU:SEN0162)](http://www.dfrobot.com/index.php?route=product/product&product_id=1273&search=SEN0162&description=true#.VqC8FhWF6Uk)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")