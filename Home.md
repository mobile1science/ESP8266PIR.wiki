# <em>Welcome to the ESP8266PIR wiki!</em>  

A little DIY, or better DIM, Do It Myself, project based on the ESP8266.  

## History  
Recently I discovered the power of the ESP8266 while hooking up our central heating system to an OpenTherm gateway and ESP8266 to the wireless LAN and Domoticz. ***Great!!*** I like to code and wanted some PIR (motion detectors) to connect to Domiticz also. So a new project was born.  
  
## Preparations
On the internet I ordered some cheap mini PIRs, a Wemos D1 8266, a breadboard, a lithium charger, a lithium battery, and a 3.3v regulator. This should be enough to fill my days to build the first proto type.

## Prototype
Following the delivery of the ordered items I played around with the little toys. I learned understanding how items responded (or not). After a couple of days I got a working prototype on a bread board. The next step was creating a case to put it in. 

The case:
![Pir case](https://github.com/mobile1science/ESP8266PIR/blob/Alfa-version/20170411_161232%201.jpg)

Inside:
![Inside](https://github.com/mobile1science/ESP8266PIR/blob/Alfa-version/20170411_162702.jpg)

Micro USB to charge the battery:
![Battery charger](https://github.com/mobile1science/ESP8266PIR/blob/Alfa-version/20170411_162734.jpg)

The first version of the software supports deepsleep to save battery power and send only possitive pir statusses to the Domoticz server. Besides that, it minimal sends every 40 minutes a "here I am" signal to the server, to let it know that the battery is still alive.

## What comes next
To save even more battery power, the next thing to think about is to let the esp sleep even more. In this prototype is sleeps 10 seconds, wakes up, send a 'motion detection' if necessary and sleeps for 10 seconds again. The next version is checking the Domoticz server for the arm status. If the system is not armed, than the esp can sleep for minutes, saving a lot of energy. When the system is armed, than the esp wakes up again every 10 seconds.