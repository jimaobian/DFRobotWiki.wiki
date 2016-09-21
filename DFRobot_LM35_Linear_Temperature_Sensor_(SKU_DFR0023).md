---
title: DFRobot LM35 Linear Temperature Sensor (SKU:DFR0023)
permalink: /DFRobot_LM35_Linear_Temperature_Sensor_(SKU:DFR0023)/
---

![DFRobot LM35 Linear Temperature Sensor](image/sensors_for_DFR0023.jpg "wikilink")

Introduction
------------

The *DFRobot LM35 Linear Temperature Sensor* is based on the semiconductor LM35 temperature sensor. The DFRobot LM35 Linear Temperature Sensor can be used to detect ambient air temperature. This sensor is produced by National Semiconductor Corporation and offers a functional range between 0 degree Celsius to 100 degree Celsius. Sensitivity is 10mV per degree Celsius. The output voltage is proportional to the temperature.
It is commonly used as a temperature measurement sensors. It includes thermocouples, platinum resistance, thermal resistance and temperature semiconductor chips, which commonly used in high temperature measurement thermocouples. Platinum resistance temperature used in the measurement of 800 degrees Celsius, while the thermal resistance and semiconductor temperature sensor suitable for measuring the temperature of 100-200 degrees or below, in which the application of a simple semiconductor temperature sensor has good linearity and high sensitivity. The LM35 linear temperature sensor and sensor-specific expansion of Arduino board, in combination, can be very easy to achieve.

Specification
-------------

-   Based on the semiconductor LM35 temperature sensor
-   Can be used to detect ambient air temperature
-   Sensitivity: 10mV per degree Celcius
-   Functional range: 0 degree Celsius to 100 degree Celsius

Tutorial
--------

### Connection Diagram

![center](image/DFR0023_Diagram.png "wikilink")

### Sample Code1

[Library installation](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

``` cpp
void setup()
{
    Serial.begin(9600);//Set Baud Rate to 9600 bps
}

void loop()
{
    int val;
    int dat;
    val=analogRead(0);//Connect LM35 on Analog 0
    dat=(500 * val) /1024;;
    Serial.print("Temp:"); //Display the temperature on Serial monitor
    Serial.print(dat);
    Serial.println("C");
    delay(500);
}
```

### Sample Code 2

``` cpp
float tempC;
int reading;
int tempPin = 0;
void setup()
{
  Serial.begin(9600);
  analogReference(INTERNAL);
}
void loop()
{
  reading = analogRead(tempPin);
  tempC = reading / 9.31;
  Serial.print("Temp:"); //Display the temperature on Serial monitor
  Serial.print(tempC);
  Serial.println("C");
  delay(500);
}
```

Trouble shooting
----------------

More question and cool idea,[visit DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

-   [Datasheet](http://www.dfrobot.com/image/data/DFR0023/DFR0023_Datasheet.pdf)

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink")[Click to buy on DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0023&category_id=0&description=1&model=1&product_id=76)
![image:nextredirectltr.png](image/nextredirectltr.png "wikilink") [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")