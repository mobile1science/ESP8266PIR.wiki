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
