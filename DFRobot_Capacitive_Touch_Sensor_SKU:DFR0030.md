---
title: DFRobot Capacitive Touch Sensor SKU:DFR0030
permalink: /DFRobot_Capacitive_Touch_Sensor_SKU:DFR0030/
---

![DFRobot Capacitive Touch Sensor](image/Capacitive_Touch_Sensor.jpg "wikilink")

Introduction
------------

Are you tired with clicking mechanic button? Try our capacitive touch sensor. Right now we can find touch sensor on most electronic device. So uprade your Arduino project with our new version touch sensor and make it cool!!

This little sensor can "feel" people and metal touch and feedback a high/low voltage level. Even isolated by some cloth and paper, it still can feel the touch. And the sensetivity well decrease as isolation get thick. For detail of usage, please check our wiki. To exetreme user experience of our sensor module, we made following improvement. We can feel our care for customers.

Improvement List
----------------

-   Wide voltage range from 3.3V to 5V
-   Standard assembling structure (two 3mm holes with multiple of 5cm as interval)
-   Icons to simplely illustrate sensor function
-   High quality connector
-   Immersion gold surface

Specification
-------------

-   Supply Voltage: 3.3V to 5V
-   Interface: Digital
-   Size:22x30mm

Tutorial
--------

### Connection Diagram

![connection diagram](image/Touch_Sensor_Connection_Diagram.png "wikilink")

### Sample Code

``` cpp
int ledPin = 13;                // Connect LED on pin 13, or use the onboard one
int KEY = 2;                 // Connect Touch sensor on Digital Pin 2

void setup(){
  pinMode(ledPin, OUTPUT);      // Set ledPin to output mode
  pinMode(KEY, INPUT);       //Set touch sensor pin to input mode
}

void loop(){
   if(digitalRead(KEY)==HIGH) {      //Read Touch sensor signal
        digitalWrite(ledPin, HIGH);   // if Touch sensor is HIGH, then turn on
     }
   else{
        digitalWrite(ledPin, LOW);    // if Touch sensor is LOW, then turn off the led
     }
}
```

### Result

After the uploader , if use finger or metal object touch the metal surface of the transducer , the red LED lights on the UNO will light.

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

Version History

-   [DFRobot Capacitive Touch Sensor(SKU:DFR0030)](http://www.dfrobot.com/wiki/index.php/DFRobot_Capacitive_Touch_Sensor_(SKU:DFR0030))

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink")[Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0030&category_id=0&description=1&model=1&product_id=78)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")