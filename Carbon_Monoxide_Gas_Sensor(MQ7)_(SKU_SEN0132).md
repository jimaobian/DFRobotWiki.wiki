---
title: Carbon Monoxide Gas Sensor(MQ7) (SKU:SEN0132)
permalink: /Carbon_Monoxide_Gas_Sensor(MQ7)_(SKU:SEN0132)/
---

Introduction
------------

The MQ7 is a simple-to-use Carbon Monoxide (CO) sensor suitable for sensing CO concentrations in the air. It can detect CO-gas concentrations anywhere from 20 to 2000ppm. The sensitivity can be adjusted by the potentiometer.

### Specification

-   Power supply needs: 5V
-   Interface type: Analog
-   Pin Definition: 1-Output 2-GND 3-VCC
-   High sensitivity to carbon monoxide
-   Fast response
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

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Carbon Monoxide Gas Sensor(MQ7) (SKU:DFR0132)](https://www.dfrobot.com/index.php?route=product/product&product_id=686&search=SEN0132&description=true)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")