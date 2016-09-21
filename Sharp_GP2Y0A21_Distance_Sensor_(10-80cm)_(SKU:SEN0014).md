---
title: Sharp GP2Y0A21 Distance Sensor (10-80cm) (SKU:SEN0014)
permalink: /Sharp_GP2Y0A21_Distance_Sensor_(10-80cm)_(SKU:SEN0014)/
---

![Sharp GP2y0a21 IR Ranger Sensor (SKU:SEN0014)](image/Sharp_GP2D12_IR_Ranger_Sensor_1.png "wikilink")

Introduction
------------

The Sharp distance sensors are a popular choice for many projects that require accurate distance measurements. This IR sensor is more economical than sonar rangefinders, yet it provides much better performance than other IR alternatives. Interfacing to most microcontrollers is straightforward: the single analog output can be connected to an analog-to-digital converter for taking distance measurements, or the output can be connected to a comparator for threshold detection. The detection range of this version is approximately 10 cm to 80 cm (4" to 32"); a plot of distance versus output voltage is shown below.

The GP2Y0A21 uses a 3-pin JST connector that connects to our 3-pin JST cable for Sharp distance sensors (not included) as shown in the upper picture on the right. It is also simple to solder three wires to the sensor where the connector pins are mounted (see the lower picture to the right). When looking at the back, the three connections from left to right are power, ground, and the output signal.

NOTE: All Sharp sensors from DFRobot are shipped with JST cable.

Specification
-------------

-   operating voltage: 4.5 V to 5.5 V
-   average current consumption: 30 mA (typical)
-   distance measuring range: 10 cm to 80 cm (4" to 32")
-   output type: analog voltage
-   output voltage differential over distance range: 1.9 V (typical)
-   response time: 38 ± 10 ms
-   package size: 29.5×13.0×13.5 mm (1.16×0.5×0.53")
-   weight: 3.5 g (0.12 oz)

connection diagram
------------
 ![ GP2y0a21_connect](image/gp2y0a21.png "wikilink")

Sample Code
-----------

``` cpp
/******** start code ********/
/*
 *  created     2013-07-12
 *  by      lisper (leyapin@gmail.com)
 *  function    test gp2d12, read value from A0
 *
 *      VCC -- VCC
 *      GND -- GND
 *      Signal -- Analog 0
 */

#define pin A0

void setup () {
    Serial.begin (9600);
    pinMode (pin, INPUT);
}

void loop () {
    uint16_t value = analogRead (pin);
    uint16_t range = get_gp2d12 (value);
    Serial.println (value);
    Serial.print (range);
    Serial.println (" mm");
    Serial.println ();
    delay (500);
}

uint16_t get_gp2d12 (uint16_t value) {
    if (value < 10) value = 10;
    return ((67870.0 / (value - 3.0)) - 40.0);
}

/******** end code ********/
```

Documents
---------

[Datasheet](http://www.dfrobot.com/image/data/SEN0014/gp2y0a21yk0f.pdf)
[Reference(See examples of similar sharp distance sensor.)](http://www.dfrobot.com/wiki/index.php?title=Sharp_GP2Y0A710K_Distance_Sensor_(100-550cm)_(SKU:sen0085))
![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Sharp GP2Y0A21 Distance Sensor (10-80cm) (SKU:SEN0014)](http://www.dfrobot.com/index.php?route=product/product&filter_name=sen0014&product_id=328)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")