---
title: DHT11 Temperature and Humidity Sensor (SKU: DFR0067)
permalink: /DHT11_Temperature_and_Humidity_Sensor_(SKU:_DFR0067)/
---

![DHT11 Temperature and Humidity Sensor](image/Temperature_and_Humidity_Sensor.jpg "wikilink")

Introduction
------------

This *DHT11 Temperature and Humidity Sensor* features a calibrated digital signal output with the temperature and humidity sensor complex. Its technology ensures the high reliability and excellent long-term stability. A high-performance 8-bit microcontroller is connected. This sensor includes a resistive element and a sense of wet NTC temperature measuring devices. It has excellent quality, fast response, anti-interference ability and high cost performance advantages.

Each DHT11 sensors features extremely accurate calibration of humidity calibration chamber. The calibration coefficients stored in the OTP program memory, internal sensors detect signals in the process, we should call these calibration coefficients. The single-wire serial interface system is integrated to become quick and easy. Small size, low power, signal transmission distance up to 20 meters, making it a variety of applications and even the most demanding applications. The product is 4-pin single row pin package. Convenient connection, special packages can be provided according to users need.

Specification
-------------

-   Supply Voltage: +5 V
-   Temperature range :0-50 °C error of ± 2 °C
-   Humidity :20-90% RH ± 5% RH error
-   Interface: Digital

Tutorial
--------

### Connecting diagram

![](image/DFR0067_diagram.png "wikilink")

### Sample Code

Please download the [DHTLib](http://www.dfrobot.com.cn/image/data/DFR0067/dht11.zip) to your Arduino library first.

``` cpp
#include <dht11.h>
dht11 DHT;
#define DHT11_PIN 4

void setup(){
  Serial.begin(9600);
  Serial.println("DHT TEST PROGRAM ");
  Serial.print("LIBRARY VERSION: ");
  Serial.println(DHT11LIB_VERSION);
  Serial.println();
  Serial.println("Type,\tstatus,\tHumidity (%),\tTemperature (C)");
}

void loop(){
  int chk;
  Serial.print("DHT11, \t");
  chk = DHT.read(DHT11_PIN);    // READ DATA
  switch (chk){
    case DHTLIB_OK:
                Serial.print("OK,\t");
                break;
    case DHTLIB_ERROR_CHECKSUM:
                Serial.print("Checksum error,\t");
                break;
    case DHTLIB_ERROR_TIMEOUT:
                Serial.print("Time out error,\t");
                break;
    default:
                Serial.print("Unknown error,\t");
                break;
  }
 // DISPLAT DATA
  Serial.print(DHT.humidity,1);
  Serial.print(",\t");
  Serial.println(DHT.temperature,1);

  delay(1000);
}
```

Trouble shooting
----------------

More question and cool idea, visit [DFRobot Forum](http://www.dfrobot.com/index.php?route=DFblog/blogs)

More
----

-   **Documents**
    -   [DHT11 DataSheet](http://www.dfrobot.com/image/data/DFR0067/DFR0067_DS_10.pdf)

<!-- -->

-   **Share**
    -   [Relative humidity to absolute humidity calculator](http://planetcalc.com/2167/)

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink") BUY from [DFRobot Store](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0067&category_id=0&description=1&model=1&product_id=174) or [DFRobot Distributor List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

[category: Product_Manual](/category:_Product_Manual "wikilink") [category: DFR_Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink") [category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")