---
title: Bluno M3 SKU:DFR0329
permalink: /Bluno_M3_SKU:DFR0329/
---

![Bluno M3](image/DFR0329_Bluno_M3.JPG "wikilink")

Overview
--------

The ARM processor is famous for its efficient processing performance, but one of the downsides to this is that its developing environment is also quite complicated. Bluno M3, a new product designed by DFRobot, changes this. The rewritten underlying protocol and development environment have been rewritten to accommodate for Arduino language usage, giving it full Arduino compatibility. Bluno M3 has 512K flash memory and 64K SRAM, and the integrated Bluetooth 4.0 (BLE) supports Bluetooth wireless control or Bluetooth wireless programming. This board is suitable for robotic control or IOT applications and has a good balance between Arduino and ARM processing.

Specification
-------------

-   Microcontroller: STM32 F103RET6
-   Clock Speed: 72MHz
-   Bluetooth chip: TI CC2540 (Bluetooth 4.0)
-   Communication Range: 30m
-   Operating Voltage: 3.3V
-   DC Supply: USB Powered or External 7V~12V DC
-   Digital I/O Pins: 39
-   Analog Input Pins: 11 (Multiplexing Pins)
-   External Interrupt: 39 (D0~D38)
-   I2C/IWC: 30 (Default SDA), 29 (Default SCL)
-   SRAM: 64K
-   Flash: 512K (Customizable Flash assignment, refer to Flash chapter）
    -   Default User Code repository: 492K
    -   Default User Data repository: 20K
-   SPI: SPI,SPI1
    -   SPI 12(MISO), 11(MOSI), 13(SCK)
    -   SPI1 33(MISO), 34(MOSI), 32(SCK)
-   Serial Port: 5 (Serial1/Serial2/Serial3/Serial4/Serial5)
    -   Serial1 0 (Rx1) & 1(Tx1)
    -   Serial2 22(Rx2) & 21(Tx2)
    -   Serial3 30(Rx3) & 29(Tx3)
    -   Serial4 8(Rx4) & 9(Tx4)
    -   Serial5 54(Rx5) & 53(Tx5)
-   Dimensions: 68mm x 31mm

:{|style="background-color:\#F2DEDE; color:\#B84442; padding:10px;" |-style="vertical-align:top;" |![center](image/warning_yellow.png "wikilink") |style="float:left; margin-left: 10px;"|

The STM32 is a 3.3V processor. Do NOT use any 5V sensor/module with it in case of burning it!

|}

Board Overview
--------------

![Blune M3](image/DFR0329_Pin_Definition.png "wikilink")

-   M3 Hardware UART1 connects to RX1/TX1 and Bluetooth communications port
-   SCL/SDA is a default internal IIC interface, compatible with Arduino IIC use-pattern
-   "~": PWM: pins with this mark can output a PWM signal (refer to PWM chapter for more information)
-   "Ax": Analog input pins (note: some analog pins and digital pins are using the same GPIO)
-   "SWD": STM32 debug port
-   For pin definitions and functions refer to the **MORE** section: [Bluno M3 Reference manual —— GPIO](http://www.dfrobot.com/wiki/index.php?title=Bluno_M3_Reference_Manual#GPIO)

Bluno M3 Features
-----------------

### Differences between Bluno M3 and Arduino

**1. Overview**
The Bluno M3 is different to previous Bluno boards as it is based on a 32bit ARM Cortex-M3 core architecture. A regular Arduino is based on an 8bit AVR core. Due to these differences, machine commands are also different. Arduino IDE uses avr-gcc, whilst Bluno M3 uses arm-none-eabi-gcc.

**2. Hardware Ports**
\*ADC: Pins marked with "Ax" (e.g. A0, A6, A10) can be used as Analog input ports
\*Uart: 5 Serial Ports in all (Serial1/Serial2/Serial3/Serial4/Serial5). Bluetooth and RX1/TX1 use Serial1
\*SWD: STM32 debug port, you can use debug hardware based on STM32 on these pins
\*GPIO: All pins can be used as digital I/O, including analog pins

**3. Language and Library Software Differences**
\*ADC: Bluno M3 provides two kinds of ADC mode: one is compatible with Arduino, the other is Bluno M3's unique way: adcMode() and adcRead(), which makes it more powerful. Refer to Bluno M3 [Bluno M3 Reference manual —— ADC](http://www.dfrobot.com/wiki/index.php?title=Bluno_M3_Reference_Manual#ADC) ADC Application.
\*PWM: Bluno M3 provides two kinds of PWM mode, one is compatible with Arduino, the other is Bluno M3's unique way: pwmMode() and pwmWrite(),which makes it more powerful. Please refer to Bluno M3 [Bluno M3 Reference manual —— PWM](http://www.dfrobot.com/wiki/index.php?title=Bluno_M3_Reference_Manual#PWM) PWM Application.
\*UART: There are 5 UARTs on the board. UART1 is corresponds to the Board RX1 and TX1, and it is also connected with the Bluetooth communicating port.

**4. Bluno M3 Reference**
This section introduces basic information, methods of application, function interfaces and uses. e.g. GPIO, PWM, UART, SPI, I2C, etc. For the further information, please check <u><big><big>[Bluno M3 Reference Manual](Bluno_M3_Reference_Manual "wikilink"$5)</big></big></u>

QuickStart
----------

In this section, we will guide you how to use Bluno M3 step by step.

![](image/DFR0329_Bluno_M3_SVG.png "wikilink")

|                                            |
|--------------------------------------------|
| ### Setup Software Development Environment |

**1. Download IDE and Bluno M3 Driver**

Download Bluno M3 Arduino IDE —— \[<https://onedrive.live.com/redir?resid=7B63697962CC93EA!133&authkey>=!AEO3Nnxvjvxcmtk&ithint=folder%2cpdf Arduino IDE 1.5.5 (M3 Version) from OneDrive\]

:{|style="width:100%;background-color:\#78CDF8;color:\#000103;" |style="padding: 5px;"| This is a custom version based on Arduino IDE 1.5.5 where we have redefined the interface functions. Please note that because of this, other versions are not compatible with Bluno M3. |}

**2. Install Software**

-   Download Arduino IDE (Bluno M3 version) and extract the files to your computer.
-   Configure **Environment Variables**

1. Open Control Panel &gt; System and Security &gt; System &gt; Advanced System Settings &gt; Environment Variables
2. Select **PATH**, and click **Edit...** button

![](image/DFR0329_Environment_Variables1.png "wikilink")

3. Copy the Arduino IDE 1.5.5 (Bluno M3 Version) directory path you downloaded before in to PATH. For example: **C:\\Arduino\\hardware\\tools\\avr\\utils\\bin**. Click **OK**.

Note: If there are a lot of directories in **PATH**, you can use "**;**"(semicolon) to split them.

![](image/DFR0329_Environment_Variables2.png "wikilink")

|                             |
|-----------------------------|
| ### Install Bluno M3 Driver |

1. Connect Bluno M3 to your PC's USB port, open **Hardware Devices** and select the **Driver** folder.
Note: The **Driver** folder is located in your Arduino IDE 1.5.5 (Bluno M3 version) hardware drivers folder.
e.g. **C:\\Arduino\\hardware\\drivers** ![](image/DFR0329_Bluno_M3_driver.png "wikilink")

|                  |
|------------------|
| ### Blink an LED |

` 1) Open Arduino IDE 1.5.5 (Bluno M3 Version)`
` 2) Select "Bluno M3" and COM port`

![](image/DFR0329_Bluno_M3_blink.png "wikilink")

` 3) Click "Files" > "Examples" > "0.1 Basic" > "Blink" to open the sample code "Blink".`
` 4) Click "Upload" to upload the sketch to the device.`

![](image/DFR0329_Bluno_M3_blink2.png "wikilink")

You should see the on-board LED flashing on and off every second.

### Wireless Programming

Bluno M3 is a derivative of the Bluno microcontroller, as a result it inherits wireless programming and wireless communication functions. You can refer to the Bluno wiki page for Bluetooth configuration and the AT commend set.
[Bluno Wiki Page](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267)

Some recommendations:
{|style="width:40%; " |- style="background-color:\#78CDF8; height:40px; " |**Port**||**Bluno M3**

|- style="vertical-align:top;" |

-   PC&lt;——&gt;Bluno M3
-   Bluno&lt;——&gt;Bluno M3
-   Arduino&lt;——&gt;Bluno M3

|

-   USB BLE Link &lt;——&gt;Bluno M3
-   Direct-connect &lt;——&gt;Bluno M3
-   BLE Link &lt;——&gt;Bluno M3

|}

**Just configure one PERIPHERAL, the another CENTRAL. They will automatically connect.**

FAQ
---

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Clike [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

|                                                          |
|----------------------------------------------------------|
| '''Q2. '''Can I use Bluno M3 on a MAC or Linux platform? |


**A.** Currently we have only developed a Windows version - it doesn't support MAC OS and Linux.--[Intern](User_Intern "wikilink") ([talk](User_talk_Intern "wikilink")) 12:23, 16 May 2016 (CST)

|                                                    |
|----------------------------------------------------|
| **Q3.** I can't install the driver on Windows 8/10 |


**A.** Please try to disable the digital signature. [How to disable Driver Signature?](http://www.dfrobot.com/forum/viewtopic.php?f=18&t=1540&p=8709#p8709)

|                                                                                                                                                                                                                                                                                                                                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| '''Q4. '''Would this microcontroller connect to SPI devices whose operation voltage is 5V using ICSP? e.g. [Pixy](http://www.dfrobot.com/index.php?route=product/product&product_id=1274&search=pixy&description=true) I noticed on your wiki for the Bluno M3 that you mention not to use any 5 V sensors, so I assume this will be incompatible. But, there is also mention of the 5 V ICSP Arduino compatible header. |


'''A. '''Yes, it is the only way to use SPI devices (5V, operation voltage) through ICSP header.

|                                                                                         |
|-----------------------------------------------------------------------------------------|
| '''Q5. '''Would Arduino libraries in general work OK or are there compatibility issues? |


'''A. '''Sorry if you use Arduino library related with IIC or SPI interface, then most of the libraries can not be used for Bluno M3, you have rewrite it. But other libraries can work with our customized **Arduino 1.5.5**.

|                                                       |
|-------------------------------------------------------|
| '''Q6. '''How to use CC debugger to flash the CC2540? |


'''A. '''Please read [How to flash a new CC2540 chip with DFRobot BLE service?](How_to_flash_a_new_CC2540_chip_with_DFRobot_BLE_service? "wikilink"$5)

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any question/advice/cool idea to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

[Bluno M3 Reference Manual](Bluno_M3_Reference_Manual "wikilink"$5)
\[<https://onedrive.live.com/redir?resid=7B63697962CC93EA!133&authkey>=!AEO3Nnxvjvxcmtk&ithint=folder%2cpdf Bluno M3 Resource\] (OneDriver)

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Shopping from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1369&search=DFR0329&description=true#.VsK2IvmF6Uk) or [**DFRobot Distributor**.](http://www.dfrobot.com/index.php?route=information/distributorslogo)

