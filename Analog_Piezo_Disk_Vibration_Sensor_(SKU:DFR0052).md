---
title: Analog Piezo Disk Vibration Sensor (SKU:DFR0052)
permalink: /Analog_Piezo_Disk_Vibration_Sensor_(SKU:DFR0052)/
---

![Analog Piezo Disk Vibration Sensor (SKU:DFR0052)](image/DFR0052_xiu.jpg "wikilink")

Introduction
------------

The DFRobot Vibration Sensor buffers a piezoelectric transducer that responds to strain changes by generating a measurable output voltage change which is propotional with the strength of vibration.

Specification
-------------

|                                                     |                                                                                       |
|-----------------------------------------------------|---------------------------------------------------------------------------------------|
| -   Power supply: Not necessary to power the module
 -   Interface: Analog
 -   Current: less than 1mA
 -   Weight: 10g                                      | ![Pin Definition](image/VibrationSensorSKUDFR0052_pin.png "wikilink") |

Tutorial
--------

### Connection diagram

![center](image/DFR0052_Con.png "wikilink")

### Sample Code

``` cpp
void setup()
{
  Serial.begin(9600); //
}
void loop()
{
      int val;
      val=analogRead(0);//Connect the sensor to analog pin 0
      Serial.println(val,DEC);//
      delay(100);
}
```

### Result

When pressure is applied not to the piezoelectric ceramics, the analog output of 0; when pressure is applied to the piezoelectric ceramics, the analog output will send the change, but as the pressure increases.

![center](image/Result_DFR0052.png "wikilink")

FAQ
------------


No question about this product yet. Any question or suggestion is appreciated to post on DFRobot Forum.

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Clike [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----


![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&filter_name=DFR0052&product_id=399) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink")[DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")
