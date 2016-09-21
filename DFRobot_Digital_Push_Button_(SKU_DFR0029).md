---
title: DFRobot Digital Push Button (SKU:DFR0029)
permalink: /DFRobot_Digital_Push_Button_(SKU:DFR0029)/
---

Introduction
------------

![DFRobot Digital Push Button](image/sensors_for_arduino9.png "wikilink") This is a big button which gives the first touch of the physical world. Simply plug to IO expansion board to finish your first taste of Arduino.

Features
--------

-   Digital push button sensor
-   Easy to 'plug and play'
-   Large button keypad and high-quality first-class hat

Pin Definition
--------------

Big button module pin definition :

:\#Input

:\#Power

:\#GND

Connection Diagram
------------------

![Digital module connection diagram](image/Connect_DFR0029.png "wikilink")

Sample Code
-----------


    ///Arduino Sample Code
    ///www.DFRobot.com
    ///Last modified on 16th September 2010

    int ledPin = 13;                // choose the pin for the LED
    int inputPin = 3;               // Connect sensor to input pin 3


    void setup() {
      pinMode(ledPin, OUTPUT);      // declare LED as output
      pinMode(inputPin, INPUT);     // declare pushbutton as input
    }

    void loop(){
      int val = digitalRead(inputPin);  // read input value
      if (val == HIGH) {            // check if the input is HIGH
        digitalWrite(ledPin, LOW);  // turn LED OFF
      } else {
        digitalWrite(ledPin, HIGH); // turn LED ON
      }
    }

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Digital Push Button (SKU:DFR0029)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0029&category_id=0&description=1&model=1&product_id=73)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink")