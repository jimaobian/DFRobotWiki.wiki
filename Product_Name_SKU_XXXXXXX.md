---
title: Product Name SKU:XXXXXXX
permalink: /Product_Name_SKU:XXXXXXX/
---

[[/image:Name_DFRxxxx_sample1.png|thumb|300px|right|Product Name <p style="color: red"> Update/modify/delete Forbidden, 禁止更改本图</p>]]
Introduction
------------


Through this wiki, you will know:
# What's the content of a wiki should include that help user use our product?
# Some details you need to know when you edit a wiki.
# Most of the typical formats of wiki editting.

To help you creat a new wiki, you can copy and apply this <u><big><big>[[/WIKI_Template|WIKI Template]]</big></big></u> directly. Ps, there is also a [http://wiki.dfrobot.com.cn/index.php?title=(SKU:XXXXXXX)_%E4%BA%A7%E5%93%81%E5%90%8D%E7%A7%B0 <big><big>Chinese Wiki Criteria</big></big>], they are different at some details.


:{|style="background-color:#F2DEDE; color:#B84442; padding:10px;"
|-style="vertical-align:top;" 
|[[/File:warning_yellow.png|center]]
|*'''Both Chinese and English''' wiki need to be created and revised in unison.
* The '''Editor''' and '''Reviewer'''  need to test the module, ensuring all the information '''Specification/Link/Code''' are correct for customer;
  *To keep the wiki as neat as possible we suggest:
  **Link resources from Internet
  **Create [[/Interior_WIKI_link|Interior WIKI link]], format: <nowiki>[[/name|name]]</nowiki>
  |}


----

{| style="width:100%" 
! style="width: 50%;" align="center"|You type
! style="width: 50%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>
:{|style="padding:10px;"
|-style="vertical-align:top;" 
|[[/File:warning_yellow.png|left]]
|style="background-color:#F2DEDE; color:#B84442; padding: 10px; "|warningAnnouncement  
|}
</pre>
| style="padding: 5px;"|
:{|style="padding:10px;"
|-style="vertical-align:top;" 
|[[/File:warning_yellow.png|left]]
|style="background-color:#F2DEDE; color:#B84442; padding: 10px; "|warningAnnouncement  
|}
|-
| style="padding: 5px;"|
<pre>
:{|style="background-color:#FCF8E3;color:#8A6D3B;"
|style="padding: 10px;"|
'''NOTE''': commonAnnouncement                                       
|}
</pre>
| style="padding: 5px;"|
:{|style="background-color:#FCF8E3;color:#8A6D3B;"
|style="padding: 10px;"|
'''NOTE''': commonAnnouncement
|}
|-
|style="padding: 5px;"|
<pre>
<p style="color: red"> redWord</p>
<u>underline</u> 
<big>biggerFont</big>
</pre>
| style="padding: 5px;"|
<p style="color: red"> redWord</p>
<u>underline</u>
<big>biggerFont</big>
|-
|style="padding: 5px;"|
<pre>
:[[/File:NameDFRxxxxSample3.png|border|200px]]
:[[/File:NameDFRxxxxSample3.png|thumb|150px|center|appearance of '''thumb''']]
:[[/File:NameDFRxxxxSample3.png|frame|right|appearance of '''frame''', original zise]]
</pre>
| style="padding: 5px;"|
:[[/File:NameDFRxxxxSample3.png|border|200px]]
:[[/File:NameDFRxxxxSample3.png|thumb|150px|center|appearance of '''thumb''']]
:[[/File:NameDFRxxxxSample3.png|frame|right|appearance of '''frame''', original zise]]
|}
{| style="width:100%" 
! style="width: 50%;" align="center"|You type
! style="width: 50%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>
#xxx
##xxx
#xxx
</pre>
| style="padding: 5px;"|
{|
#xxx
##xxx
#xxx
|}
|}
{| style="width:100%"
! style="width: 50%;" align="center"|You type
! style="width: 50%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>
1. : text only one Line
2. 
   :{|
   Passage 
   |}
   </pre>
   | style="padding: 5px;"|
#To indent text only one Line
#To indent text of a Passage
<p style="color:red">The numbers of ":" controls how much to indent.</p>
|}
:{|style="background-color:#FCF8E3;color:#8A6D3B;"
|style="padding: 10px;"|'''NOTE''': Keep one line between the content and the next title, please use <nowiki><br></nowiki> as shown below:                                         
|}

<br>

Specifications
------------


:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 10px;"| 
'''NOTE:''' Some products have too much specifications, please apply the second table format.
|}


