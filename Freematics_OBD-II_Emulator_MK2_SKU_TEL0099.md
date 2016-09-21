---
title: Freematics OBD-II Emulator MK2 SKU:TEL0099
permalink: /Freematics_OBD-II_Emulator_MK2_SKU:TEL0099/
---


Introduction
------------

Freematics OBD-II Emulator MK2 is world’s smallest OBD-II emulator with KWP2000, ISO9141 and CAN bus simulation. It provides an 16-pin female OBD-II port which is identical to that of a real car and responds to requests for standard OBD-II PIDs from plugged-in OBD-II compliant device. It emulates up to 6 active vehicle diagnostic trouble code (DTC) as if a real car has when encountering a component malfunction or fault. Request for VIN is also responded and the VIN can be altered.

The emulator connects to PC via USB cable and is operated via an easy-to-use software GUI. Secondary development is possible with serial TTL connector available for connection of interaction with Arduino or other embedded system with source of data (e.g. sensors).

Freematics OBD-II Emulator is practically useful and cost effective for OBD-II related application development on desk. Once extended with external data source, it can even be used to provide an OBD-II port for vehicles that don’t have a real one and thus existing OBD-II device/software can also work with the vehicle.

The emulator is controlled by [GUI software](http://freematics.com/pages/software/freematics-obd-emulator-gui/) via USB interface. The BLE enabled version provides additional wireless control by iOS device (iPad/iPhone) with our [Freematics Emulator App](https://itunes.apple.com/tt/app/freematics-emulator/id931166528).


Hardware Features
-----------------

-   Emulating standard 16-pin OBD-II port
-   Simulating vehicle data bus (CAN, KWP2000, ISO9141-2)
-   Responding to all OBD-II PIDs polls
-   Responding to DTC and VIN requests
-   Providing both power and emulated data for OBD-II compliant devices
-   Adjusting values of all OBD-II PIDs
-   Setting diagnostic trouble code (DTC)
-   Changing vehicle identification number (VIN)
-   Switching between supported protocols
-   USB and TTL serial controlling interfaces (controlled by PC or micro-controller/Arduino)
-   Firmware upgradable
-   Embedded BLE for wireless control via iOS App

:{|style="width:50%;background-color:\#78CDF8;color:\#000000;" |style="padding: 5px;"| **NOTE**: Following protocols are simulated: |}

-   CAN 500Kbps/11bit
-   CAN 250Kbps/11bit
-   CAN 500Kbps/29bit
-   CAN 250Kbps/29bit
-   ISO9141-2
-   KWP2000 Fast
-   KWP2000 5Kbps
-   J1850 (optional)


PinOut
------

![center](image/Freematics_OBD-II_Emulator_MK2_Socket.jpg "wikilink") The emulator has following interfaces on its enclosure:

-   16-pin female OBD-II port
-   DC 12V input
-   USB port
-   6-pin XH-2.54 socket (Tx/Rx/GND/3.3V/5V/12V)

:{|style="width:50%;background-color:\#78CDF8;color:\#000000;" |style="padding: 5px;"| **NOTE**: The 6-pin XH-2.54 socket provides an interface for serial TTL connection as well as DC power supply of 3 different voltages. A micro-controller board or Arduino can be connected with the emulator and act as the host controller. The source of data may come from rotary switches or real sensors attached to them. |}


Software GUI
------------

GUI software is provided for adjusting OBD-II PIDs, DTC and VIN through a Windows PC (MAC and Linux version soon). The software can be downloaded [here](http://freematics.com/pages/software/freematics-obd-emulator-gui/). Please extract the downloaded compressed file and run FreematicsEmulator.exe to launch the GUI.

image:obdemugui_common.png image:obdemugui_engine.png

New features are added and new versions are released on monthly basis to extend and maximize the capacity of the emulator hardware.


iOS App
-------

The emulator can be controlled and configured through BLE (Bluetooth Low Energy) by Freematics Emulator App available in App Store.

image:TEL0099_T_6.png|1 image:OBD_IMG_0002.png|2 image:TEL0099_T_8.png|3


Getting Started
---------------

To start using the emulator, following these steps:

1. Connect DC 12V power adapter to the emulator

![center](image/TEL0099_T_1.JPG "wikilink")

The emulator requires DC 12V power supply. Any DC 12V (minimum 1A) power adapter with 5.5/2.1mm connector can be used. The DC input socket is located beside the USB port.

2. Plug in USB cable and connect to PC

![center](image/TEL0099_T_2.JPG "wikilink")

Driver is automatically installed on Windows 7/8. For Windows XP, please download the driver from [here](http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx).

3. Open Freematics OBD-II Emulator GUI software and connect with the emulator

![center](image/TEL0099_T_3.JPG "wikilink")

Plug in the emulator and run FreematicsEmulator.exe to launch the GUI software. Click Connect button and the software will attempt to connect with the emulator. Once connected, the Connect button will turn into Disconnect.

4. Plug in your OBD-II device (with OBD-II male connector) into emulator’s OBD-II female port

![center](image/TEL0099_T_4.JPG "wikilink")

Your OBD-II device should then work as if plugged in the OBD-II port of a real car. You can use the GUI to change the value of OBD-II PIDs, set diagnostic trouble code (DTC) and VIN.

To start using the emulator (with BLE option) with [Freematics Emulator App](https://itunes.apple.com/tt/app/freematics-emulator/id931166528), following these steps:

1. Connect DC 12V power adapter to the emulator

![center](image/TEL0099_T_1.JPG "wikilink")

The emulator requires DC 12V power supply. The DC input socket is located beside the USB port.

2. Install Freematics Emulator App

![center](image/TEL0099_T_6.png "wikilink")

Search “Freematics Emulator” from App Store and install it on your iPad. Yes it’s free.

3. Search and connect the emulator

![center](image/TEL0099_T_7.png "wikilink")

Click the search icon on top-right and the App will search for nearby Freematics OBD-II Emulator through BLE. The found emulators will be listed. Tap on one (or the only one) to connect.

4. Plug in your OBD-II device

![center](image/TEL0099_T_8.png "wikilink")

Once connected, you will be able to use your iPad’s touch screen to adjust the value of PIDs and configure the emulator. The custom tab allows you to add any supported OBD-II PIDs to the screen as a knob. This is done by tapping the top-left icon and choose the PIDs from the list.


Serial Control Interface
------------------------

The communication between the emulator and the host device (PC or any other devices) is done by AT command-set. The GUI is also implemented on the command-set. So if you want to develop your own GUI or host device, it's not difficult at all. For more information about the command-set, please see [here](http://freematics.com/pages/products/freematics-obd-emulator-mk2/#commandset).


More
----

-   [Freematics Emulator GUI Software](http://freematics.com/pages/software/freematics-obd-emulator-gui/)
-   [Freematics Emulator iOS App](https://itunes.apple.com/tt/app/freematics-emulator/id931166528)
-   [OBD-II PID Codes & Descriptions](http://en.wikipedia.org/wiki/OBD-II_PIDs#Mode_01)
-   [OBD-II Diagnostic Trouble Codes](http://www.obd-codes.com/trouble_codes/)

:![image:shopping_car.png](image/shopping_car.png "wikilink") BUY from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1345&search=TEL0099&description=true#.VqdNHxWF6Uk) or [**DFRobot Distributor** List](http://www.dfrobot.com/index.php?route=information/distributorslogo)