---
title: Digital IR Transmitter Module(SKU:DFR0095)
permalink: /Digital_IR_Transmitter_Module(SKU:DFR0095)/
---

![](image/DFR0095.jpg "wikilink")

Introduction
------------

IR Transmitter Module is designed for IR communication when paired with[IR receiver module](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0094&product_id=351).

### Specification

-   Power Supply:5V
-   Interface:Digital
-   Modulate Frequency:38Khz

connection diagram
------------------

![IR Transmitter Connection Diagram](image/Connect_DFR0095.png "wikilink")

Sample code and library
-----------------------

[IR Remote library](http://www.dfrobot.com/image/data/DFR0107/IRremote.zip) Includes some IR sample codes

``` cpp
/*
 * IRremote: IRsendDemo - demonstrates sending IR codes with IRsend
 * An IR LED must be connected to Arduino PWM pin 3.
 * Version 0.1 July, 2009
 * Copyright 2009 Ken Shirriff
 * http://arcfn.com
 */

#include <IRremote.h>

IRsend irsend;

void setup()
{
  Serial.begin(9600);
}

void loop() {
  if (Serial.read() != -1) {
    for (int i = 0; i < 3; i++) {
      irsend.sendSony(0xa90, 12); // Sony TV power code
      delay(100);
    }
  }
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [IR Transmitter module](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0095&product_id=355)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: source](/category:_source "wikilink") [category: Diagram](/category:_Diagram "wikilink")