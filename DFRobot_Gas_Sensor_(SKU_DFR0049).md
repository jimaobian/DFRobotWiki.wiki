---
title: DFRobot Gas Sensor (SKU:DFR0049)
permalink: /DFRobot_Gas_Sensor_(SKU:DFR0049)/
---

![DFRobot Gas Sensor (SKU:DFR0049)](image/DFRobot_Gas_Sensor.jpg "wikilink")

Introduction
------------

The *gas sensor* detects Hydrogen gases. It is able to give alarms when the smoke/gas leaks. You can adjust the sensitivity with the potentiometer.

This sensor will return an analog value which represents the intensity of the gas being detected.

Specification
-------------

-   Type: Analog
-   Detector: QM-NG1
-   Power supply needs: 5V
-   Current: 100mA

Pin Definition
--------------

1.  Signal Output
2.  GND
3.  Power

![Analog Sensor Pin Definition](image/Analoginputsensor.jpg "wikilink")

Connection Diagram
------------------

![Analog sensor connection diagram](image/Connect_DFR0049.png "wikilink")

Sample Code
-----------

``` cpp

///Arduino Sample Code
void setup()
{
  Serial.begin(9600); //Set serial baud rate to 9600 bps
}
void loop()
{
int val;
val=analogRead(0);Read Gas value from analog 0
Serial.println(val,DEC);//Print the value to serial port
delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Gas Sensor (SKU:DFR0049)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0049&category_id=0&description=1&model=1&product_id=88)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")