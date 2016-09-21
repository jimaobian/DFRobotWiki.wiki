---
title: Digital Temperature and Humidity sensor (With Stainless Steel Probe) (SKU:SEN0148)
permalink: /Digital_Temperature_and_Humidity_sensor_(With_Stainless_Steel_Probe)_(SKU:SEN0148)/
---

![Digital Temperature and Humidity sensor (With Stainless Steel Probe) (SKU: SEN0148)](image/IGP0526.jpg "wikilink")

Introduction
------------

This is an anti-rust, robust and precise SHT1x sensor, which can master enterprise-class and industrial-level applications. It can be applied in various fields: telepoint base stations, electronic control cabinet, production site, storehouse, machine rooms, greenhouses, animal farming, medicine stock and etc. Metallic package enables it to deal with the very dusty or other severe circumstance. the wall-hanging style makes it easy to install.

The metallic mesh covering the sensor adopts method of infiltering copper during sintering to enhance the temperature resistance, pressure resistance, and wearing resistance of it. The 2-wire serial interface and internal voltage regulation allows for easy and fast system integration. Moreover, it's Arduino compatible and we will supply the library for it.

Specifition
-----------

-   Metallic package
-   Wall-hanging style
-   Leading CMOSens Technology
-   High precision sensor
-   Low power consumption: 0.15mW(Average)
-   Interface Type: Serial (I2C non standard)
-   Humidity Ranger: 0-100%RH
-   Temperature ranger: -10-80℃
-   Humidity accuracy:±5.0%RH
-   Temperature accuracy:±0.5℃
-   Fast response time &lt; 8 sec.
-   Size: 49mm x 14mm

Applications
------------

-   Telepoint base stations
-   Electronic control cabinet
-   Production site, storehouse
-   Machine rooms
-   Greenhouses
-   Animal farming
-   Medicine stock

Connecting diagram
------------------

-   Red wire - 5v
-   Blue wire - GND
-   Yellow wire - Clock wire
-   Black wire - Data wire

<span style="color: red; ">Caution: the line to the ground is blue instead of black.</span>

![](image/Temperature_and_humidity_sensor_(FIT0320).png "wikilink")

Sample Code
-----------

``` cpp
//Arduino Sample Code for SHT1x Humidity and Temperature Sensor
//www.DFRobot.com
//Version 1.0

#include <SHT1x.h>

// Specify data and clock connections and instantiate SHT1x object
#define dataPin  10
#define clockPin 11
SHT1x sht1x(dataPin, clockPin);

void setup()
{
   Serial.begin(38400); // Open serial connection to report values to host
   Serial.println("Starting up");
}

void loop()
{
  float temp_c;
  float temp_f;
  float humidity;

  // Read values from the sensor
  temp_c = sht1x.readTemperatureC();
  temp_f = sht1x.readTemperatureF();
  humidity = sht1x.readHumidity();

  // Print the values to the serial port
  Serial.print("Temperature: ");
  Serial.print(temp_c, DEC);
  Serial.print("C / ");
  Serial.print(temp_f, DEC);
  Serial.print("F. Humidity: ");
  Serial.print(humidity);
  Serial.println("%");

  delay(2000);
}
```

Documents
---------

-   [SHT1x Datasheet](http://www.sparkfun.com/datasheets/Sensors/SHT1x_datasheet.pdf)
-   [Arduino Library](http://www.dfrobot.com.cn/download/SHT1x.zip)
-   [Sensirion home page](http://www.sensirion.com)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Temperature and Humidity sensor (With Stainless Steel Probe) _SKU:SEN0148](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=912#.UniMMJH7k8M)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: FIT_Series](/category:_FIT_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")