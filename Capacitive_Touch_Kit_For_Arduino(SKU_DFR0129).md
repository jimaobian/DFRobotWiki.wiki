---
title: Capacitive Touch Kit For Arduino(SKU:DFR0129)
permalink: /Capacitive_Touch_Kit_For_Arduino(SKU:DFR0129)/
---


Introduction
------------

Now, it is time to add a more fancy interactive way to your project. This DFRobot touch kit comes with three types touch sensors. An ipod styple wheel touch, a keypad touch which supports backlit and a grid touch pad which can recoginze something unique.

This kit utilizes the not very "latest" capactive touch technology which make the sensing very sensitive.

The kit is designed to be compatible with Arduino.


Connection Diagram
------------------

Keypad CD ![600px](image/DF0129_CD.jpg "wikilink")
Wheel pad CD ![600px](image/DFR0129_CD2.jpg "wikilink")
Touch pad CD ![600px](image/DFR0129_CD3.jpg "wikilink")

    NOTE: The pin number is the same to the PCB board one.

Sample Code
-----------

**Please download the [touch kit library](http://www.dfrobot.com/image/data/DFR0129/MPR121%20v1.0.zip) first.**
This code is for WheelPad.

``` cpp

/*
 TouchWheel.pde
 MPR121 WhellPad Example Code

 by:Waiman Zhao
 Mail:Binpower@foxmail.com
 created on: 11/2/14
 license: CC-SA 3.0

 Hardware: 3.3V Arduino Pro Mini
           SDA -> A4
           SCL -> A5
           IRQ -> D2
*/


#include <Wire.h>
#include <mpr121.h>

int key = 0;


// ====####   setup  ====
void setup()
{
    //  initialize function
  Serial.begin(19200);
  Wire.begin();
  CapaTouch.begin();

  delay(500);
  Serial.println("START");
}


// ====####   loop  ====
void loop()
{
   key=CapaTouch.keyPad();

  if (key==1)
  { Serial.print("wheel:");
  Serial.println("0");
  }
   if (key==4)
  { Serial.print("wheel:");
  Serial.println("1");
  }
   if (key==7)
  { Serial.print("wheel:");
  Serial.println("2");
  }
   if (key==11)
  { Serial.print("wheel:");
  Serial.println("3");
  }
   if (key==2)
  { Serial.print("wheel:");
  Serial.println("4");
  }
   if (key==5)
  { Serial.print("wheel:");
  Serial.println("5");
  }

   if (key==8)
  { Serial.print("wheel:");
  Serial.println("6");
  }
   if (key==0)
  { Serial.print("wheel:");
  Serial.println("7");
  }
   if (key==3)
  { Serial.print("wheel:");
  Serial.println("8");
  }
    delay(200);
}
```

This code is for KeyPad.

``` cpp

/*
 TouchWheel.pde
 MPR121 WhellPad Example Code

 by:Waiman Zhao
 Mail:Binpower@foxmail.com
 created on: 11/2/14
 license: CC-SA 3.0

 Hardware: 3.3V Arduino Pro Mini
           SDA -> A4
           SCL -> A5
           IRQ -> D2
*/


#include <Wire.h>
#include <mpr121.h>

int key = 0;


// ====####   setup  ====
void setup()
{
    //  initialize function
  Serial.begin(19200);
  Wire.begin();
  CapaTouch.begin();

  delay(500);
  Serial.println("START");
}


// ====####   loop  ====
void loop()
{
  key=CapaTouch.keyPad();

  if (key==11)
  { Serial.print("key:");
  Serial.println("*");
  }
  else if(key==12)
  {
    Serial.print("key:");
  Serial.println("#");
  }
  else if(key>=0){
    Serial.print("key:");
    Serial.println(key);
  }
    delay(200);
}
```

This code is for TouchPad.

``` cpp
// #
// # Editor    : Jiang from DFRobot
// # Data      : 19.11.2012
// # E-Mail    : jianghao0716@gmail.com

// # Product name  : Capacitive touch pad
// # Version  : 0.4
// # Power supply: 3.3v
// # Connection:
// #       SDA (MPR121) -> PIN A4 (Arduino)
// #       SCL (MPR121) -> PIN A5 (Arduino)
// #       IRQ (MPR121) -> PIN A2 (Arduino)

#include <Wire.h>
#include <mpr121.h>

int X ;           // X-coordinate
int Y ;           // Y-coordinate

// ====####   setup  ====
void setup()
{
  //  initialize function
  Serial.begin(19200);
  Wire.begin();
  CapaTouch.begin();

  delay(500);
  Serial.println("START");
}


// ====####   loop  ====
void loop()
{
  X=CapaTouch.getX();              // Get X position.
  Y=CapaTouch.getY();              // Get Y position.
  if(X>=1&&X<=9&&Y>=1&&Y<=13)
   {                                 // Determine whether in the range.If not,do nothing.
      Serial.print("X=");
      Serial.print(X);
      Serial.print("  Y=");
      Serial.println(Y);
   }
  delay(200);
}
```

More
------------


-   [How to adjust the capacitance sensing?](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1805)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Capacitive Touch Kit For Arduino (SKU:DFR0129)](http://www.dfrobot.com/index.php?route=product/product&filter_name=DFR0129&product_id=463)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")