---
title: Digital Buzzer Module (SKU: DFR0032)
permalink: /Digital_Buzzer_Module_(SKU:_DFR0032)/
---

![Digital Buzzer Module V2](image/DFR0032_new.JPG "wikilink")

Introduction
------------

Here is the simplest sound making module that you can use High/Low to drive it. Just change the frequancy it buzz, you can hear different sound. It is widely used on your daily aplliance, like PC, fridgerator,phones and so on. And you also can create many interesting interactive project with this small but useful module.

Just try it!! You will find that creating electronic sound is so funny.

Specification
-------------

-   Type: Digital
-   Power supply: 5VDC

Tutorial
--------

### Diagram

![Digital module connection diagram](image/Digital_Buzzer_Module_Connection_Diagram_new.png "wikilink")

### Sample Code

``` cpp
int buzzPin =  3;    //Connect Buzzer on Digital Pin3

void setup()

{
  pinMode(buzzPin, OUTPUT);
}

void loop()
{
  digitalWrite(buzzPin, HIGH);
  delay(1);
  digitalWrite(buzzPin, LOW);
  delay(1);
}
```

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot商城购买链接](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0032&category_id=0&description=1&model=1&product_id=84)
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")