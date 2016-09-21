---
title: IO Expansion Shield for Launchpad V1 SKU:DFR0257
permalink: /IO_Expansion_Shield_for_Launchpad_V1_SKU:DFR0257/
---

![I/O Expansion Shield fot LaunchPad](image/DFR0257.JPG "wikilink")

Introduction
------------

DFRobot proudly presents the I/O expansion shield for MSP430 LaunchPad.Connect your LaunchPad with sensors,modules,servos...etc at ease. The Xbee & APC220 socket allows you to start immediatly without additional wireless shield.The SPI & I2C interface enables direct plugging of modules and sensors.A well designed corner cut to make room for the test button.The colorful headers are clear to recognize and connect the digital and analog sensors.

Specification
-------------

-   Support MSP430 LaunchPad
-   Support Xbee/Bluetooth bee
-   Support Bluetooth/APC220
-   Interface:SPI,I2C
-   Size:66x50mm

Pin Out
------------
 ![center](image/DFR0257pinout.png "wikilink")
===More Details:=== **Servo Power:**Addition power to P2_0 ~ P2_7 for connecting servos.
**MOSI & MISO Selection:**If you want to use SPI, pay attention to which MCU you are using. Check the two jumper caps in the following image. ![MOSI&MISO Selection of different MCU](image/SIP_Details.png "wikilink")
Software development tools
------------
 The MSP430 LaunchPad is supported by several software tools to help you lift off. Depending on your experience level, there are multiple points of entry, from beginners to professionals and anywhere in-between.Like Energia & Modkit is more friendly for beginners.Code Composer Studio,IAR Embedded Workbench for TI MSP430 are Professional software development tools.
===Energia – A simple IDE for LaunchPad=== Energia is an open-source electronics prototyping platform with the goal to bring the Wiring and [Arduino](http://www.arduino.cc/) framework to the Texas Instruments MSP430 based LaunchPad. Almost,the same IDE with Arduino. As the following image show, to the users of Arduino,this similar processing environment will be friendly,easy & quick to start your project. ![center](image/Blink_Energia.jpg "wikilink")
Links
------------


-   [MSP430 LaunchPad Home page](http://www.ti.com/ww/en/launchpad/msp430_head.html)
-   [MSP430 LaunchPad PinOut Introduction](https://github.com/energia/Energia/wiki/Hardware)
-   [Energia Home Page](http://energia.nu/)
-   [Energia Download](http://energia.nu/download/)

Sample code
------------


``` cpp
/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.

  This example code is in the public domain.
 */

void setup() {
  // initialize the digital pin as an output.
  pinMode(P2_0, OUTPUT);
}

void loop() {
  digitalWrite(P2_0, HIGH);   // set the LED on
  delay(1000);              // wait for a second
  digitalWrite(P2_0, LOW);    // set the LED off
  delay(1000);              // wait for a second
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [IO Expansion Shield for Launchpad (SKU:DFR0257)](http://www.dfrobot.com/index.php?route=product/product&product_id=987#.Ue-ey40wdvk)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Module](/category:_Module "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")