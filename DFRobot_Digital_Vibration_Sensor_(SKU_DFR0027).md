---
title: DFRobot Digital Vibration Sensor (SKU:DFR0027)
permalink: /DFRobot_Digital_Vibration_Sensor_(SKU:DFR0027)/
---

Introduction
------------

![DFRobot Digital Vibration Sensor](image/sensors_for_arduino5.png "wikilink") The *DFRobot Digital Vibration Sensor* is a digital Plug and Play sensor blocks. It has vibration switch digital input module and dedicated sensor expansion boards with the Arduino in combination. It can sense the weak vibration signals, which can be realized with the shock interaction with relevant works.
**Product Performance:**

-   The conductive pin will make an instant turn-on (ON) state when touched by the outside force to achieve the proper vibration force, or an appropriate speed from the (partial) energy.
-   No direction, any angle may burst.
-   The switch is suitable for small-current circuit (secondary circuit) or (IC) of the trigger.
-   At room temperature and normal use the next switch service life is up to 10 million times (times/1sec).

Specification
-------------

-   On-Time: 0.1ms
-   Open circuit resistance: 10Mohm

Pin Definition
--------------

Relay module pin definition :

:\#Input

:\#Power

:\#GND

![digital input module](image/Digital_Vibration_Sensor.png "wikilink")

Connection Diagram
------------------

![Digital module connection diagram](image/Digital_Vibration_Sensor_Connection_Diagram.png "wikilink")

Sample Code
-----------

``` cpp
#define SensorLED     13
#define SensorINPUT   3  //Connect the sensor to digital Pin 3 which is Interrupts 1.

unsigned char state = 0;

void setup()
{
  pinMode(SensorLED, OUTPUT);
  pinMode(SensorINPUT, INPUT);
  attachInterrupt(1, blink, FALLING);// Trigger the blink function when the falling edge is detected

}
void loop()
{
      if(state!=0)
      {
        state = 0;
        digitalWrite(SensorLED,HIGH);
        delay(500);
      }
      else
        digitalWrite(SensorLED,LOW);
}


void blink()//Interrupts function
{
  state++;
}
```

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [DFRobot Digital Vibration Sensor (SKU:DFR0027)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0027&category_id=0&description=1&model=1&product_id=79)

[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")