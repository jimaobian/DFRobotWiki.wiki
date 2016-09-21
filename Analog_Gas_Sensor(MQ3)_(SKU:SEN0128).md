---
title: Analog Gas Sensor(MQ3) (SKU:SEN0128)
permalink: /Analog_Gas_Sensor(MQ3)_(SKU:SEN0128)/
---

Introduction
------------

The analog gas sensor - MQ3 is suitable for detecting alcohol, this sensor can be used in a Breathalyser.It has a high sensitivity to alcohol and small sensitivity to Benzine. The sensitivity can be adjusted by the potentiometer.

### Specification

-   Power supply needs: 5V
-   Interface type: Analog
-   Pin Definition: 1-Output 2-GND 3-VCC
-   High sensitivity to alcohol and small sensitivity to Benzine
-   Fast response and High sensitivity
-   Stable and long life
-   Simple drive circuit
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
val=analogRead(0);Read Gas value from analog 0
Serial.println(val,DEC);//Print the value to serial port
delay(100);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Alcohol Sensor(MQ3) (SKU:DFR0128)](http://www.dfrobot.com/index.php?route=product/product&filter_name=gas&product_id=682)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")