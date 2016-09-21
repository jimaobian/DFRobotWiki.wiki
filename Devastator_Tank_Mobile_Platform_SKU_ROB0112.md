---
title: Devastator Tank Mobile Platform SKU:ROB0112
permalink: /Devastator_Tank_Mobile_Platform_SKU:ROB0112/
---

![Devastator Tank Mobile Platform](image/Rob0112.jpg "wikilink")

Introduction
------------

The Devastator platform is constructed from high strength aluminum alloy which makes it extremely solid and durable. It is fully compatible with popular microcontrollers on the market, such as Arduino, Raspberry Pi, Lattepanda and so on. The high speed motors and premium quality tracks also allow it to move swiftly over surfaces and its high performance suspension and has outstanding mobility across even the toughest terrains.

The platform itself has multiple mounting holes that allow users to add various sensors, servos, turntables and controllers (e.g. Romeo All-in-one, Raspberry Pi Model B+ etc.)
This kit is perfect for hobbyists, educators, robot competitions and research projects.

Possible Applications
---------------------

-   Education
-   Competitions
-   Mobile robotic arms
-   Outdoor 2WD mobile robots

Specification
-------------

-   Working Voltage:3-8V DC
-   Drive Wheel Diameter: 43mm
-   Maximum Speed: 36cm/s
-   Dimensions: 225\*220\*108
-   Weight: 780g
-   [Motor Specification](http://www.dfrobot.com/index.php?route=product/product&path=47_110&product_id=100)

Assembly
--------

### Chassis

For chassis assembly please refer to the [Assembly manual](https://github.com/Arduinolibrary/DFRobot_Devastator_Tank_Mobile_Platform/blob/master/ROB0112.pdf?raw=true)

### Electronics

![center](image/Connections2.png "wikilink")

#### Microcontroller Power Connections

We recommend soldering wires for good electronic continuity.
Use a phillips screwdriver to loosen all the motor terminal connections before making a connection.

Take a length of wire and connect it between the positive terminal of the microcontrollers M-VIN terminal and the middle pole of the switch. Take another length of wire and connect it from the left pole of the switch to the positive terminal of the battery charging jack. From the same terminal of the jack, connect another length of wire to the positive terminal of the power supply (or a female jack adapter, as in the diagram).

The GND wire needs to run from the GND terminal of the microcontroller (next to M-VIN terminal). It needs to run to the negative terminal of the battery charger jack, and then from the same negative terminal of the battery charger jack to the negative terminal of the power supply.

#### Motor Connections

We recommend soldering wires to each motor for good electronic continuity. Tinning the opposite end of the wire is also a good idea. Use a phillips screwdriver to loosen M1's motor terminals on the microcontroller. Insert the positive and negative motor wires in to positive and negative terminals on the microcontroller, and tighten the terminals again. Repeat the process for M2.

#### Supplying Power

You can power the robot by 5xAA batteries or a 7.5v LiPo battery. We recommend the LiPo battery option as it is rechargeable.

Sample Code
-----------

This sample code will allow keyboard control of your Devastator platform.

``` cpp
/*
 # Editor : Phoebe
 # Date   : 2014.11.6
 # Ver    : 0.1
 # Product: Devastator Tank Mobile Platform
 # SKU    : RBO0112
 # Description:
 # Connect the D4,D5,D6,D7,GND to UNO digital 4,5,6,7,GND

*/

int E1 = 5;     //M1 Speed Control
int E2 = 6;     //M2 Speed Control
int M1 = 4;     //M1 Direction Control
int M2 = 7;     //M1 Direction Control

void stop(void)                    //Stop
{
  digitalWrite(E1,0);
  digitalWrite(M1,LOW);
  digitalWrite(E2,0);
  digitalWrite(M2,LOW);
}
void advance(char a,char b)          //Move forward
{
  analogWrite (E1,a);      //PWM Speed Control
  digitalWrite(M1,HIGH);
  analogWrite (E2,b);
  digitalWrite(M2,HIGH);
}
void back_off (char a,char b)          //Move backward
{
  analogWrite (E1,a);
  digitalWrite(M1,LOW);
  analogWrite (E2,b);
  digitalWrite(M2,LOW);
}
void turn_L (char a,char b)             //Turn Left
{
  analogWrite (E1,a);
  digitalWrite(M1,LOW);
  analogWrite (E2,b);
  digitalWrite(M2,HIGH);
}
void turn_R (char a,char b)             //Turn Right
{
  analogWrite (E1,a);
  digitalWrite(M1,HIGH);
  analogWrite (E2,b);
  digitalWrite(M2,LOW);
}

void setup(void)
{
  int i;
  for(i=4;i<=7;i++)
    pinMode(i, OUTPUT);
  Serial.begin(19200);      //Set Baud Rate
  Serial.println("Run keyboard control");
  digitalWrite(E1,LOW);
  digitalWrite(E2,LOW);

}

void loop(void)
{
  if(Serial.available()){
    char val = Serial.read();
    if(val != -1)
    {
      switch(val)
      {
      case 'w'://Move Forward
        advance (255,255);   //move forward in max speed
        break;
      case 's'://Move Backward
        back_off (255,255);   //move back in max speed
        break;
      case 'a'://Turn Left
        turn_L (100,100);
        break;
      case 'd'://Turn Right
        turn_R (100,100);
        break;
      case 'z':
        Serial.println("Hello");
        break;
      case 'x':
        stop();
        break;
      }
    }
    else stop();
  }

}
```

Once the code has uploaded, **keep the USB cable plugged in**. Make sure the Devastator's switch is ON and that a power supply is connected - e.g.: a lipo battery.
Open the Arduno IDE serial monitor. Set the bottom panels to "No line ending" and the baud rate to 9600. This is important as the microcontroller needs to communicate with your computer for this program to work properly.
These are basic instructions for this program. Using the W, D, A, S, and Z keys on your keyboard, try moving the Devastator.
When you press "W", the Devastator should move forward
When you press "D", the Devastator should turn to the right
When you press "A", the Devastator should turn to the left
When you press "S", the Devastator should move backwards
When you press "Z", the Arduino IDE serial monitor should print: "Hello"

### Changing the Motor Direction in Code

Let's examine some of the global variables in the program:

    int M1 = 4;     //M1 Direction Control
    int M2 = 7;     //M2 Direction Control

Digital pins 4 and 7 have been assigned as the motor direction control pins. By setting each either HIGH or LOW (i.e. on or off), we can control which way the motor will turn.

Let's examine another section of code:

    //TURN LEFT
    void turn_L (char a, char b)
    {
      analogWrite (E1, a);
      digitalWrite(M1, LOW);
      analogWrite (E2, b);
      digitalWrite(M2, HIGH);
    }

This is a function that tells the Devastator to turn left. M1 and M2 are set as LOW and HIGH respectively. This means that the left-side wheels will turn backwards and the right-side wheels turn forwards.

Conversely, turning right has the motor pins set like so:

    //TURN RIGHT
    void turn_R (char a, char b)
    {
      analogWrite (E1, a);
      digitalWrite(M1, HIGH);
      analogWrite (E2, b);
      digitalWrite(M2, LOW);
    }

Therefore, if you find that your Devastator's wheels are going in a direction you don't intend them to, try changing the motor pins signal. If they are going the wrong way and the direction pin is set to HIGH, try changing it to LOW, and vice versa. You can use the keyboard control program to debug and verify these settings.
![center](image/ROB0112_run_Structure.jpg "wikilink")

FAQ
---

|                                                                                                                                                                                                                                                                                                                            |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| '''Q1. '''I noticed the left track does not seem to be as tightly gripped as the right track. I have adjusted the unit several times and it doesn’t seem to want to grip any better. After looking into this further, I noticed that the tracks that were sent to me are not the same length. How can it fix this problem? |


'''A2. '''[Read this post to fix it on DFRobot forum](http://www.dfrobot.com/forum/viewtopic.php?f=12&t=1832)

More
------------


![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1219&search=rob0112&description=true#.VoocM1Iu8a0) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: ROB Series](/category:_ROB_Series "wikilink") [category: Robots-kits](/category:_Robots-kits "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")