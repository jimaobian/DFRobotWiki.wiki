---
title: Analog Gas Sensor(MQ2) (SKU:SEN0127)
permalink: /Analog_Gas_Sensor(MQ2)_(SKU:SEN0127)/
---

Introduction
------------

The analog gas sensor - MQ2 is used in gas leakage detecting equipments in consumer and industry markets, this sensor is suitable for detecting LPG, i-butane, propane, methane ,alcohol, Hydrogen, smoke.It has a high sensitivity and fast response time.And the sensitivity can be adjusted by the potentiometer.

### Specification

-   Power supply needs: 5V
-   Interface type: Analog
-   Pin Definition: 1-Output 2-GND 3-VCC
-   Wide detecting scope
-   Fast response and High sensitivity
-   Simple drive circuit
-   Stable and long life
-   Size: 40x20mm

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
val=analogRead(0);//Read Gas value from analog 0
Serial.println(val,DEC);//Print the value to serial port
delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Gas Sensor(MQ2) (SKU:DFR0127)](http://www.dfrobot.com/index.php?route=product/product&filter_name=gas&product_id=681)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")