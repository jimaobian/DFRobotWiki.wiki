---
title: Digital piranha LED light module (SKU: DFR0031)
permalink: /Digital_piranha_LED_light_module_(SKU:_DFR0031)/
---

Introduction
------------

![Digital piranha LED light module (SKU: DFR0031)](image/Digital_piranha_LED_light_module_DFR0031.jpg "wikilink") *Piranha LED light module*, and special sensors Arduino board and ambient light sensor extension combination, can be used in the interaction with the light works.

When the LED light module connected to Arduino, the digital pin (LOW on, HIGH off) is used to control it. The brightness of LED can be controller via PWM output.

Specifications
--------------

-   Voltage: +3.3-5V
-   Weight: 5g

Pin Definition
--------------

LED module pin definition :

:\#Input

:\#Power

:\#GND

![digital input module](image/DISensor_PD.jpg "wikilink")

Connection Diagram
------------------

![Digital module connection diagram](image/DigitalSensor_CD.jpg "wikilink")

Sample Code
-----------

``` cpp
///Arduino Sample Code for DFR0021
///www.DFRobot.com
///Last modified on 16th September 2010

int led = 3;

void setup()
{
  pinMode(led, OUTPUT);     //Set Pin3 as output
}
void loop()
{
          digitalWrite(led, HIGH);   //Turn off led
          delay(2000);
          digitalWrite(led, LOW);    //Turn on led
          delay(2000);
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Digital piranha LED light module (SKU: DFR0031)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0031&category_id=0&description=1&model=1&product_id=232)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Components](/category:_Components "wikilink") [category: source](/category:_source "wikilink")