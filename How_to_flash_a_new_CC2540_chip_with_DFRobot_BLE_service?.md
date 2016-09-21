---
title: How to flash a new CC2540 chip with DFRobot BLE service?
permalink: /How_to_flash_a_new_CC2540_chip_with_DFRobot_BLE_service?/
---

![Flash DFRobot BLE device by CC Debugger(TI)](image/DFRobot_BLE.png "wikilink")

Introduction
------------

You will learn how to active a new CC2540 chip through this wiki. This is quite useful for users who use DFRobot BLE products but get the bootloader lost unexpectedly，i.e. You cannot find the device on your computer when you connected them by a USB cable. Or if you want to make a Bluno all by yourself, this can be a really helpful part in the whole process. And we use DFRobot Bluno Mega2560 as an example in this usage, other products could be flashed in the same method.

:{|style="background-color:\#F2DEDE; color:\#B84442; padding:10px;" |-style="vertical-align:top;" |![center](image/warning_yellow.png "wikilink") |style="float:left; margin-left: 10px;"|

**This can NOT be used for commercial purpose!** If you are interested in our products or want to customize it, please contact us.

|}

Requirements
------------

-   **Hardware**
    -   [CC Debugger](http://www.ti.com/tool/cc-debugger) x1 [More about this device, by TI®](http://www.ti.com/lit/ug/swru197h/swru197h.pdf)
    -   [DFRobot BLE card](http://www.dfrobot.com/index.php?route=product/search&search=BLUNO&category_id=48&description=true) which lost bootloader x1 ([Bluno Mega2560](http://www.dfrobot.com/index.php?route=product/product&product_id=1175&search=BLUNO&description=true&category_id=48) here as an example)
    -   [Micro USB Cable](http://www.dfrobot.com/index.php?route=product/product&product_id=134&search=usb+cable&description=true) x1
    -   [Mini USB cable](http://www.dfrobot.com/index.php?route=product/product&product_id=215&search=usb+cable&description=true) x1
    -   Some wires

<!-- -->

-   **Software**
    -   [SmartRF Flash Programmer, clike to visit download page, need registration](http://www.ti.com/tool/flash-programmer), [More info about this programmer, by TI®](http://www.ti.com/lit/ug/swru069g/swru069g.pdf)
    -   [DFRobot blunoFWDownloader for **Windows**](http://www.dfrobot.com/image/data/DFR0267/Bluno%20Firmware%20Downloader/BlunoFWDownloaderV1.0%20windows.zip), just for Windows8/10, if you use XP,Win7, you might have to visit [Bluno firmware update](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Update_BLE_Firmware_on_Bluno.EF.BC.88AT.2BVERSION_to_check_the_version.EF.BC.89) to do the **Flash Firmware**
    -   [DFRobot blunoFWDownloader for **MAC**](http://www.dfrobot.com/image/data/DFR0267/Bluno%20Firmware%20Downloader/blunoFWDownloader%20mac%20v1.0.zip)
    -   [**DF Serial Debugger** by Lisper](https://github.com/leffhub/DFRobotSIM808_Leonardo_mainboard/raw/master/Software/DF%20Serial%20Debugger.exe)

<!-- -->

-   **Needed Files**
    -   [BootloarderV2.0, i.e. SBL_BootloarderV2.0.hex](https://github.com/leffhub/UpdateBLEfirmware/raw/master/SBL_BootloarderV2.0.zip)
    -   [BLE_firmware_V1.9 or higher version](https://github.com/DFRobot/BLE_firmware_V1.9)

Steps
-----

![Make sure the driver installed](image/DFRobot_BLE_debugger_driver_ok.png "wikilink")

|                                                                                                                                                                                                                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|
 **NOTE**:

 -   If you need to flash a new CC2540 chip, you have to solder it on DFRobot BLE card correctly. Make sure there is no false welding!
 -   Here we skimmed some steps of installing softwares or the drivers for **CC Debugger**, please read related documents about how. [CC Debugger usage, by TI®](http://www.ti.com/lit/ug/swru197h/swru197h.pdf)  |

There are basically 3 parts to finish the activation, that is **1. Flash Bootloader** -&gt; **2. Flash Firmware** -&gt; **3. Decryption Firmware**.

##  Flash Bootloader 


**Step 1. Wiring**

------------------------------------------------------------------------

![Download interface pin definition of Bluno Mega2560](image/DFRobot_BLE_Pin_definition_2560.png "wikilink") ![Connect Bluno Mega2560 with CC Debugger](image/DFRobot_BLE_connection_MAGE2560_CC.png "wikilink") **Please look up the schematic of the BLE card you have**, and find the **Download interface pin definition** in it. Here, the picture in right is Bluno Mega2560's. (BLE micro & Bluno Nano 's CC2540 download interface are different, Bluno's is the same)

Then Connect Bluno Mega2560 with CC Debugger according to this picture. i.e.

-   GND-GND
-   Vdd-Vdd
-   DC-DC
-   DD-DD
-   Reset-Reset


[600px|thumb|center|*You can access to ![CC Debugger usage, by TI®](http://www.ti.com/lit/ug/swru197h/swru197h.pdf) for more details, here we perform it according to the Page.9, i.e. **6.2.1 Minimum Connection for Debugging**.*](image/DFRobot_BLE_how_to_connect_ccD_with_ble.png "wikilink")

'''Step 2. Detect Chip CC2540 '''

------------------------------------------------------------------------

![Power for both devices](image/DFRobot_BLE_power1.jpg "wikilink") ![Press Button Reset to detect the CC2540 chip](image/DFRobot_BLE_power2_reset.jpg "wikilink")

Supply power for CC Debugger **and Bluno Mega2560** at the same time, then Press the button **Reset** on CC Debugger, the LED would turn from red to yellow if you have wired them correctly.

And then, open the **Flash Programmer**, it will recognize the target chip CC2540. If not, check above to see if you have overlooked anything.


![600px](image/DFRobot_BLE_prog_cc_set_and_go.png "wikilink")

'''Step 3. Setting and Flash '''

------------------------------------------------------------------------

![](image/DFRobot_BLE_flash_regul_blm.png "wikilink")

Setting the panel according to the picture below, and select the file **SBL_BootloarderV2.0.hex**, then click **Perform Action**. It will be done in a few seconds and the two LEDs on Bluno Mega2560, that is LINK&PAIR, start to flash regularly. Then go to next part.


![600px](image/DFRobot_BLE_prog_detect_cc.png "wikilink")

### Flash Firmware

Open **blunoFWDownloader** and select suitable firmware for your card, here is **SBL_Blemega2560V1.9.bin** for Bluno Mega2560, and click the downward arrow to perform the action. After about half a minute, it will be done. You can also visit [Update BLE Firmware on Bluno](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Update_BLE_Firmware_on_Bluno.EF.BC.88AT.2BVERSION_to_check_the_version.EF.BC.89) for more details.


![image:DFRobot BLE fwd set2 .png ](image/DFRobot_BLE_fwd_set2.png "wikilink")

<!-- -->


![image:DFRobot BLE fwd done2.png ](image/DFRobot_BLE_fwd_done2.png "wikilink")

### Decrypt Firmware

The device could be uploaded skecth, but the BLE will fail to find the device on your phone.

1.  Enter AT mode, [how to?](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Configure_the_BLE_through_AT_command)
2.  Query the **MAC address** using **AT+MAC=?**
3.  Send the Mac address to us by email: <u>techsupport@dfrobot.com</u> And you will receive a KEY. e.g. AT+SN=d16f707123241f4dd2. **Note:** <u>It might take 1-2 workdays.</u>
4.  Send AT command **AT+SN=d16f707123241f4dd2** to decrypt the firmware.
5.  Send AT command **AT+EXIT** to save the setting and unplug the power supply to Bluno Mega2560.
6.  Re-supply power for Bluno Mega2560, and check if the decryption was successful using **AT+SN=?**, ON is Ok while OFF failed.


![image:DFRobot BLE Decryption.png](image/DFRobot_BLE_Decryption.png "wikilink")

### Use BLE feature freely

After the steps above, you've fixed your defective card. To check if it works, you may:

1.  Plug it to your PC to see if you can upload any sketch by Arduino IDE
2.  Follow this wiki to make sure the BLE service is available now. [Bluno Basic Demo](http://www.dfrobot.com/wiki/index.php/Bluno_SKU:DFR0267#Bluno_Basic_Demo)

FAQ
---

No question about this product yet. Any question or suggestion is appreciated to post on DFRobot forum.

|                                                                        |
|------------------------------------------------------------------------|
| '''Q1. '''Some general Arduino Problems/ FAQ/ Tips, very good to know. |


'''A. '''Clike [the topic link](http://www.dfrobot.com/forum/viewtopic.php?f=8&t=1869&p=8624#p8624) on DFRobot Forum.

{|style="background-color:\#FCF8E3;color:\#8A6D3B;000;" |style="padding: 10px;"| For any questions/advice/cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/). |}

More
----

![link=<http://www.dfrobot.com/>](image/DFshopping_car1.png "wikilink") Get BLE products from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=common/store_home) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

