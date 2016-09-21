---
title: Arduino Input Shield (SKU: DFR0008)
permalink: /Arduino_Input_Shield_(SKU:_DFR0008)/
---

Introduction
------------

![Arduino Input Shield](image/Arduino_Shield10.png "wikilink") The *Arduino Input Shield* includes a two axis mini joystick (with moment switch) as well as two colored push buttons. The reserved [APC220 Radio Data Module(SKU:TEL0005)](/APC220_Radio_Data_Module(SKU:TEL0005) "wikilink") interface is to facilitate the realization of wireless rocker button controller. The shield can be easily stacked on top of your Arduino.

Pin Allocation
--------------

| Pin       | Function |
|-----------|----------|
| Digital 3 | Button B |
| Digital 4 | Button C |
| Digital 5 | Button A |
| Analog 0  | Y axis   |
| Analog 1  | X axis   |

Sample Code
------------


``` cpp
//This input shield use Digital Pin 3,4,5 (3 buttons) and Analog Pin 0,1 (JS)
// // Upload the code to Arduino
// www.dfrobot.com
// Last modified on 24/12/2009

int x=1;
int y=0;
int button_A= 5;
int button_B= 3;
int button_C= 4;

void setup()
{
  int i;
  for(i=3;i<=5;i++)
  pinMode(i, INPUT);
  pinMode(LED,OUTPUT);
}

void loop()
{
  int val;
  while(1)
  {
    val=analogRead(x); //Read Analog input
    if(val>1000||val<20) digitalWrite(LED, HIGH);
    else digitalWrite(LED,LOW);
    val=analogRead(y);
    if(val>1000||val<20) digitalWrite(LED, HIGH);
    else digitalWrite(LED,LOW);

    if(digitalRead(button_A)==0)    //Check Button A
     {
         digitalWrite(LED, HIGH);   // Set LED on
     }
    else digitalWrite(LED,LOW);
    if(digitalRead(button_B)==0)   //Check Button B
     {
         digitalWrite(LED, HIGH);    // Set LED Off
     }
    else digitalWrite(LED,LOW);
    if(digitalRead(button_C)==0)   //Check Button C
     {
         digitalWrite(LED, HIGH);    // Set LED off
     }
    else digitalWrite(LED,LOW);
  }
}
```

Documents
---------

-   [Input Shield Schematics](http://www.dfrobot.com/wiki/images/5/5a/Input_Shield_Sch.png)
-   [Shield diagram](http://www.shieldlist.org/dfrobot/input)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Arduino Input Shield (SKU:DFR0008)](http://www.dfrobot.com/index.php?route=product/product&keyword=DFR0008&category_id=0&description=1&model=1&product_id=62)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Shields](/category:_Shields "wikilink") [category: source](/category:_source "wikilink")