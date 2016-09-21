---
title: RGB LED Breakout (3528) SKU:DFR0239
permalink: /RGB_LED_Breakout_(3528)_SKU:DFR0239/
---

![RGB LED Breakout (3528)](image/DFR0239.JPG "wikilink")
Introduction
------------
 This small size breakout is programmable full-color RGB LED for hobbyists, industrial designers, prototypers, and experimenters. It is designed to allow the easy addition of dynamic indicators, displays, and lighting to existing or new projects. Controlled by PWM channels can be available in soft red, orange, yellow, green, blue and white...The high quality LED has wide viewing angle and optimized light coupling by inter reflector.
Specification
------------


-   Full color RGB LED
-   Operating Voltage:5V
-   Wide viewing angle
-   White package
-   Operating Temperature:-40℃ to +85℃
-   Size:13x13mm

Connection Diagram
------------
 ![RGB LED Breakout (3528) Diagram](image/DFR0239_Diagram1.png "wikilink")

Sample Code
------------

As 3528 is a common anode component，the PWM value formula: **PWM=255-RGB**.
For example: Purple(128,0,128)

``` cpp
int r=128;
int g=0;
int b=128; //purple

void setup()
{
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
  pinMode(12,OUTPUT);
}
void loop()
{
  digitalWrite(12,HIGH);    //Power 5V
  analogWrite(11,(255-r));
  analogWrite(10,(255-g));
  analogWrite(9,(255-b));
}
```

Documents
---------

[3258 RGB LED dataset](http://www.dfrobot.com/image/data/DFR0239/LL-R3528RGBC-008-B%20datasheet.pdf)
[RGB Color Table](http://gucky.uni-muenster.de/cgi-bin/rgbtab-en)
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [RGB LED Breakout (3528) SKU:DFR0239](http://www.dfrobot.com/index.php?route=product/product&product_id=901&search=rgb+led&description=true)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Source](/category:_Source "wikilink") [category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")