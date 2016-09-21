---
title: Digital IR Receiver Module (SKU:DFR0094)
permalink: /Digital_IR_Receiver_Module_(SKU:DFR0094)/
---

Introduction
------------

![Digital IR Receiver Module (SKU:DFR0094)](image/DFR0094.jpg "wikilink") IR is widely used in remoter control. With this IR receiver, the Arduino project is able to receive command from any IR remoter controller if you have the right decoder. Well, it will be also easy to make your own IR controller using IR transmitter.

Specification
-------------

-   Power Supply:5V
-   Interface:Digital
-   Modulate Frequency:38Khz
-   Module interface socket:[JST PH2.0](JST_PH2.0 "wikilink"$5)

Wiring Diagram
--------------

The following image shows a suggested connection method. You may use any Digital I/O pin that is not in use by another device.
NOTE: In the sample code below Digital pin 11 is in use, you may either change your wiring or change the sample code to match.
![IR Receiver connection diagram](image/Connect_DFR0094.png "wikilink")

Sample Code
-----------

IR Receiver test code:

``` cpp

/*
 * IRremote: IRrecvDemo - demonstrates receiving IR codes with IRrecv
 * An IR detector/demodulator must be connected to the input RECV_PIN.
 * Version 0.1 July, 2009
 * Copyright 2009 Ken Shirriff
 * http://arcfn.com
 */

#include <IRremote.h>

int RECV_PIN = 11;

IRrecv irrecv(RECV_PIN);

decode_results results;

void setup()
{
  Serial.begin(9600);
  irrecv.enableIRIn(); // Start the receiver
}

void loop() {
  if (irrecv.decode(&results)) {
    Serial.println(results.value, HEX);
    irrecv.resume(); // Receive the next value
  }
}
```

[IR Remote Library](http://www.dfrobot.com/image/data/DFR0107/IRremote.zip) Includes some sample codes for sending and receiving.

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [IR Receiver Module](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0094&product_id=351)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")