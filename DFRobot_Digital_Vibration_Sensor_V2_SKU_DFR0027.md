---
title: DFRobot Digital Vibration Sensor V2 SKU:DFR0027
permalink: /DFRobot_Digital_Vibration_Sensor_V2_SKU:DFR0027/
---

![Digital Vibration Sensor V2](image/DFR0027.JPG "wikilink")

Introduction
------------

What's the simplest way to check vibration with Arduino? Use a vibration sensor from DFRobot. You can directly plug it on our IO Expesion Shield V7. Just vibrate this sensor, Arduino can receive a digital signal. It's easy to acount and program in Arduino.

Despite it's simple, you can make full use of it with creative thinking, like step counting, Crash warning light and so on.

Specification
-------------

-   Wide voltage range from 3.3V to 5V
-   Standard assembling structure (two 3mm diameter holes with multiple of 5mm as distance from center)
-   Easily recognitive interfaces of sensors ("A" for analog and "D" for digital)
-   Icons to simplely illustrate sensor function
-   High quality connector
-   Immersion gold surface

<!-- -->

-   IO Type: Digital
-   Switch life: up to 10 million seconds
-   Open circuit resistance: 10Mohm
-   Supply Voltage: 3.3V to 5V
-   Interface: Digital
-   Size:22x30mm

Tutorial
--------

### Connection Diagram

![connection diagram](image/DFR0027_Dia.png "wikilink")

### Sample Code

``` cpp

#define SensorLED   13
//Connect the sensor to digital Pin 3 which is Interrupts 1.
#define SensorINPUT  3�
 �
unsigned char state = 0;
 �
void setup() {
  pinMode(SensorLED, OUTPUT);
  pinMode(SensorINPUT, INPUT);
  //Trigger the blink function when the falling edge is detected
  attachInterrupt(1, blink, FALLING);
}

void loop() {
  if (state != 0) {
    state = 0;
    digitalWrite(SensorLED, HIGH);
    delay(500);
  }�
  else
    digitalWrite(SensorLED, LOW);
}
 �
//Interrupts function �
void blink() {
    state++;
}
```

### Result

As shown in figure connection , plug LED and lay a finger on Digital Vibration Sensor , LED will be lightened

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

-   Version History

[Digital Vibration Sensor V1](http://www.dfrobot.com/wiki/index.php/DFRobot_Digital_Vibration_Sensor_(SKU:DFR0027))

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot DFRobot Digital Vibration Sensor V2_SKU:DFR0027](http://www.dfrobot.com/index.php?route=product/product&filter_name=dfr0027&product_id=79#.UnnipPmVNU0)
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink")