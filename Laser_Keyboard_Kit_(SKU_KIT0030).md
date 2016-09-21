
Instruction
-----------

![right](image/laser_keyboard.jpg "wikilink") the laser projection keyboard kit is based on the open-source laser keyboard project designed by robopeak team. after a few quick and simple assembly and calibration process, your laser projection keyboard is ready to work! the laser keyboard works just like a standard keyboard on your pc/mac with the help of the related signal processing software designed by robopeak. the signal processing software also supports turning your laser keyboard kit into a multi-touch pad. as an open-source project, you can freely make any changes/improvement to the current design and go through the implementation detail of the kit.

### 1) Working Mechanism

The Laser Projection Keyboard kit contains the following 3 major key parts: an infrared light camera, a keyboard pattern projector and a linear laser. ![center](image/laser1.png "wikilink") the keyboard pattern projector displays a virtual keyboard pattern on a flat surface, such as a desktop surface. when a user touches virtual keys using his/her fingers, the top of fingers will be illuminated by the lighting plane created by the linear laser. since the infrared light is used, the user won’t notice his/her fingers are illuminated. ![detect the position of the fingers using triangulation](image/laser2.png "wikilink") the infrared light camera captures the images of the illuminated fingers, and sends the images to the signal processing software. the position of the illuminated fingers is detected and localized by the software, and it will be transformed to the related key input events. ![mapping the desktop based finger position p(x,y) to the keyboard layout based coordination and generating key events](image/laser3.jpg "wikilink")

Specification
-------------

![right](image/laser4.jpg "wikilink")

-   Side Frame x2
-   Front Panel x1
-   Camera Dock x2
-   Bottom Base x1
-   Pattern Projector Dock x1
-   Linear Laser Locker x1
-   Nylon column x2
-   Infrared Light Camera x1
-   Keyboard Pattern Projector x1
-   Linear Laser x1
-   Power & Sockets PCB x1
-   Camera Signal Cable x1
-   Screw Cap x8
-   Self-tapping Screw x2
-   Screw pad x4
-   5mm Screw x4
-   10mm Screwx4
-   12mm Screw x7
-   16mm Screw x6

Your laser projection keyboard kit needs to be assembled before you can use it. This manual will provide you the instructions to assemble the RoboPeak laser project keyboard kit quickly and easily.

For more assembly details, please refer to[LaserProjectionKeyboardKit-Assembly](http://www.dfrobot.com/index.php)

Quick Manual
------------

Note：You need to assemble and calibrate the kit first to make the kit work.

### 1)Basic calibration process

![image:nextredirectltr.pngPower](image/nextredirectltr.png "wikilink")-on check：connect the assembled kit with your computer using a usb cable. you should see the keyboard pattern projected on your desktop: ![center](image/laser5.png "wikilink") ![image:nextredirectltr.pngconnect](image/nextredirectltr.png "wikilink") with the software(driver)

-   The kit requires the related signal processing software designed by RoboPeak to work. Please run this software.
-   The software supports both Windows and MacOS：

[software for Windows](http://www.dfrobot.com/index.phpDownload) [software for Mac](http://www.dfrobot.com/index.phpDownload)

-   After the software launched, select the camera named: Vimicro USB Camera(Altair)
-   If everything works well, you should see the following window：

![center](image/laser6.png "wikilink") do not close this window. you will need its help in the following calibration process.

![image:nextredirectltr.pngTuning](image/nextredirectltr.png "wikilink") the parts(optional)： you may need to tune the following parts： – the direction and heading of the linear laser – the focus of the ir camera ![center](image/laser7.jpg "wikilink")

-   Prepare a square box with white color and place it in front of the laser keyboard.
-   Check the image displayed on the software window and adjust the laser head.

![center](image/laser12.jpg "wikilink")

-   Adjust the camera lens and check the image software window to set the correct focus.

![center](image/laser9.jpg "wikilink") ![image:nextredirectltr.pngkeyboard](image/nextredirectltr.png "wikilink") Calibration:

-   Follow the tips displayed on the software window:

– Place your finger to the place which is indicated by the flashing “key” on the software window – Click the related light blob on the window. – Repeat the above steps until the calibration is done. ![center](image/laser11.jpg "wikilink")

-   Your laser projection keyboard should work like a normal keyboard after you finished the previous steps in most cases.
-   If you feel something wrong, please refer to the more detailed [Calibration and Use manual](http://www.dfrobot.com/index.php) for help.

![center](image/laser10.jpg "wikilink")

Go Shopping
-----------

[LaserProjectionKeyboardKit V1.0](http://www.dfrobot.com/index.php)

Category Section
----------------

[category: Product Manual](/category:_Product_Manual "wikilink") [category: KIT Series](/category:_KIT_Series "wikilink") [category: Modules](/category:_Modules "wikilink") [category: Source](/category:_Source "wikilink") [category: Diagram](/category:_Diagram "wikilink") [category: DFRobot](/category:_DFRobot "wikilink")