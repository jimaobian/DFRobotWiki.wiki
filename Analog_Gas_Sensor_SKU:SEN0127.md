---
title: Analog Gas Sensor SKU:SEN0127
permalink: /Analog_Gas_Sensor_SKU:SEN0127/
---

![Analog Gas Sensor(MQ2) SKU：SEN0127](image/Sen0127_new.JPG "wikilink")

Introduction
------------

The analog gas sensor - MQ2 is used in gas leakage detecting equipments in consumer and industry markets, this sensor is suitable for detecting LPG, i-butane, propane, methane ,alcohol, Hydrogen, smoke.It has a high sensitivity and fast response time.And the sensitivity can be adjusted by the potentiometer.

Specification
-------------

-   Power supply needs: 5V
-   Interface type: Analog
-   Wide detecting scope
-   Fast response and High sensitivity
-   Simple drive circuit
-   Stable and long life
-   Size:36.4x26.6mm

Tutorial
--------

### Connecting Diagram

![Analog Gas Sensor](image/SEN0127_Dia.png "wikilink")

### Sample Code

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

### Result

![800px](image/Sen0127_result_pic.png "wikilink")

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

-   Version history: [Analog Gas Sensor(MQ2) V1](http://www.dfrobot.com/wiki/index.php/Analog_Gas_Sensor(MQ2)_(SKU:SEN0127))

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&filter_name=sen0127&product_id=681#.UsUBdfSVNU0) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensor](/category:_Sensor "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")