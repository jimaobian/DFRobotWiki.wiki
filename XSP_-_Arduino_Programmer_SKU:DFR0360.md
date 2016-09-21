---
title: XSP - Arduino Programmer SKU:DFR0360
permalink: /XSP_-_Arduino_Programmer_SKU:DFR0360/
---

![XSP](image/DFR0360_overview.png "wikilink")


Introduction
------------

XSP Programmer is designed for Arduino/AVR device. Support both ISP and FTDI. No driver software is required. It could provide both 5V and 3.3V power output or shutdown power output. Support Xbee socket and auto-match ISP clock frequency. It will be your good friend, when you make some stuffs based on Arduino/AVR. It could work with [eClip programming Fixture](http://www.dfrobot.com/index.php?route=product/product&product_id=1307&search=eclip&description=true#.VePV__mqqAw) together.

![XSP](image/DFR0360_equal.png "wikilink")

(XSP is designed by Maker "LeoYan", sold on DFRobot store. A portion of this sale will given back to Arduino by LeoYan.)


Features
--------

-   Multi-function:
    -   Support Arduino/AVR ISP programming
    -   Support Arduino FTDI programming
    -   Support serial communication
-   Flexible Power Management:
    -   Support 5V/3.3V power output and shutdown power output
    -   When you turn off the output power, it will auto-match target voltage
-   Warning if the output power mismatch the target voltage
    -   Automatic short-circuit protection
-   Free Driver
    -   Free driver in MacOS and Linux
    -   Arduino IDE builtin driver in Windows
-   High Efficiency
    -   Max 2MHz clock frequency in ISP mode
    -   Auto-match ISP uploading speed (Compatible with devices such as 1MHz bare chip and 16MHz Arduino UNO)
    -   Max 250000bps serial port baud rate in FTDI mode
-   Easy to use
    -   Serial port configuring working mode
    -   Help menu
    -   Led status indicator
-   DFU firmware upgrading method


Specification
-------------

|                      |                     |
| :------------------- | :------------------ |
| Microcontroller:     | ATmega16U2@16MHz    |
| Operating Voltage:   | 5V DC               |
| Output Voltage:      | 5V / 3.3V / OFF     |
| Output Current:      | 300mA@5V / 60mA@3V3 |
| Interface:           | ISP / FTDI / XBee   |
| Max ISP clock speed: | 2MHz                |
| Max FTDI baud rate：  | 250000bps           |


XSP modules
-----------

XSP consists of 3 parts, you could use them according to your application.

![XSP Kit](image/DFR0360_struct.png "wikilink")

### Programmer

![Programmer](image/DFR0360_programmer.png "wikilink")

-   Socket Pinout

| Mode/Pin       | 1     | 2            | 3    | 4            | 5    | 6            | 7    | 8            |
| -------------- | ----- | ------------ | ---- | ------------ | ---- | ------------ | ---- | ------------ |
| align=“center” | FTDI: | align="left” | -    | align="left” | VCC  | align="left” | -    | align="left” |
| align=“center” | ISP:  | align="left” | MISO | align="left” | VCC  | align="left” | SCK  | align="left” |

:{|style="background-color:\#78CDF8;color:\#000000;" |**Note**：

-   DTR signal － If be enabled, high level default. When you open the serial port, it will output a 50ms low pulse, which could trigger MCU reset even if there is no 100nf capacitance connecting to MCU reset pin.

|}

### Adaptor

FTDI to XBee interface, ISP bonding pad reserved

![adaptor](image/DFR0360_adaptor.png "wikilink")

:{|style="background-color:\#78CDF8;color:\#000000;" |**Note**： FTDI doesn't include CTS signal, it is not used in Arduino. |}

### Cable

Connect Programmer, Adapter, eClip .etc. ![Cable](image/DFR0360_cable.png "wikilink")


Configuration
-------------

:{|style="background-color:\#78CDF8;color:\#000000;" |**Note**： You could config XSP function through serial port. Since it doesn't need to config its parameter frequently, we did following constraint to improve its work efficiency.

1.  After each time you open the serial port, you only could make once configuration.
2.  After you open the serial port, you can enter Configuration mode only if you input "NL/CR" before input any other characters. If you input other character, it will go into Work mode.
3.  If you want to enter Configuration mode again, you need to close and open serial port again.

|}

XSP could be configured by any COM debug tool. We will using Arduino IDE as our example.

-   Plug XSP into PC usb port, select COM port (Here is a MAC screen capture, different OS has different UI.)

![Cable](image/DFR0360_config1.png "wikilink")

-   Open Serial monitor, Select “Both NL & CR” (Red), press “Enter” keypad or click "Send" icon to enter configuration mode. (Don't input any character before this step, or it will go into work mode);

![Cable](image/DFR0360_config2.png "wikilink")

-   Input “help”, config its parameter according to the help instruction;

![Cable](image/DFR0360_config3.png "wikilink")

-   For example, if you want to set it as ISP mode, just input "mode=isp", and watch XSP indicator LED, when it is light, it means it has entered ISP mode. (There is no reply in the serial console);

![Cable](image/DFR0360_config4.png "wikilink")

-   Then, you could check the configuration by **<font color=red>"show"</font>** command;
-   Using **<font color=red>“save” </font>** command to save the configuration parameter to EEPROM, so it will keep the configuration after power down. If you only need a temporary use, just not save, and using "quit" command to exit the configuration mode, than the configuration takes effect before it is power down;

|                                                                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------------------|
| **Note**：

-   During the configuration, as long as nothing is entered over 60s, it will exit the Configuration mode, and enter into Work mode.  |


Indicator
---------

There are 5 indicator LEDs on XSP Programmer, representing its working condition.

<table style="width:80%;">
<colgroup>
<col width="8%" />
<col width="12%" />
<col width="12%" />
<col width="32%" />
<col width="15%" />
</colgroup>
<thead>
<tr class="header">
<th align="center"><p>State \ LED</p></th>
<th align="center"><p>FTDI</p></th>
<th align="center"><p>ISP</p></th>
<th align="center"><p>5V - 3V3</p></th>
<th align="center"><p>DATA</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center"><p>Power on self test</p></td>
<td align="center"><p>OFF</p></td>
<td align="center"><p>ON</p></td>
<td align="center"><p>ON - ON</p></td>
<td align="center"><p>ON</p></td>
</tr>
<tr class="even">
<td align="center"><p>Work-FTDI</p></td>
<td align="center"><p>ON@&quot;DTR＝ENABLE&quot;;<br />
FLASH@&quot;DTR＝DISABLE&quot;</p></td>
<td align="center"><p>OFF</p></td>
<td align="center"><p>FLASH</p></td>
<td align="center"><p>Fast FLASH during data transmission</p></td>
</tr>
<tr class="odd">
<td align="center"><p>Work-ISP</p></td>
<td align="center"><p>OFF</p></td>
<td align="center"><p>ON</p></td>
</tr>
<tr class="even">
<td align="center"><p>Configuration</p></td>
<td align="center"><p>ON based on configuration</p></td>
<td align="center"><p>ON based on configuration;<br />
Both LEDs OFF @ &quot;OUT＝OFF&quot;,</p></td>
<td align="center"><p>N/A</p></td>
</tr>
<tr class="odd">
<td align="center"><p>Failure</p></td>
<td align="center"><p>Both LEDs Fast FLASH</p></td>
<td align="center"><p>Fast FLASH</p></td>
</tr>
</tbody>
</table>

|                                                                                                 |
|-------------------------------------------------------------------------------------------------|
| **Note**：

-   When it is in Failure state, please open the Serial console to check the error information.  |


Usage
-----

### FTDI programmer

(Example of Arduino IDE)

1.  Connect XSP programmer to your target board, and plug XSP to your PC USB port;
2.  Please refer to <https://www.arduino.cc/en/Guide/Windows#toc4>

### FTDI Serial Debug

(Example of Arduino IDE)

1.  Connect XSP programmer to your target board, and plug XSP to your PC USB port;
2.  Open Ardino IDE -&gt; Tools -&gt; Port, select the right COM port;
3.  Open the Serial monitor, set the right baudrate.

### ISP@Arduino

![XSP Kit](image/DFR0360_ispadruino.png "wikilink")
![Hardware connection](image/DFR0360connection.jpg "wikilink")

1.  Connect XSP programmer to your target board, and plug XSP to your PC USB port;
2.  Open Ardino IDE -&gt; Tools -&gt; Board, Select the board type;
3.  Open Ardino IDE -&gt; Tools -&gt; Port, Select the right COM port;(Do not open the COM port after this step)
4.  Open Ardino IDE -&gt; Tools -&gt; Programmer, Select "AVR ISP"
5.  Open Ardino IDE -&gt; Tools -&gt; Burn Bootloader, click
6.  Done!

|                                                                                                                                                                                                                       |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Note**：

-   AVR ISP is using Virtual Serial Port, so please do not open the serial port in the other way, or it will lose control; You need to close the Serial monitor, and powered off and re-up electricity to the device.  |

### ISP@avrdude

You can use avrdude command to operate the target board, (-cstk500v1)

e.g. avrdude -p atmega328p -cstk500v1 -P/dev/tty.usbmodem14111 -b57600 -t


More
----

-   [XSP_top Schematic](https://github.com/Arduinolibrary/XSP-programmer/raw/master/xsp_top_sch.pdf)
-   [XSP_base Schematic](https://github.com/Arduinolibrary/XSP-programmer/raw/master/xsp_base_sch.pdf)
-   [XSP_Adapter Schematic](https://github.com/Arduinolibrary/XSP-programmer/raw/master/adaptor_sch.pdf)

![image:nextredirectltr.png](image/nextredirectltr.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1323&search=DFR0360&description=true#.VqdNbBWF6Uk) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)
