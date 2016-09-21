---
title: AT command tester
permalink: /AT_command_tester/
---


Introduction
------------

[AT Command Tester](http://m2msupport.net/m2msupport/module-tester/) is an online tool for testing AT commands and other module features such as [data call](http://m2msupport.net/m2msupport/data-call-at-commands-to-set-up-gprsedgeumtslte-data-call/), [voice call](http://m2msupport.net/m2msupport/voice-call-at-commands-to-set-up-voice-call/),[HTTP](http://m2msupport.net/m2msupport/at-command-for-http-functions-for-remote-server-data-access/), [network registration](http://m2msupport.net/m2msupport/network-registration/), [SMS](http://m2msupport.net/m2msupport/sms-at-commands/), [Phonebook](http://m2msupport.net/m2msupport/sim-phonebook-at-commands/), [signal quality](http://m2msupport.net/m2msupport/signal-quality/), [SIM interface](http://m2msupport.net/m2msupport/sim-at-commands-for-sim-presense-and-status/), [device info](http://m2msupport.net/m2msupport/at-commands-to-get-device-information/) etc.
AT Command Tester can be used with [2G Modules](http://m2msupport.net/m2msupport/category/devices/gprs-modem/) (GPRS/EDGE/1x) or [3G Modules](http://m2msupport.net/m2msupport/category/devices/3g-modules/) (HSDPA/HSPA/EVDO) or [4G modules](http://m2msupport.net/m2msupport/search-page/?Max!Download!Speed=100%20Mbps) (LTE)


How to use AT Command Tester with the GPRS Shield
-------------------------------------------------

AT Command Tester need to communicate directly with the SIM908 module.
1. Download the sketch under the section 'How to drive the GSM Mode via USB port' from above to you arduino board.
2. Press the 'RST' button on the SIM908 shield. Make sure that only the 'PWR' LED is turned on red. The 'STAT' and 'NET' LED should be OFF.
3. On the AT Command Tester, press the 'Find Ports' button. It should list the port that your Arduino board is connected to. Then select the right baud rate. The default rate for the shield is set to 9600. Then press 'Connect' button. If a successful connection is established, AT Command Tester should get device info as shown below. Now you can send supported AT commands in the 'Command' tab or exercise any other features from the other tabs. ![<File:Port> connect.PNG](image/Port_connect.PNG "wikilink")

### Send batch of AT Commands

Under the 'Script Mode' tab, you can send batch of AT commands. You can create your own script and store it on your local computer.
![<File:Script_mode.PNG>](image/Script_mode.PNG "wikilink")

### Modem Diagnostics

The 'Diagnostics' tab can be used to get some basic modem information such as signal strength, whether the modem is registered, operator info, connection status etc.
[AT+CGMI](http://m2msupport.net/m2msupport/atcgmi-request-manufacturer-identification/)
SIMCOM_Ltd
OK
Manufacturer : SIMCOM_Ltd
[AT+CGMM](http://m2msupport.net/m2msupport/atcgmm-request-model-identificaiton/)

SIMCOM_SIM908

OK
Model Number : SIMCOM_SIM908
[AT+CGMR](http://m2msupport.net/m2msupport/atcgmr-request-revision-identification/)

Revision:1137B04SIM908M64_ST

OK
Revision : Revision:1137B03SIM900M64_ST

[AT+CSQ](http://m2msupport.net/m2msupport/atcsq-signal-quality/)

+CSQ: 8,0

OK
Signal level is -97 dbm. Signal condition is marginal.The signal strength range is -53 dbm (Excellent) to -109 dbm (Marginal).

[AT+CREG?](http://m2msupport.net/m2msupport/atcreg-network-registration/)

+CREG: 0,1

OK
The device is registered in home network.

[AT+CGACT?](http://m2msupport.net/m2msupport/atcgact-pdp-context-activate-or-deactivate/)

+CGACT: 1,0
+CGACT: 2,0
+CGACT: 3,0

OK
Device is NOT connected.

[AT+COPS?](http://m2msupport.net/m2msupport/atcops-plmn-selection/)

+COPS: 0,0,"T-Mobile"

OK
Device is currently on "T-Mobile" network.

[AT+CPIN?](http://m2msupport.net/m2msupport/atcpin-enter-pin/)

+CPIN: READY OK
SIM is ready.

### Set up voice call

You can test incoming and outgoing voice calls with AT Command Tester.For outgoing calls, simply enter the calling number and press dial. For incoming, call the modem from an external phone. AT Command Tester will automatically detect the incoming call and provide a prompt.
![<File:Voice> call.PNG](image/Voice_call.PNG "wikilink")
The AT command sequence for outgoing call is shown below, Checking registration status... AT+CREG? +CREG: 0,1 OK
The device is registered in home network. Dialing number 858xxxxxxx

[ATD](http://m2msupport.net/m2msupport/atd-dial-voice-call/)858XXXXXXX;

OK
Voice call successfull Hanging up the call..

ATH

OK
Call sucessfully dis-connected..

[AT+CNUM](http://m2msupport.net/m2msupport/atcnum-subscriber-number/)

+CNUM: "","1858XXXXXXX",129,7,4 OK

### Data Call

To set up a data call, you need to activate a PDP context which has information about the data connection parameters such as carrier APN, type of IP connection etc. You can create/edit/delete PDP contexts using the AT Command Tester application. to setup a data call, select the PDP Context and simply connect. AT Command Tester will check whether the modem is registered in the network before setting up the data connection.
![<File:Data_call.PNG>](image/Data_call.PNG "wikilink")
[AT+CGDCONT?](http://m2msupport.net/m2msupport/atcgdcont-define-pdp-context/)

+CGDCONT: 1,"IP","epc.tmobile.com","0.0.0.0",0,0
+CGDCONT: 2,"IP","test5","0.0.0.0",0,0
+CGDCONT: 3,"IP","","0.0.0.0",0,0

OK
Checking registration status...

[AT+CREG?](http://m2msupport.net/m2msupport/atcreg-network-registration/)

+CREG: 0,1

OK
The device is registered in home network.

Checking if device is already connected...

[AT+CGACT?](http://m2msupport.net/m2msupport/atcgact-pdp-context-activate-or-deactivate/)

+CGACT: 1,0
+CGACT: 2,0
+CGACT: 3,0

OK
[AT+CMEE=1](http://m2msupport.net/m2msupport/atcmee-report-mobile-termination-error/)

OK
Attaching to network...
AT+CGATT=1

OK

Connecting...

[AT+CGACT=1, 1](http://m2msupport.net/m2msupport/atcgact-pdp-context-activate-or-deactivate/)

OK
Connect Sucessful

### SMS

AT Command Tester can also test SMS send/receive function of the SIM908 GPRS shield. Under the 'SMS' tab, you can list/view/delete all the stored SMS messages. You can also send SMS message to a mobile number.
![<File:Sms.PNG>](image/Sms.PNG "wikilink")
Here is the sequence of AT commands to send SMS message,

Checking registration status...

[AT+CREG?](http://m2msupport.net/m2msupport/atcreg-network-registration/)

+CREG: 0,1

OK
The device is registered in home network.

[AT+CMGS](http://m2msupport.net/m2msupport/atcreg-network-registration/)="858XXXXXXX"

&gt; Test Message with AT Command Tester�

+CMGS: 20

OK
SMS Send successful

### Network Selection

Network selection is a feature that enables the user to manually select from the available networks.
![<File:Network_selection.PNG>](image/Network_selection.PNG "wikilink")
Here are the commands for Network Selection,

Finding Networks. Please wait..

[AT+COPS=?](http://m2msupport.net/m2msupport/atcops-plmn-selection/)

+COPS: (2,"T-Mobile","T-Mobile","310260"),(1,"AT&T","AT&T","310410"),,(0,1,4),(0,1,2)

OK
Networks found

### Phonebook

Phonebook feature enables user to add/delete/read/ phonebook entries stored on the SIM.
![<File:Phonebook.PNG>](image/Phonebook.PNG "wikilink")
Getting phonebook entries..

[AT+CPBR=1,99](http://m2msupport.net/m2msupport/atcpbr-read-phonebook-entries/)

+CPBR: 1,"\*233",129,"Refill Now"

+CPBR: 2,"\#999\#",255,"Check Balance"

+CPBR: 3,"8878878878",129,"Test"

OK

### HTTP

HTTP functions of SIM908 can be tested with the AT Command Tester.

![<File:Http.PNG>](image/Http.PNG "wikilink")

Getting Bearer profiles..

AT+SAPBR=4,1

+SAPBR:
CONTYPE: GPRS
APN:
PHONENUM:
USER:
PWD:
RATE: 2

OK
AT+SAPBR=4,2

+SAPBR:
CONTYPE: GPRS
APN:
PHONENUM:
USER:
PWD:
RATE: 2

OK
AT+SAPBR=4,3

+SAPBR:
CONTYPE: GPRS
APN:
PHONENUM:
USER:
PWD:
RATE: 2

OK

Checking registration status...

[AT+CREG?](http://m2msupport.net/m2msupport/atcreg-network-registration/)

+CREG: 0,1

OK
The device is registered in home network.

Querying bearer 1 .

AT+SAPBR=2,1

+SAPBR: 1,1,"162.184.222.162"

OK
Bearer 1 is Connected.IP address is "162.184.222.162"

Bearer 1 is Connected.

Initializing HTTP service...

[AT+HTTPINIT](http://m2msupport.net/m2msupport/athttpinit-initialize-http-service/)

OK
Setting up HTTP parameters..

[AT+HTTPPARA](http://m2msupport.net/m2msupport/athttppara-set-paramaters-for-http-connection/)="URL","<http://www.m2msupport.net/m2msupport/http_get_test.php>"

OK
[AT+HTTPPARA](http://m2msupport.net/m2msupport/athttppara-set-paramaters-for-http-connection/)="CID",1[||]( "wikilink"$5)

OK
[AT+HTTPACTION](http://m2msupport.net/m2msupport/athttpaction-perform-getposthead-http-action/)=0

OK

HTTP GET is sucessful

[AT+HTTPREAD](http://m2msupport.net/m2msupport/athttpread-get-response-from-http-server/)

+HTTPREAD:58
Sucessful HTTP GET test. Data received from m2msupport.net
OK
Terminating HTTP session..

[AT+HTTPTERM](http://m2msupport.net/m2msupport/athttpterm-terminate-the-http-session/)

OK

FTP With the AT Command Tester, you can tester FTP get and put functions of SIM908 module.

![<File:Ftp.PNG>](image/Ftp.PNG "wikilink")

Checking registration status...

AT+CREG?

+CREG: 0,1

OK
The device is registered in home network.

Querying bearer 1 .

AT+SAPBR=2,1

+SAPBR: 1,1,"162.184.222.162"

OK
Bearer 1 is Connected.IP address is "162.184.222.162"

Bearer 1 is Connected.

Setting up FTP parameters..

[AT+FTPCID](http://m2msupport.net/m2msupport/atftpcid-set-ftp-bearer-profile-identifier/)=1

OK

[AT+FTPSERV](http://m2msupport.net/m2msupport/atftpserv-set-up-ftp-server-address/)="ftp.m2msupport.net"

OK
[AT+FTPUN](http://m2msupport.net/m2msupport/atftpun-set-up-ftp-user-name/)="xxxxxx"

OK
[AT+FTPPW](http://m2msupport.net/m2msupport/atftppw-sets-up-ftp-password/)="xxxxxxx"

OK
[AT+FTPGETNAME](http://m2msupport.net/m2msupport/atftpgetname-set-download-file-name/)="ftptest.txt"

OK
[AT+FTPGETPATH](http://m2msupport.net/m2msupport/atftpgetpath-set-the-ftp-download-file-path/)="/www/m2msupport/"

OK
[AT+FTPGET](http://m2msupport.net/m2msupport/atftpget-set-download-file/)=1

OK

+FTPGET:1,1
FTP session sucessfully started

[AT+FTPGET](http://m2msupport.net/m2msupport/atftpget-set-download-file/)=2,1024

+FTPGET:2,784
2-11-16 10:53:34.769 -----------------------------------------------
eclipse.buildId=M20120914-1800
java.version=1.6.0_16
java.vendor=Sun Microsystems Inc.
BootLoader constants: OS=win32, ARCH=x86, WS=win32, NL=en_US
Framework arguments: -product org.eclipse.epp.package.java.product
Command-line arguments: -os win32 -ws win32 -arch x86 -product org.eclipse.epp.package.java.product

!ENTRY org.eclipse.m2e.logback.appender 4 0 2012-11-16 12:11:54.493
!MESSAGE Unable to update index for central|<http://repo.maven.apache.org/maven2>: C:\\Users\\sgobi\\.m2\\repository\\.cache\\m2e\\1.2.0\\26522e0d83a422eed93329ece7565cfc\\nexus-maven-repository-index.zip (The system cannot find the file specified)

!ENTRY org.eclipse.jdt.ui 4 10001 2012-11-16 13:21:21.138
!MESSAGE Internal Error
!STACK 1
OK
[AT+FTPGET](http://m2msupport.net/m2msupport/atftpget-set-download-file/)=2,1024

+FTPGET:2,0

OK
FTP data transfer is complete

+FTPGET:1,0
FTP session end

### TCP

SIM908 has internal TCP/UDP stack which can be used to send data to remote server. TCP function can be tested with AT Command Tester as shown below,
![<File:Tcp.PNG>](image/Tcp.PNG "wikilink")

Checking registration status...

[AT+CREG?](http://m2msupport.net/m2msupport/atcreg-network-registration/)

+CREG: 0,1

OK
The device is registered in home network.

Checking if device is already connected...

[AT+CGACT?](http://m2msupport.net/m2msupport/atcgact-pdp-context-activate-or-deactivate/)

+CGACT: 1,0 +CGACT: 3,0

OK AT+CMEE=1

OK Attaching to network...

[AT+CGATT](http://m2msupport.net/m2msupport/atcgatt-ps-attach-or-detach/)=1

OK

Setting up APN for TCP connection...

[AT+CSTT](http://m2msupport.net/m2msupport/atcstt-satrt-task-and-set-apn-username-and-password/)="epc.tmobile.com"

OK
APN setup for TCP connection successful..

Bring up GPRS Connection...

[AT+CIICR](http://m2msupport.net/m2msupport/atciicr-bring-up-gprs-or-circuit-switch-connection/)

OK
GPRS Connection bring up sucessful..

[AT+CIFSR](http://m2msupport.net/m2msupport/atcifsr-get-local-ip-address/)

100.131.196.173

[AT+CIPSTART](http://m2msupport.net/m2msupport/atcipstart-start-up-tcp-or-udp-connection/)="TCP","74.124.194.252","80"

OK

CONNECT OK
TCP connection success

Sending TCP data

[AT+CIPSEND](http://m2msupport.net/m2msupport/atcipsend-send-data-through-tcp-or-udp-connection/)

&gt; GET <http://www.m2msupport.net/m2msupport/tcp_udp_test.php> HTTP/1.0

SEND OK HTTP/1.1 200 OK Date: Tue, 14 May 2013 12:39:48 GMT Server: Apache/2.2.24 (Unix) mod_ssl/2.2.24 OpenSSL/0.9.8e-fips-rhel5 DAV/2 mod_auth_passthrough/2.1 mod_bwlimited/1.4 FrontPage/5.0.2.2635 X-Powered-By: PHP/5.2.17 Content-Type: text/html;charset=utf-8 Connection: close

Successful response from m2msupport.net for TCP/UDP test CLOSED TCP connection is closed by remote server