{| style="width:100%" 
! style="width: 50%;" align="center"|You type
! style="width: 50%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>

*Operating Voltage:  xxx
**xxx
*Dimension:  xxx 
*Weight:  xxx

</pre>
| style="padding: 5px;"|

*Operating Voltage:  xxx
**xxx
*Dimension:  xxx 
*Weight:  xxx
|-
| style="padding: 5px;"|
<pre>
:{|style="width:100%; " align="center"
|- style="background-color:#F3FCFF; height:40px; " align="center"
|'''Basic '''||'''Feature'''
|- style="vertical-align:top;" 
|
*Voltage
*Current
*Dimension
*Weight
|
*Supported protocol
*Supported encryption algorithms
*...
|}
</pre>
| style="padding: 5px;"|
:{|style="width:100%; " align="center"
|- style="background-color:#F3FCFF; height:40px; " align="center"
|'''Basic '''||'''Feature'''
|- style="vertical-align:top;" 
|
*Voltage
*Current
*Dimension
*Weight
|
*Supported protocol
*Supported encryption algorithms
*...
|}
|}

<br>

Board Overview
------------

<br>

{| style="width:100%"
! style="width: 40%;" align="center"|You type
! style="width: 60%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>

{| style="width:100%" 
! style="width: 40%;"  |
! style="width: 60%;"  |
|-style="vertical-align:top;" 
| style="padding: 5px;"|[[/image:DFRXXXXXX_1.jpg|thumb|350px|left|Image Name]]
| style="padding: 10px;"|
:{| style="width:350px; height:240px; " 
|+Table name
|-style="background-color:#D8F6FF;"
|style="text-align:center;"|'''Num'''||'''Label'''||'''Description'''
|- 
|style="text-align:center;"|   1   ||  x  || y
|- style="background-color:#F3FCFF; " 
|style="text-align:center;"|   2   ||   ||   
|- 
|style="text-align:center;"|   3   ||   ||  
|- style="background-color:#F3FCFF;"
|style="text-align:center;"|   4   ||   || 
|- 
|style="text-align:center;"|   5   ||   ||
|- style="background-color:#F3FCFF;"
|style="text-align:center;"|   6   ||   ||
|}
|}


</pre>

| style="padding: 5px;"|

{| style="width:100%" 
! style="width: 40%;"  |
! style="width: 60%;"  |
|-style="vertical-align:top;" 
| style="padding: 5px;"|

[[/image:DFRXXXXXX_1.jpg|thumb|350px|left|Image Name <p style="color: red"> Update/modify/delete Forbidden, 禁止更改本图</p>]]

| style="padding: 10px;"|

:{| style="width:350px; height:240px; " 
|+Table name

|-style="background-color:#D8F6FF;"

|style="text-align:center;"|'''Num'''||'''Label'''||'''Description'''
|- 
|style="text-align:center;"|   1   ||  x  || y
|- style="background-color:#F3FCFF; " 
|style="text-align:center;"|   2   ||   ||   
|- 
|style="text-align:center;"|   3   ||   ||  
|- style="background-color:#F3FCFF;"
|style="text-align:center;"|   4   ||   || 
|- 
|style="text-align:center;"|   5   ||   ||
|- style="background-color:#F3FCFF;"
|style="text-align:center;"|   6   ||   ||[https://www.mediawiki.org/wiki/Help:Tables More Table Format]
|}
|}


:{|style="background-color:#FCF8E3;color:#8A6D3B;" 
|style="padding: 5px;"|
'''NOTE''': The 30%, 70% in the table are the settings for the size of a image and its related table. Adjust the size of the image to make it easier to view.

If the table need outline, please add '''class="wikitable" ''' at the head of table after '''{|.'''

|}
|}

<br>

## About Images

:{|style="background-color:#FCF8E3;color:#8A6D3B;000;" 
|style="padding: 10px;"|
:'''NOTE:''':

*Size：
**Same size: all the pictures in the same place should be set to be the same size;
**Please do not upload zoomed pictures the software when you prepare for the wiki, so that all the screenshots are the same size;

*Text contained in picture: please keep the text easy to read.( size, text direction etc.)

*If photos need to display side by side, try to use [https://www.mediawiki.org/wiki/Help:Images#Rendering_a_gallery_of_images Gallery.]
|}


{| style="width:100%"
! style="width: 35%;" align="center"|You type
! style="width: 65%;" align="center"|You get
|-
| style="padding: 5px;"|
<pre>
<gallery mode="nolines" widths=350px heights=300px caption="SampleGallery" perrow=2 align="center">

image:Name DFRxxxx sample1.png
image:Name DFRxxxx sample2.png

</gallery>
</pre>
Mode parameter: packed-hover (valid in English wiki merely), traditional, packed-overlay, packed, nolines etc.
| style="padding: 5px;"|
<gallery mode="packed" widths=160px  heights=120px align="center">
image:Name DFRxxxx sample1.png|<p style="color: red"> Update/modify/delete Forbidden</p>
image:Name DFRxxxx sample2.png|<p style="color: red"> 禁止更改本图</p>
</gallery>

|}

<br>

 Tutorial 
------------


:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 5px;"|
:'''NOTE''':
*If there are too many steps in the tutorial, please divide this part <nowiki>## Operation</nowiki> into more subdivisions as it makes the tutorial easier to read and revise.  
*Suggested Tools:
**Screenshot Tool: [http://w.x.baidu.com/alading/anquan_soft_down_ub/11293 Click to download PicPick]，
**Arduino Serial Monitor or Serial Assistant: [https://www.baidu.com/link?url=lytaKUlmZ0YQFaJl-P0lkGSfEweGGP1VJOXUbaWeRSvLUJRajXXAqbpTnfb3wSJLrlCTdFt0rnQdHGbIsQSPLBglALg-VGVNUUMloC-U8xa&wd=&eqid=ef9fad6e0000280f0000000255d6edf1   Click to download Serial debugging assistant], [http://download.cnet.com/CoolTerm/3000-2383_4-10915882.html Coolterm] or [https://github.com/leffhub/DFRobotSIM808_Leonardo_mainboard/raw/master/Software/DF%20Serial%20Debugger.exe '''DF Serial Debugger''' by Lisper].
​                                    
|}

<br>

## Tutorial 1


### Requirements

*'''Hardware'''
**1 x UNO
**1 x XXX 
**Some wires 
*'''Software'''
**Arduino IDE V1.6.x [https://www.arduino.cc/en/Main/Software Click to Download Arduino IDE from Arduino®]

<br>

### Connection Diagram


:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 10px;"|
:'''NOTE'''：
*When drawing GND connections, please use color '''grey''' , but not '''black''', as on our board black is hard to recognize;
*Align the modules transversely to utilize the page fully when draw the diagram or take photo;                 
*Avoid using the Analog port A0 for there are buttons connected with A0 on Romeo. If the switch for the button is turned on accidentally, you will get undesirable result;
*Failures/Errors that are likely caused by wiring should be indicated; e.g. serial port TX and RX.       
|}

<br>

### Sample Code

[Link: Download related Library.] [https://www.arduino.cc/en/Guide/Libraries#.UxU8mdzF9H0 About Library installation.]

{| style="width:100%"
! style="width: 50%;" align=center|You type
! style="width: 50%;" align=center|You get
|-
| style="padding: 5px;"|

<pre>

:{|style="400px;"
|style="padding: 20px;"| 

<source line lang="cpp">

       //Put your code here

</source>

|}

</pre>

| style="padding: 5px;"|
<source line lang="cpp">
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
</source>
|}


:{|style="background-color:#FCF8E3;color:#8A6D3B;000;" 
|style="padding: 10px;"|
:'''NOTE''':
*Please DO NOT put the code on the wiki directly, and use '''Download Link''' instead when:
**There are more than 50 lines in the sketch;
**Multiple experiment tutorials, each one contains over 30 lines;
*'''Code annotations''': please comment on How to use the Code? e.g. library functions, Configuration to key Parameters etc.
|}

<br>

### Result

<br>

:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 10px;"|
:'''NOTE''': Please tell user:
*What are the conditions/requirements needed?
*How to get results?
*Sample results which can be pictures/gif/screenshort and so on;
*How data changed according to conditions?
*Any more details e.g.bound，format to send commands and so on
​                                    
|}

<br>

## Tutorial 2



<br>

==Protocol/Library Explanation==

:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 5px;"|
:'''NOTE''': 
*This part is an interpretation of the Instruction/ AT command / Arduino library function etc. Ignore this part if there's nothing to explain.      
*Please do not make this part too long, if the AT commands(e.g.) are too many, please create an interior link. Format: <nowiki>[[/linkName|linkName]]</nowiki>
|}

<br>

FAQ
------------


*Related presale questions;
*Common problems caused by improper operation
*Problems encountered by users (QQ, forums, e-mail, telephone and other sites)

<br>
{| style="width:100%"
! style="width: 50%;" align=center|You type
! style="width: 50%;" align=center|You get
|-
| style="padding: 5px;"|

<pre>

{|style="width: 100%;background-color:#E1FDDF;color:#009000;"
|style="padding: 5px;"|
'''Q. '''
|}
:'''A. '''
</pre>

| style="padding: 5px;"|
{|style="width: 100%;background-color:#E1FDDF;color:#009000;"
|style="padding: 5px;"|
'''Q. '''
|}
:'''A. '''
|-
| style="padding: 5px;"|

<pre>
:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 10px;"|
For any question/advice/cool idea to share, please visit [http://www.dfrobot.com/forum/ '''DFRobot Forum'''].
|}
</pre>

| style="padding: 5px;"|
:{|style="background-color:#FCF8E3;color:#8A6D3B;000;"
|style="padding: 10px;"|For any question/advice/cool idea to share, please visit [http://www.dfrobot.com/forum/ '''DFRobot Forum'''].
|}
|}

<br>

More
------------

*Interesting Application Links
*Source Download Links
*Suggested Reading Links
*Old Version Links

<br><br>

[[/image:DFshopping_car1.png|23px|link=http://www.dfrobot.com/]]   Shopping from [link '''DFRobot Store'''] or [http://www.dfrobot.com/index.php?route=information/distributorslogo '''DFRobot Distributor'''.]

<br>