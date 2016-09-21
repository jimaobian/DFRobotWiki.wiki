---
title: DFRobot Capacitive Touch Sensor (SKU:DFR0030)
permalink: /DFRobot_Capacitive_Touch_Sensor_(SKU:DFR0030)/
---

Introduction
------------

![DFRobot Capacitive Touch Sensor ( left:Front, right:Back)](image/sensors_for_arduino4.png "wikilink") This is the *DFRobot Capacitive Touch Sensor*. This sensor can sense the human body and metal, when they touch the sensor. In addition to this, the detection works even when separated by plastic, glass and other materials. In combination with arduino boards, the sensors can be used to create very interesting and interactive projects.

Specification
-------------

-   Plug & Play
-   Can sense the human body and metal
-   Works well with arduino boards
-   Weight: 3 grams

Pin Definition
--------------

Touch Sensor module pin definition :

:\#Input

:\#Power

:\#GND

Caution：For the old revision the jumpers work like this:

1.  With jumper connected:

It will output digital high,when you touch

1.  With jumper NOT connected:

It will behave like a switch or button, touch once and it will be high until you touch it again

![digital input module](image/Capacitive_Touch_Sensor.png "wikilink")

Connection Diagram
------------------

![Digital module connection diagram](image/Capacitive_Touch_Sensor_Connection_Diagram.png "wikilink")

Sample Code
-----------

``` cpp


int ledPin = 13;                // Connect LED on pin 13, or use the onboard one
int KEY = 2;                 // Connect Touch sensor on Digital Pin 2

void setup()
{
  pinMode(ledPin, OUTPUT);      // Set ledPin to output mode
  pinMode(KEY, INPUT);       //Set touch sensor pin to input mode
}
void loop()
{
   if(digitalRead(KEY)==HIGH)       //Read Touch sensor signal

     {
        digitalWrite(ledPin, HIGH);   // if Touch sensor is HIGH, then turn on
     }
   else
     {
        digitalWrite(ledPin, LOW);    // if Touch sensor is LOW, then turn off the led
     }
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Capacitive Touch Sensor (SKU:DFR0030)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0030&category_id=0&description=1&model=1&product_id=78)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")