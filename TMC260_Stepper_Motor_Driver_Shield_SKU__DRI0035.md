---
title: TMC260 Stepper Motor Driver Shield SKU: DRI0035
permalink: /TMC260_Stepper_Motor_Driver_Shield_SKU:_DRI0035/
---

<table>
<tbody>
<tr class="odd">
<td><p><a href="/image:TMC260_Stepper_Motor_Driver_Shield.jpg" title="wikilink">thumb|350px|right|TMC260 Stepper Motor Driver Shield SKU:DRI0035</a></p>
<h2 id="introduction">Introduction</h2>
<p>Do you want to do some projects with stepper motors? A pair of automatic curtains? An XY Plotter? A 3D printer? Generally, it's not been easy to find a powerful stepper motor driver for Arduino, but now this has changed! DFRobot presents the TMC260 Stepper Motor Driver Shield. This shield allows your Arduino to easily drive stepper motors (up to 2A per motor coil, 40V max).<br />
</p>
<h2 id="specification">Specification</h2>
<table>
<tbody>
<tr class="odd">
<td><p><strong>Basic Features</strong></p></td>
<td><p><strong>Key Features</strong></p></td>
</tr>
<tr class="even">
<td><ul>
<li>Compatible with two-phase stepper motors</li>
<li>Compatible with Arduino</li>
<li>Up to 2A motor current drive capability</li>
<li>Up to 40V DC</li>
<li>Simplified communication with standard SPI™ and STEP/DIR interfaces</li>
<li>Up to 256 microsteps per full step</li>
</ul></td>
<td><ul>
<li>StallGuard2™: high precision sensorless motor load detection</li>
<li>CoolStep™ load dependent current control for energy saving up to 75%</li>
<li>microPlyer™ : Microstep interpolator for increased smoothness of microstepping over a STEP/DIR interface</li>
<li>SpreadCycle™ High-precision chopper algorithm available as an alternative to the traditional constant off-time algorithm</li>
<li>Protection &amp; Diagnostics: overcurrent, short to GND,overtemperature &amp; undervoltage</li>
<li>Low Power Dissipation, low RDSON and synchronous rectification</li>
</ul></td>
</tr>
</tbody>
</table>
<p><br />
</p>
<h2 id="board-overview">Board Overview</h2>
<p><br />
{| style=&quot;width:100%&quot; ! style=&quot;width: 40%;&quot; | ! style=&quot;width: 60%;&quot; | |-style=&quot;vertical-align:top;&quot; | style=&quot;padding: 5px;&quot;|<a href="/image:DRI0035_Diaga.png" title="wikilink">700px|left|connect diagram</a> | style=&quot;padding: 10px;&quot;|</p>
<table>
<tbody>
<tr class="odd">
<td><p><strong>NOTE</strong>: We have already lead out some necessary pins on the chip and use mini jumpers to avoid a jumble of cables.</p></td>
</tr>
</tbody>
</table>
<p><br />
<br />
<br />
{|style=&quot;width:90%; height:240px; &quot; |-style=&quot;background-color:#78CDF8; height:40px; &quot; |<strong>Label</strong>||<strong>Name</strong>||<strong>Description</strong> |- | DIR(D4)/1 || DIR || Connect with D4 pin directly |- style=&quot;background-color:#E2F1F9; &quot; | STEP(D5)/2 || STEP || Connect D5 pin directly with a jumper |- | 3 || EN || Enable |- style=&quot;background-color:#E2F1F9;&quot; | 4 || SG || Status value output of motor load detection |- | CS(D9-D6)/5 || CS || Chip Select. You can choose D6, D7, D8 or D9 to be the CS pin in SPI mode |- style=&quot;background-color:#E2F1F9;&quot; | SPI || ICSP || Serial peripheral interface |- style=&quot;background-color:#E2F1F9;&quot; |- | Power Supply || VIN || Voltage in. Voltage range 7~40V DC, 2A max |} |}<br />
<br />
<br />
</p>
<h3 id="tmc260-control-mode-selection">TMC260 Control Mode Selection</h3>
<ul>
<li><strong>SPI mode:</strong> SDOFF bit is set, the STEP/DIR interface is disabled, and DRVCTRL is the interface for specifying the currents through each coil.<br />
</li>
<li><strong>STEP/DIR mode:</strong>SDOFF bit is clear, the STEP/DIR interface is enabled, and DRVCTRL is a configuration register for the STEP/DIR interface.<br />
<br />
</li>
</ul>
<h2 id="tutorial">Tutorial</h2>
<table>
<tbody>
<tr class="odd">
<td><h3 id="requirements-1">Requirements</h3></td>
</tr>
</tbody>
</table>
<ul>
<li><strong>Hardware</strong>
<ul>
<li>Arduino UNO (or similar) x1</li>
<li>TMC260 Stepper Motor Driver Shield x1</li>
<li><a href="http://www.dfrobot.com/index.php?route=product/product&amp;product_id=785&amp;search=stepper&amp;description=true&amp;category_id=48#.Vjsp0ubmXr0">Hybrid Stepper Motor for 3D Printer (3.5kg)</a> x1</li>
</ul></li>
</ul>
<p><br />
*<strong>Software</strong></p>
<table>
<tbody>
<tr class="odd">
<td><p>Arduino IDE V1.0.6 (<a href="http://arduino.cc/download.php?f=/arduino-1.0.6-windows.zip">link</a>)</p></td>
</tr>
</tbody>
</table>
<p><br />
{|style=&quot;width: 100%;background-color:#F9E3B8;&quot; |</p>
<h3 id="sample-code-1">Sample Code</h3>
<p>|} Please Download Liberty First: <a href="https://raw.githubusercontent.com/CainZ/TMC260-Stepper-Motor-Driver-Shield/master/TMC26XStepper%20Libraries.zip">Download Link</a><br />
### SPI Sample Code You need to give a “sine” a value in SPI mode using function (tmc26XStepper.SPI_setCoilCurrent(200))<br />
</p>
<pre class="cpp numberLines"><code>#include &lt;SPI.h&gt;
#include &lt;TMC26XStepper.h&gt;

//we have a stepper motor with 200 steps per rotation,CS pin 6, dir pin 4, step pin 5 and a current of 800mA
TMC26XStepper tmc26XStepper = TMC26XStepper(200,6,4,5,800);
void setup() {
    Serial.begin(9600);
    Serial.println(&quot;==============================&quot;);
    Serial.println(&quot;TMC26X Stepper Driver Demo App&quot;);
    Serial.println(&quot;==============================&quot;);
    //set this according to you stepper
    Serial.println(&quot;Configuring stepper driver&quot;);
    //char constant_off_time, char blank_time, char hysteresis_start, char hysteresis_end, char hysteresis_decrement
    tmc26XStepper.setSpreadCycleChopper(2,24,8,6,0);
    tmc26XStepper.setRandomOffTime(0);
    tmc26XStepper.SPI_setCoilCurrent(100);
    tmc26XStepper.setMicrosteps(128);
    tmc26XStepper.setStallGuardThreshold(4,0);
    Serial.println(&quot;config finished, starting&quot;);
    Serial.println(&quot;started&quot;);
    
      tmc26XStepper.SPI_setSpeed(80);    //Set speed at 80 RPM
      tmc26XStepper.SPI_step(-200);       //set step at -200 steps,  that is to say stepper will turn a circle reverse
      tmc26XStepper.spi_start() ;         //start stepper
      delay(2000);                         //delay 2s


      tmc26XStepper.SPI_step(200);       // set step at 200 steps,  stepper will turn a circle forward
      tmc26XStepper.spi_start() ;
      delay(2000);
    
      tmc26XStepper.SPI_setSpeed(100);   // Set speed at 100 RPM
   tmc26XStepper.SPI_step(-300);       // stepper will turn 1.5 circles reverse
      tmc26XStepper.spi_start() ;
      delay(2000);
    
     tmc26XStepper.SPI_setSpeed(120);   // Set speed at 120 RPM
     tmc26XStepper.SPI_step(400);       // stepper will turn 2 circles forward
     tmc26XStepper.spi_start() ;
     delay(3000);



}
void loop() {


          //you can put stepper control code in loop{} to make stepper works circularly
}</code></pre>
<p><br />
<br />
</p>
<h4 id="stepdir-sample-code">STEP/DIR Sample Code</h4>
<pre class="cpp numberLines"><code>#include &lt;SPI.h&gt;
#include &lt;TMC26XStepper.h&gt;

//we have a stepper motor with 200 steps per rotation, CS pin 2, dir pin 6, step pin 7 and a current of 800mA
TMC26XStepper tmc26XStepper = TMC26XStepper(200,6,4,5,800);
int curr_step;
int speed =  0;
int speedDirection = 100;
int maxSpeed = 1000;

void setup() {
  Serial.begin(9600);
  Serial.println(&quot;==============================&quot;);
  Serial.println(&quot;TMC26X Stepper Driver Demo App&quot;);
  Serial.println(&quot;==============================&quot;);
  //set this according to you stepper
  Serial.println(&quot;Configuring stepper driver&quot;);
  //char constant_off_time, char blank_time, char hysteresis_start, char hysteresis_end, char hysteresis_decrement
  tmc26XStepper.setSpreadCycleChopper(2,24,8,6,0);
  tmc26XStepper.setRandomOffTime(0);

  tmc26XStepper.setMicrosteps(128);
  tmc26XStepper.setStallGuardThreshold(4,0);
  Serial.println(&quot;config finished, starting&quot;);
  Serial.println(&quot;started&quot;);
}

void loop() {
  if (!tmc26XStepper.isMoving()) {
    speed+=speedDirection;
    if (speed&gt;maxSpeed) {
      speed = maxSpeed;
      speedDirection = -speedDirection;
    } else if (speed&lt;0) {
      speedDirection = -speedDirection;
      speed=speedDirection;
    }
    //setting the speed
    Serial.print(&quot;setting speed to &quot;);
    Serial.println(speed);
    tmc26XStepper.setSpeed(speed);
    //we want some kind of constant running time - so the length is just a product of speed
    Serial.print(&quot;Going &quot;);
    Serial.print(10*speed);
    Serial.println(&quot; steps&quot;);
    tmc26XStepper.step(10*speed);
  } else {
    //we put out the status every 100 steps
    if (tmc26XStepper.getStepsLeft()%100==0) {
      Serial.print(&quot;Stall Guard: &quot;);
      Serial.println(tmc26XStepper.getCurrentStallGuardReading());
    }
  }
  tmc26XStepper.move();
}</code></pre>
<p><br />
<br />
</p>
<h2 id="protocollibrary-explantion">Protocol/Library Explantion</h2>
<p><code>*TMC26XStepper(int number_of_steps, int cs_pin, int dir_pin, int step_pin, unsigned int current, unsigned int resistor)</code></p>
<p><span style="color:blue"><strong>number_of_steps：</strong></span>Number of steps per rotation<br />
<span style="color:blue"><strong>cs_pin：</strong></span> CS: enable pin<br />
<span style="color:blue"><strong>dir_pin：</strong></span>Dir: direction pin<br />
<span style="color:blue"><strong>step_pin：</strong></span>Step: step pin<br />
<span style="color:blue"><strong>resistor：</strong></span>sense resistor current scaling default value is 15 ohms(or 150 mohms). It can be ignored when you don't need to use that.<br />
*TMC26XSet_SPICS(int cs_pin) <span style="color:blue"><strong>cs_pin：</strong></span>CS pin in SPI mode</p>
<p><code>*setConstantOffTimeChopper(char constant_off_time, char blank_time, char fast_decay_time_setting, char sine_wave_offset, unsigned char use_current_comparator)</code></p>
<p><span style="color:blue"><strong>constant_off_time：</strong></span> Off time. This setting controls the duration of the slow decay time and limits the maximum chopper frequency. For most applications an off time within the range of 5μs to 20μs will fit.<br />
<span style="color:blue"><strong>blank_time：</strong></span>Blanking time.Blanking is the time when the input to the comparator is masked to block these spikes. Set from 0~54。<br />
<span style="color:blue"><strong>hysteresis_start：</strong></span> hysteresis start setting that this value is an offset to the hysteresis end value HEND.The range is 1~8<br />
<span style="color:blue"><strong>hysteresis_end：</strong></span>hysteresis end setting. Set the hysteresis end value from -3~12<br />
<span style="color:blue"><strong>hysteresis_decrement：</strong></span> hysteresis decrementer setting, this setting determines the slope of the hysteresis during on time and during fast decay time<br />
*setCurrent(unsigned int current) <span style="color:blue"><strong>current：</strong></span> set Current。<br />
*SPI_setCoilCurrent(int Current) <span style="color:blue"><strong>Current：</strong></span> Coil Current in SPI mode set from 0 to 248<br />
*setMicrosteps(int number_of_steps) <span style="color:blue"><strong>number_of_steps：</strong></span> Microsteps each step set from 0 to 248<br />
*setStallGuardThreshold(char stall_guard_threshold, char stall_guard_filter_enabled) <span style="color:blue"><strong>stall_guard_threshold：</strong></span>Set threshold of StallGuard to get logical value of StallGuard<br />
<span style="color:blue"><strong>stall_guard_filter_enabled：</strong></span> stall guard filter enable（1），stall guard filter disenable（0）。<br />
*step(int steps_to_move) <span style="color:blue"><strong>steps_to_move：</strong></span> Set the steps to move and use positive and negative to determine the direction in STEP/DIR mode<br />
*setSpeed(unsigned int whatSpeed) <span style="color:blue"><strong>whatSpeed：</strong></span> Set RPM (revolutions per minute) in STEP/DIR mode<br />
*SPI_step(int spi_steps_to_move) <span style="color:blue"><strong>spi_steps_to_move：</strong></span>Set the steps to move and use positive and negative to determine the direction in SPI mode<br />
*SPI_setSpeed(unsigned int whatSpeed) <span style="color:blue"><strong>whatSpeed：</strong></span>Set RPM (revolutions per minute) in SPI mode<br />
*tmc26XStepper.move() Stepper starts to run n STEP/DIR mode<br />
*tmc26XStepper.spi_start() Starts to run in SPI mode<br />
Troubleshooting
------------
</p>
<table>
<tbody>
<tr class="odd">
<td><p><strong>Stepper Motor</strong></p></td>
</tr>
</tbody>
</table>
<p>A stepper motor is a special electromagnetic motor which can convert pulse signals into corresponding angular displacement (or linear displacement). Ordinary motors continuously rotate, but in stepper motors there are two basic states: positioning and revolving. Once there is a pulse input, stepper motor will rotate a certain angle, which we call a &quot;step&quot;.<br />
</p>
<table>
<tbody>
<tr class="odd">
<td><p><strong>Control Mode</strong></p></td>
</tr>
</tbody>
</table>
<dl>

<dd>The TMC260 driver chip has two different control modes: SPI and STEP/DIR interface.<br />

</dd>
<dd>The TMC260 requires configuration parameters and mode bits to be set through the SPI before the motor can be driven. The SPI also allows reading back status values and bits. This interface must be used to initialize parameters and modes necessary to enable driving the motor. This interface may also be used for directly setting the currents flowing through the motor coils, as an alternative to stepping the motor using the STEP and DIR signals, so the motor can be controlled through the SPI interface alone.<br />

</dd>
<dd>The STEP/DIR interface is a traditional motor control interface available for adapting existing designs to use TRINAMIC motor drivers. Using only the SPI interface requires slightly more CPU overhead to look up the sine tables and send out new current values for the coils.<br />

</dd>
</dl>
<table>
<tbody>
<tr class="odd">
<td><p><strong>NOTE</strong>: Our developers didn’t find the specific formula in the datasheet to calculate this sine. We welcome you to join in development and help us.</p></td>
</tr>
</tbody>
</table>
<p>:{|style=&quot;width: 100%;background-color:#E1FDDF;color:#009000;&quot;</p></td>
<td><p><strong>1.SPI</strong></p></td>
</tr>
</tbody>
</table>



The SPI (Serial Peripheral Interface) is a bit-serial interface synchronous to a bus clock. For every bit sent from the bus master to the bus slave, another bit is sent simultaneously from the slave to the master. Communication between an SPI master and the TMC260 or TMC261 slave always consists of sending one 20-bit command word and receiving one 20-bit status word.

The SPI command rate typically corresponds to the microstep rate at low velocities. At high velocities, the rate may be limited by CPU bandwidth to 10-100 thousand commands per second, so the application may need to change to fullstep resolution.

:{|style="width: 100%;background-color:\#E1FDDF;color:\#009000;" |style="padding: 5px;"| **2.STEP/DIR** |}



The STEP/DIR interface is enabled by default. On each active edge, the state sampled from the DIR input determines whether to step forward or back. Each step can be a fullstep or a microstep, in which there are 2, 4, 8, 16, 32, 64, 128, or 256 microsteps per fullstep. During microstepping, a step impulse with a low state on DIR increases the microstep counter and a high decreases the counter by an amount controlled by the microstep resolution. An internal table translates the counter value into the sine and cosine values which control the motor current for microstepping.

{|style="background-color:\#78CDF8;color:\#000000;" |style="padding: 10px;"|If you have any questions or cool ideas to share, please visit [**DFRobot Forum**](http://www.dfrobot.com/forum/) |}


More
----

[TMC260 Driver Shield Schematics](https://github.com/CainZ/TMC260-Stepper-Motor-Driver-Shield/blob/master/TMC260%20StepMotor%20Driver%20Schematics.pdf)
[TMC260 Datasheet](https://github.com/CainZ/TMC260-Stepper-Motor-Driver-Shield/blob/master/TMC260_datasheet.pdf)
[TMC260 Driver Libraries](https://raw.githubusercontent.com/CainZ/TMC260-Stepper-Motor-Driver-Shield/master/TMC26XStepper%20Libraries.zip)
|}

![link=<http://www.dfrobot.com/index.php?route=product/product&product_id=1360&search=DRI0035&description=true#.Vkazj_mqqAw>](image/DFshopping_car1.png "wikilink") Shopping online from [**DFRobot Store**](http://www.dfrobot.com/index.php?route=product/product&product_id=1360&search=DRI0035&description=true#.Vkazj_mqqAw) or [**DFRobot Distributor**](http://www.dfrobot.com/index.php?route=information/distributorslogo).

