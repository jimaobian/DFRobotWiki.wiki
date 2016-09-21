---
title: Weight Sensor Module SKU:SEN0160
permalink: /Weight_Sensor_Module_SKU:SEN0160/
---

![Weight Sensor Module(SKU:SEN0160)](image/DSC1120.jpg "wikilink")

Introduction
------------

Weight Sensor Module is based on HX711,which is a precision 24-bit analog-to-digital convertor designed for weigh scale and industrial control applications to interface directly with a bridge sensor.Compared with other chips, HX711 not only has a few basic function,also contains high integration,fast response,immunity,and other features.The chip lowedrs the cost of the electronic scale,at the same time,improving the performance and reliability.

The input interface of this weight sensor module is used sensor interface,which is compatible with Arduino I/O port.The output adopts compact terminal that makes weight sensor module easier to connect the weight sensor.It's the best choose for electronic enthusiast to do some tiny home scale.

The weight sensor module can be combined with weight sensor on the market. We also help you to pick a small range of weight sensor.

Specification
------------


### 24-Bit Analog-to-Digital Converter for Weight Scales (HX711)

-   Two selectable differential input channels
-   On-chip active low noise PGA with selectable gain of 32,64 and 128
-   On-chip power supply regulator for load-cell and ADC analog power supply
-   On-chip oscillator requiring no external component with optional external crystal
-   On-chip power-on-rest
-   Simple digital control and serial interface: pin-driven controls, no programming needed
-   Selectable 10SPS or 80SPS output data rate
-   Simultaneous 50 and 60Hz supply rejection
-   Supply Voltage: 2.6V~5.5V
-   Current: &lt;1.6mA
-   Working temperature: -40~85°C
-   16 pin SOP-16 package

### Weight Sensor Module

-   Range:1kg
-   Excitation voltage: 5-15 V
-   Output sensitivity: 1.0±0.15mV/V
-   Synthetical error: 1 per thousand cent of full scale
-   Zero shift: 0.05/0.03 （30min）%F.S
-   Zero temperature shift: 0.05/0.03 %F.S/10°C
-   Zero output: ±0.1mV/V
-   Input impedance: 1055±15 Ω
-   Output impedance: 1000±5 Ω
-   Overload capability: 200 %F.S
-   Output: Analog output
-   Size: 33mm\*38mm

Tutorial
------------
 The range of the weight scale is only 1kg. So, it's very appropriate for you to make a kitchen scale.we will bring you a step by step tutorial to make one and print the data by Arduino Serial Monitor.

### Hardware Requirement

1.  1x [DFRduino UNO R3](http://www.dfrobot.com/index.php?route=product/product&product_id=838&search=uno&description=true)
2.  1x [Weight Sensor Module](http://www.dfrobot.com/index.php?route=product/product&product_id=1031&search=Sen0160&description=true)
3.  1x [IO Expansion Shield for Arduino V7.1](http://www.dfrobot.com/index.php?route=product/product&product_id=1009&search=v7&description=true&category_id=48)
4.  1x Weighing platform [Reference 3D model](http://www.dfrobot.com/image/data/SEN0160/3D%20module%20design.rar)

Note:The weighing platform will be made by yourself according to the weight sensor machine drawing.The following figure show the weight sensor machine drawing. ![ Machine Drawing](image/machine_drawing1.jpg "wikilink")

#### Connection Diagram

![ Connection Diagram](image/Connection_Diagram_HX711.png "wikilink")

![ Physical wiring diagram](image/Connection_Diagram_HX711_2.png "wikilink")

## Software Requirement


-   [Arduino IDE](http://arduino.cc/en/Main/Software)
-   [Hx711 library](http://www.dfrobot.com/image/data/SEN0160/Arduino%20sample%20code.zip)

## Detail Steps
 1. Install the [Arduino library](http://www.dfrobot.com/image/data/SEN0160/Arduino%20sample%20code.zip) to your Arduino IDE. Open the sample code ,which is named SerialScale.ino.

![ sample code](image/HX711_5.png "wikilink")

2. Upload the sample code to UNO. When finished, you put the weight sensor horizontally, one end with four wires is fixed on the table, the other one suspended.

![ place the sensor](image/HX711_6.png "wikilink")

3. Open the Serial montior，and press the sensor according to the label direction.

![ label direction](image/HX711_7.png "wikilink")

![ press the sensor](image/HX711_8.png "wikilink")

Check the Serial monitor, when you press the sensor

**Left image: Normal data.The date will have a growth process with different intensity of hand.**

Right image:Abnormal data.

**Possible Reasons:**
a. Forced direction is wrong.
b. Maybe the connection isn't firm.
![ The date in the Serial Monitor](image/HX711_11.png "wikilink")

4. Install the weighing platform

![ weight platform](image/HX711_14.jpg "wikilink")

5. Thus, far ,the weight scale will be finished within one more step-- zero adjustment.

Open the Hx711 library folder , and find the file Hx711.h, open it. Locate the statement

`void setScale(float scale = 1992.f);`

You only need to adjust the number 1992 to find the appropriate value for weight scale. Save the h file, and upload the above code again.

The structure of the weight sensor
------------
 ![450px](image/Internal_structure_of_the_sensor.png "wikilink")

Old Version Wiki
------------
 [Old Version Wiki](http://www.dfrobot.com/wiki/index.php/Weight_Sensor_Module_V1)

Documents
---------

1.  [schematic](http://www.dfrobot.com/image/data/SEN0160/Weight%20Sensor%20Module%20V0.2%20SCH.pdf)
2.  [Hx711 datasheet](http://www.dfrobot.com/image/data/SEN0160/hx711_english.pdf)

![image:nextredirectltr.pngGo](image/nextredirectltr.png "wikilink") Shopping [Weight Sensor Module(SKU:SEN0160)](http://www.dfrobot.com/index.php?route=product/product&product_id=1031&search=sen0160&description=true)
[category: Product Manual](/category:_Product_Manual "wikilink") [category: SEN Series](/category:_SEN_Series "wikilink") [category: Sensor](/category:_Sensor "wikilink")

[category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")