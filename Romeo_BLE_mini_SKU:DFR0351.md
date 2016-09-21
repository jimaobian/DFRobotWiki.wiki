---
title: Romeo BLE mini SKU:DFR0351
permalink: /Romeo_BLE_mini_SKU:DFR0351/
---

![Romeo BLE mini SKU:DFR0351](image/Romeo_BLE_mini_SKU-DFR0351.jpg "wikilink")

Introduction
------------

Romeo BLE mini is a simplified version of Romeo board. It inherits all functions of Romeo BLE. Moreover, IT GOT A SMALLER SIZE!Yes, you got it all. It has 8 Digital pins, 4 analog pins and integrates Bluetooth 4.0 wireless communication function. And it can easy to drive the mobile platform using two 1.5A H-bridged Motor Driver to meet the needs of most small scale robots. We hope Romeo BLE mini will be a good assistant to Makers.

Specification
-------------

|              |                                                         |                                                              |
|--------------|---------------------------------------------------------|--------------------------------------------------------------|
| '''Basic ''' | **Feature**

                |- style="vertical-align:top;" |

                -   Microcontroller: Atmega328P
                -   Bootloader: Arduino UNO
                -   8 Digital I/O ports with 2 PWM Outputs(Pin11,Pin10)
                -   4 10-bit analog input ports
                -   TTL I2C ICSP interfaces
                -   On-board BLE chip: TI CC2540
                -   Transmission range: more than 50m
                -   Size：45x38.5mm                                      | -   Easy to use BLE firmware updating
                                                                          -   Transparent communication through Serial
                                                                          -   Wireless Programming Via BLE
                                                                          -   Support AT command to config the BLE
                                                                          -   Support Bluetooth HID
                                                                          -   Support the master-salve machine switch
                                                                          -   Auto sensing/switching external power input
                                                                          -   Two way H-bridged Motor Driver with 1.5A maximum current  |

Board Overview
--------------

<table>
<tbody>
<tr class="odd">
<td><p><a href="/image:400px-Romeo_BLE_mini_1_with_lab-new.png" title="wikilink">450px|center</a></p></td>
<td><table>
<tbody>
<tr class="odd">
<td><p><strong>Label</strong></p></td>
<td><p><strong>Name</strong></p></td>
<td><p><strong>Description</strong></p></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>+VIN—</p></td>
<td><p>External power input 6.5~10v</p></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>+Servo—</p></td>
<td><p>Digital port power input 5~20v</p></td>
</tr>
<tr class="even">
<td><p>3</p></td>
<td><p>MA1 MA2/<br />
MB1 MB2</p></td>
<td><p>motor controls A/B : MA1(PIN3) MA2(PIN5) MB1(PIN9) MB2(PIN6)</p></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>I2C</p></td>
<td><p>I2C interface</p></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>A 5V GND</p></td>
<td><p>Analog Port 0,1,2,3</p></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>D VCC GND</p></td>
<td><p>Digital Port 2,4,7,8,10(pwm),11(pwm),12,13</p></td>
</tr>
<tr class="even">
<td><p>7</p></td>
<td><p>LED light</p></td>
<td><p>PWR-power indicator；<br />
TX/RX-Data transmissing/receiving indicator；<br />
L-D13 led；<br />
LINK-Bluetooth link indicator；<br />
PAIR-Bluetooth pair indicator；<br />
WARN-Motor driver warning indicator(lighting when temperature is too high or current too large)</p></td>
</tr>
<tr class="odd">
<td><p>8</p></td>
<td><p>RESET</p></td>
<td><p>Reset button</p></td>
</tr>
<tr class="even">
<td><p>9</p></td>
<td><p>BOOT</p></td>
<td><p>Used for update BLE Firmware</p></td>
</tr>
<tr class="odd">
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

Tutorial
--------

In this tutorial, you can control two motors by enter("a","b","c","d","e") in Serial Monitor on PC.

|                  |
|------------------|
| ### Requirements |

-   **Hardware**
    -   Romeo BLE mini x1
    -   6v Motro x2
-   **Software**
    -   Arduino IDE V1.6.5 [Click to Download Arduino IDE](https://www.arduino.cc/en/Main/Software)

### Connection Diagram

![center](image/DFR0351+Motor.png "wikilink")

### Sample Code

[Download related Library](https://github.com/CainZ/Romeo-BLE-mini/blob/master/ROMEO_M.zip?raw=true).
[About Library installation](https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0)

``` cpp
#include <Romeo_m.h>
void setup(void)
{
     Romeo_m.Initialise();
     Serial.begin(115200); //Set Serial Baud
}
void loop(void)
{
  char val;
  if(Serial.available()>0)
    {
     val = Serial.read();
     }
      switch(val){
            case 'a'://Go forward
            Romeo_m.motorControl(Forward,200,Forward,200);
            break;
            case'b'://Go back
            Romeo_m.motorControl(Reverse,100,Reverse,100);
            break;
            case'c'://Turn left
            Romeo_m.motorControl(Forward,100,Reverse,100);
            break;
            case'd'://Turn right
            Romeo_m.motorControl(Reverse,200,Forward,100);
            break;
            case'e'://Stop
            Romeo_m.motorStop();
            break;
            default: break;
            }
}

```

Configure the BLE through AT command
------------------------------------

There are three revolutionary BLE firmware versions now, maybe it will be more. For the reason of unified management, we will put all BLE AT command on the BLUNO wiki page
[Configure the BLE through AT command](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Configure_the_BLE_through_AT_command).

Bluno Beetle Basic Demo
-----------------------

In this section, you can use the Romeo BLE mini to connect with the Android phone or iPhone .The Step by Step tutorial of the Romeo BLE mini is almost the same with the Bluno.
[Bluno Basic Demo](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Bluno_Basic_Demo)

Wireless Programming via BLE
----------------------------

In this section, we will learn how to Upload the sketch on air via BLE. It is really amazing that you can do uploading process without a line.The Step by Step tutorial of

the Romeo BLE mini is almost the same with the Bluno.
[How to Wireless Programming through BLE](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Wireless_Programming_via_BLE).

Update BLE Firmware
-------------------

It is better to update the newest firmware for the better experience. As Romeo BLE mini is using CC2540 chip, the method of the updating is very close to BLUNO. Please choose "Bluno" firmware. Or it won't work.
[How to update the BLE firmware](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Update_BLE_Firmware_on_Bluno.EF.BC.88AT.2BVERSION_to_check_the_version.EF.BC.89).

ICSP interface
--------------

image:Romeo_BLE_mini2.png|1 image:DFR0339 ICSP.png|2

-   ICSP1: Atmega 328P
-   ICSP2: CC2540

More
----

[Romeo BLE mini Libraries](https://github.com/CainZ/Romeo-BLE-mini/blob/master/ROMEO_M.zip?raw=true)
[Romeo BLE mini Schematics](https://github.com/CainZ/Romeo-BLE-mini/blob/master/Romeo%20BLE%20mini%20V1.1%20Schematics%20.pdf)

![link=<http://www.dfrobot.com/>](image/shopping_car.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1367&search=DFR0351&description=true#.VqtPUhV96Uk) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)

