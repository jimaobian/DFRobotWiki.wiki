---
title: Analog Rotation Sensor V2 (SKU: DFR0058)
permalink: /Analog_Rotation_Sensor_V2_(SKU:_DFR0058)/
---

![Analog Rotation Sensor V2 (SKU: DFR0058)](image/DFR0058.jpg "wikilink")

Introduction
------------

This *V2 Rotation Sensor* is arduino compatible multi-ring rotation analog sensor. It is based on multi-turn precision potentiometer. It can rotate upto 10 laps. If the sensor input 5V voltage power, then the 5000mV will be divided into 3600 portions(10 laps), when you adjust the rotation of the 3 degrees and then the voltage will have 2mV change, so you can accurately achieve the effect of voltage with small changes. and it is easy to be connected to Arduino or DFRduino with our sensor expansion board.

Specification
-------------

-   Arduino compatible
-   Operating Voltage: +3.3-5V DC
-   Signal Type: analog signal
-   Size: 50x22mm
-   Tnterface Mode: Gravity interface (PH2.0-3)
-   Rotation Angle: 3600 degrees
-   Weight: 20g

Pin Definition
--------------

|                                                   |                                                                                                                                                                                         |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![400px](image/DRF0058_pin.png "wikilink") | |           |                                     |       |                                                             |     |                         |      |                      |
                                                     |-----------|-------------------------------------|-------|-------------------------------------------------------------|-----|-------------------------|------|----------------------|
                                                     | **Color** | **Description** |- align = "center" | BLACK | GND |- style="background-color:\#B7DDE8; " align = "center" | RED | VCC |- align = "center" | BLUE | Analog Signal Output |  |

Tutorial
--------

In this tutorial we rotate the Analog Rotation Sensor V2 to output the analog voltage value in the serial port.

|                   |
|-------------------|
| #### Requirements |

-   **Hardware**
    -   UNO x1
    -   Analog Rotation Sensor V2 x1
-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE from Arduino®](https://www.arduino.cc/en/Main/Software)

{|style="width: 95%;background-color:\#FFEFCF;" |

#### Connection Diagram

|} ![Analog Rotation Sensor V2 connection diagram](image/DFR0058_Connection.png "wikilink")
{|style="width: 95%;background-color:\#FFEFCF;" |

#### Sample Code

|}

``` cpp
const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to
const int analogOutPin = 9; // Analog output pin that the LED is attached to

int sensorValue = 0;        // value read from the pot
int outputValue = 0;        // value output to the PWM (analog out)

void setup() {
  // initialize serial communications at 9600 bps:
  Serial.begin(9600);
}

void loop() {
  // read the analog in value:
  sensorValue = analogRead(analogInPin);
  // map it to the range of the analog out:
  outputValue = map(sensorValue, 0, 1023, 0, 255);
  // change the analog out value:
  analogWrite(analogOutPin, outputValue);

  // print the results to the serial monitor:
  Serial.print("sensor = ");
  Serial.print(sensorValue);
  Serial.print("\t output = ");
  Serial.println(outputValue);

  // wait 2 milliseconds before the next loop
  // for the analog-to-digital converter to settle
  // after the last reading:
  delay(20);
}
```

Dimension Diagram
-----------------

![1000px](image/DFR0058_Dimension.png "wikilink")

More
----

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=86&search=DFR0058&description=true#.VsK77vmF6Uk) or [Analog Rotation Sensor V2 (SKU: DFR0058)](http://www.dfrobot.com/index.php?route=product/product&keyword=dfr0058&category_id=0&description=1&model=1&product_id=86)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: DFR Series](/category:_DFR_Series "wikilink") [category: Sensors](/category:_Sensors "wikilink")

[category:source](/category:source "wikilink") [category:Diagram](/category:Diagram "wikilink")