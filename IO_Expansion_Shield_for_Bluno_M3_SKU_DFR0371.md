---
title: IO Expansion Shield for Bluno M3 SKU:DFR0371
permalink: /IO_Expansion_Shield_for_Bluno_M3_SKU:DFR0371/
---

![IO Expansion Shield for Bluno M3](image/DFR0371.JPG "wikilink")

Introduction
------------

Say goodbye to messy cables! This IO shield is a powerful expansion shield for the Bluno M3. The breakouts for digital pins range from D0 to D38, including 5 UARTS, 8 PWM pins and 8 analog pins. The IO Expansion shield uses a convenient color coded 3 pin format for signal, voltage and ground that is useful if used with a large range of devices. The IO expansion shield also integrates an external power connector for servos - if you need to power a large array of servos, use the screw terminals to connect your power supply and drive them directly from your Bluno M3. It will switch to the right power source automatically. An intelligent power regulator allows you to connect a battery and USB cable simultaneously, and an on-board voltage switch makes it easy to change the output voltage, making 3.3V or 5V sensors compatible.

Specification
-------------

-   Interface:
    -   39 GPIO pins with color-coded headers
    -   8 PWM pins
    -   8 Analog Input pins
    -   5 UARTS
    -   1 I2C/IIC
    -   1 SPI
    -   External power connector for servos
    -   3.3V/5V power switch
-   Dimensions: 69mm \* 54mm

Board Overview
--------------

<table>
<tbody>
<tr class="odd">
<td><p><a href="/image:DFR0371_Pinout.png" title="wikilink">image:DFR0371_Pinout.png</a></p></td>
<td><table>
<tbody>
<tr class="odd">
<td><p><strong>Num.</strong></p></td>
<td><p><strong>Name</strong></p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>Servo Power Port</p></td>
<td><p>5-12V</p></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>External Power Port</p></td>
<td><p>7-12V</p></td>
</tr>
<tr class="even">
<td><p>3</p></td>
<td><p>3.3V/5V Operating Voltage Switch</p></td>
<td><p>Select output voltage</p></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>Reset Button</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>UARTS and I2C</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>Analog Input Ports</p></td>
<td><p>Black: GND;<br />
Red: 5V;<br />
Blue: Analog Input pins (0~7)</p></td>
</tr>
<tr class="even">
<td><p>7</p></td>
<td><p>SPI</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>8</p></td>
<td><p>I/O Voltage Instruction</p></td>
<td><p>Silk-Screen:<br />
White background: supports 5V;<br />
Black background supports 3.3V only</p></td>
</tr>
<tr class="even">
<td><p>9</p></td>
<td><p>Digital I/O ports</p></td>
<td><p>Black: GND;<br />
Red: 5V;<br />
Green: Digital I/O pins (0~38)</p></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

Interface Reference
-------------------

### 5V-supported Pins

There are 17 5V-supported pins on the shield.

-   Digital I/O pins with white background support 5V power input
-   Digital I/O pins with black background support 3.3V power input only, be careful!

### Indicator LED “L”

An on-board LED is connecting D13 digital I/O pin.

### Color-coded 3-Pin Interface

Green: Digital Signal Blue: Analog Signal Red: VCC Black: GND There are two rows pin headers beside the signal pin headers. They are arranged in regular sequence as Signal/VCC/GND, which is compatible with sensor pins order. All Red pins and Black pins are linked respectively. ’’’Note: Since there are a lot of 5V signal analog sensors that have an operating voltage that is higher than Bluno's operating voltage, we have added bleeder circuits on the shield analog section. They can convert the voltage signal from 0~5V to 0~3.3V one and protect micro controller.’’’

### USART and I2C Interface

The shield provides 5 UARTS and 1 I2C interface. Since COM3 and default I2C interface use the same I/O pins, they can’t work simultaneously. You can redefine the I2C pins to avoid this conflict. Refer to [Bluno Me reference manual——I2C](https://www.dfrobot.com/wiki/index.php?title=Bluno_M3_Reference_Manual#I2C.2FIIC)

### 3.3V/5V operating voltage switch

The shield includes a voltage hardware setting through a switch to allow compatibility with a bigger range sensors and modules. It can change the color code VCC pins output voltage to 3.3V or 5V.

### External Power port

There is an external power port on the shield, which connecting to the M3 on-board external power port. The input voltage could be 7~12V. And when the board is connected to the USB and External power simultaneously, the power resource will change to the external automatically

### Servo power port (5~12V)

Servo power port A external power connector for servos, as in other products of this family. If you need to power a large array of servos, use the screw terminals to connect your power supply and just drive it directly from your M3 Servo power port is only connecting to the color-code pin headers, it won’t power the MCU. When you power the board with USB or external power port, and if you connect a power resource (&gt;5V) to the servo power port, color-code VCC pin headers will get power from Servo power port automatically.

FAQ
---

There are no questions about this product yet, if you have any problems or suggestions, you are welcome to email us or post on our forum! Thank you!

{|style="background-color:\#FCF8E3;color:\#8A6D3B;" |style="padding: 10px;"|If you have any questions or cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/) |}

More
----

[Schematic](https://github.com/Arduinolibrary/DFRobot_IO_Expansion_Shield_for_Bluno_M3/raw/master/DFR0371%20IO%20Expansion%20Shield%20for%20Bluno%20M3(V1.0)%E5%8E%9F%E7%90%86%E5%9B%BE.pdf)
[SVG files](https://github.com/Arduinolibrary/DFRobot_IO_Expansion_Shield_for_Bluno_M3/raw/master/DFR0371_SVG.zip)
[Github repository](https://github.com/Arduinolibrary/DFRobot_IO_Expansion_Shield_for_Bluno_M3)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get it from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1370&search=DFR0371&description=true#.VqtQ-xV96Uk) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

