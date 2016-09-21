---
title: How to Use a Three-Axis Accelerometer for Tilt Sensing
permalink: /How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing/
---


Introduction
------------

How to describe the tilt using data from an accelerometer? We have many products about Accelerometer like ADXL345, BMA220, 10-Axis Accelerometer etc., they could offer the raw data, but how to deal with it?

This page will talk about some basic notes for these sensors and two methods, which are [Yaw-Pitch-Roll](https://www.dfrobot.com/wiki/index.php?title=How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing#Yaw-Pitch-Roll) and [Tilt Angle](https://www.dfrobot.com/wiki/index.php?title=How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing#Tilt_Angle) respectively, for tilt calculation.

Basic knowledge
------------
 1. Accelerometer sensors measure the difference between any linear acceleration in the accelerometer’s reference frame and the earth's gravitational field vector.
2. In the absence of linear acceleration, the accelerometer output is a measurement of the rotated gravitational field vector and can be used to determine the accelerometer pitch and roll orientation angles.
3. The orientation angles are dependent on the order in which the rotations are applied. The most common order is the aerospace sequence of yaw then pitch and finally a roll rotation.
4. Accelerometer sensors are insensitive to rotation about the earth's gravitational field vector. The equations for the roll and pitch angles therefore have mathematical instabilities when rotation axes happen to become aligned with gravity　and point upwards or downwards. A workaround is 　presented to prevent this instability occurring.
5. Simple vector algebra expressions are derived for computing the tilt of the accelerometer from vertical or the rotation angle between any two accelerometer readings.
6. The most common application of accelerometers in consumer electronics is switching between portrait or landscape display modes. An algorithm is presented for controlling a tablet PC’s display orientation.

==Yaw-Pitch-Roll== Let's take a look at what's the Yaw-Pitch-Roll(ψ-θ-φ). ![ Description of roll-pitch-yaw](image/Yaw-Pitch-Roll.png "wikilink")
There are totally six suquences for any physical rotation:

1.  R-xyz
2.  R-yxz
3.  R-zxy
4.  R-zyx
5.  R-xzy
6.  R-yzx

Different rotation suquence may result in the same posture, or saying that the same posture have different pitch and roll, that is why we have to define a default sequence: **Yaw-Pitch-Roll(ψ-θ-φ).**

image:roll.gif|X - Roll - φ image:picth.gif|Y - Pitch - θ image:yaw.gif|Z - Yaw - ψ

And the estimation of R-xyz is (From [Freescale](http://www.freescale.com/files/sensors/doc/app_note/AN3461.pdf)): ![300px](image/Yaw-Pitch-Roll_estimationSe.png "wikilink")

Tilt Angle
------------
 We have already studied the Yaw-Pitch-Roll angle, they could tell how to rotate an object by its X - Y axis to a specified posture. Actually, there is another method to expree the exact spatial position, that is Tilt angle showing in the picture below. How to understand the relationship between them? You may came to think the Cartesian coordinates and Polar coordinates, that's it.

![600px](image/Tilt_angle.png "wikilink")

And the estimation of the angles is (From [Bosch Sensortec](http://www.dfrobot.com/image/data/SEN0168/BMA220%20datasheet.pdf)):

`        acc_x = 1g * sinθ * cosφ `
`         acc_y = - 1g * sinθ * sinφ `
`         acc_z = 1g * cosθ `
`       → acc_y/acc_x = - tanφ`

Sample Sketch
------------
 This is a part of **Roll-Pitch** calculation sketch for **DFRobot ADXL345**. You could add this sub-function to your 3-axis Accelerometer sketch.

``` cpp
int x, y, z;                        //three axis acceleration data
double roll = 0.00, pitch = 0.00;       //Roll & Pitch are the angles which rotate by the axis X and y

void RP_calculate(){
  double x_Buff = float(x);
  double y_Buff = float(y);
  double z_Buff = float(z);
  roll = atan2(y_Buff , z_Buff) * 57.3;
  pitch = atan2((- x_Buff) , sqrt(y_Buff * y_Buff + z_Buff * z_Buff)) * 57.3;
}
```

Click links below to visit ADXL345 wiki page.
[English version](https://www.dfrobot.com/wiki/index.php?title=Triple_Axis_Accelerometer_Breakout_-_ADXL345_(SKU:SEN0032)) / [中文版](http://wiki.dfrobot.com.cn/index.php/(SKU:SEN0032)ADXL345_%E4%B8%89%E8%BD%B4%E5%8A%A0%E9%80%9F%E5%BA%A6%E8%A7%92%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)

More
------------


[BMA 220 DataSheet](http://www.dfrobot.com/image/data/SEN0168/BMA220%20datasheet.pdf)
[Tilt Sensing Using a Three-Axis Accelerometer](http://www.freescale.com/files/sensors/doc/app_note/AN3461.pdf)
[Arduino IMU: Pitch & Roll from an Accelerometer](http://theccontinuum.com/2012/09/24/arduino-imu-pitch-roll-from-accelerometer/)

