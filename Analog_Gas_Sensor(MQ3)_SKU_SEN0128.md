---
title: Analog Gas Sensor(MQ3) SKU:SEN0128
permalink: /Analog_Gas_Sensor(MQ3)_SKU:SEN0128/
---

![Analog Gas Sensor(MQ3) SKU：SEN0128](image/SEN0128_pic.JPG "wikilink")

Introduction
------------

The analog gas sensor - MQ3 is suitable for detecting alcohol, this sensor can be used in a Breathalyser.It has a high sensitivity to alcohol and small sensitivity to Benzine. The sensitivity can be adjusted by the potentiometer.

Specification
------------


-   Power supply needs: 5V
-   Interface type: Analog
-   High sensitivity to alcohol and small sensitivity to Benzine
-   Fast response and High sensitivity
-   Simple drive circuit
-   Stable and long life
-   Size:36.4x26.6mm

Connecting Diagram
------------


![Analog Gas Sensor](image/SEN0127_Dia.png "wikilink")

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

Version history
------------
 [Analog Gas Sensor(MQ3) V1](http://www.dfrobot.com/wiki/index.php?title=Analog_Gas_Sensor(MQ3)_(SKU:SEN0128))
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Analog Gas Sensor(MQ3)_SKU:SEN0128](http://www.dfrobot.com/index.php?route=product/product&filter_name=sen0128&product_id=682#.UsUBLfSVNU0)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensor](/category:_Sensor "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")