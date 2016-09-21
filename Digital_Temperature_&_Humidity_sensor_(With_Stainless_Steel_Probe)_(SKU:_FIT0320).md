---
title: Digital Temperature & Humidity sensor (With Stainless Steel Probe) (SKU: FIT0320)
permalink: /Digital_Temperature_&_Humidity_sensor_(With_Stainless_Steel_Probe)_(SKU:_FIT0320)/
---

Introduction
------------

![SHT1x Humidity and Temperature Sensor (SKU: DFR0066)](image/SHT1x_Humidity_and_Temperature_Sensor.jpg "wikilink")

This is uses *SHT1x sensor*. SHT1x is individually calibrated in a precision humidity chamber. The calibration coefficients are programmed into an OTP memory on the chip. These coefficients are used to internally calibrate the signals from the sensors. The 2-wire serial interface and internal voltage regulation allows for easy and fast system integration. The tiny size and low power consumption makes SHT1x the ultimate choice for even the most demanding applications.

Specifition
-----------

-   2 factory calibrated sensors for relative humidity & temperature
-   Digital 2-wire interface
-   Precise dewpoint calculation possible
-   Measurement range: 0-100% RH
-   Absolute RH accuracy: +/- 2% RH (10...90% RH)
-   Repeatability RH: +/- 0.1% RH
-   Temp. accuracy: +/- 0.3°C @ 25°C
-   Fast response time &lt; 4 sec.
-   Low power consumption (typ. 30 µW)
-   Low cost
-   High precision sensor at low cost
-   Leading CMOSens Technology for superior long-term stability

Applications
------------

-   telepoint base stations
-   electronic control cabinet
-   production site, storehouse
-   machine rooms
-   greenhouses
-   animal farming
-   medicine stock

connecting diagram
------------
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
-   [Example C Code](http://www.sparkfun.com/datasheets/Sensors/SHT15-Testing.zip)
-   [RoHS Certificate](http://www.sensirion.com/images/getFile?id=123)
-   [Calibration Certificate](http://www.sensirion.com/images/getFile?id=11)
-   [Application Notes](http://www.sensirion.com/en/02_sensors/03_humidity/00_humidity_temperature_sensor/03_humidity_sensor_sht15.htm)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [SHT1x Humidity and Temperature Sensor (SKU: DFR0066)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0066&category_id=0&description=1&model=1&product_id=80)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: FIT_Series](/category:_FIT_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")