---
title: DFRobot Magnetic Induction Sensor (SKU:DFR0025)
permalink: /DFRobot_Magnetic_Induction_Sensor_(SKU:DFR0025)/
---

***DISCONTINUED***
------------------

This product has been discontinued and replaced by: [Digital Magnetic sensor](http://www.dfrobot.com/index.php?route=product/product&filter_name=magnetic&product_id=233)
## Introduction


This is the *DFRobot Magnetic Induction Sensor*. It senses the magnetic materials within a detection range up to about 3cm. The detection range and the strength of the magnetic field are proportional. The output is digital on/off. This sensor uses the SFE Reed Switch - Magnetic Field Sensor.

Specification
-------------

-   Senses magnetic materials
-   Detection range: up to 3cm
-   Output: digital on/off
-   Detection range and magnetic field strength are proportional

Pin Definition
--------------

Magnetic induction module pin definition :

:\#Input

:\#Power

:\#GND

![digital input module](image/Magnetic_Induction_Sensor.png "wikilink")

Connection Diagram
------------------

![Digital module connection diagram](image/Magnetic_Induction_Sensor_Connection_Diagram.png "wikilink")

Sample Code
-----------

``` cpp

///Arduino Sample Code
///www.DFRobot.com
///Last modified on 16th September 2010

int ledPin = 13;                // choose the pin for the LED
int inputPin = 3;               // Connect sensor to input pin 3
int val = 0;                    // variable for reading the pin status

void setup() {
  pinMode(ledPin, OUTPUT);      // declare LED as output
  pinMode(inputPin, INPUT);     // declare pushbutton as input
}

void loop(){
  val = digitalRead(inputPin);  // read input value
  if (val == HIGH) {            // check if the input is HIGH
    digitalWrite(ledPin, LOW);  // turn LED OFF
  } else {
    digitalWrite(ledPin, HIGH); // turn LED ON
  }
}
```

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink") [category:Discontinued](/category:Discontinued "wikilink")