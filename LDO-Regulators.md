# Some LDO Regulators commonly used with the ESP8266
# WIP - still trying to get all the specifics right
## Contents
* [Torex Semiconductor XC6204/XC6205, Mark 4B2X](LDO-Regulators#torex-semiconductor-xc6204-marked-4a2x-and-4b2x)
* [Richtek RT9013](LDO-Regulators#richtek-rt9013)
* [Diodes International AP2112](LDO-Regulators#diodes-international-ap2112) 
* [Nanjing Micro One Electronics Inc ME6211](LDO-Regulators#micrones-me6211)
* [Datasheet Links](LDO-Regulators#datasheet-links)

## MicrOne's ME6211
So far the manufacturer's site, http://www.microne.com.cn, does not allow access. The datasheet's _Absolute Maximum Ratings_ section has 600mA as the maximum current. The "Maximum Output Current: 500mA" is specified with a (Vin-Vout) voltage drop of 1V; however, all additional operational parameters are specified for 100mA and 200mA outputs only. This leads me to believe this part's operational maximum is 200mA. While the dropout voltage for 500mA is missing in the "Electrical Characteristics" section, on the edge of a graph in the back, it indicates the dropout voltage around 670mV. The graphs for "Input Voltage VS. Output Voltage" only focus on 100mA and below. I see little data supporting operations above 200mA. I would have to assume those numbers between 200mA and 500mA will not be good. There is no indication of how the "Line Regulation" will be effected at 435mA (ESP8266 startup current).
> Sometimes what is not said is more important than what is said.

This part was listed on one of the Lolin schematics. I suppose it works. From the datasheet details (or lack of) and knowing the demands the ESP8266 has for power at startup, this does not look like a suitable LDO. I would not feel good about using this part on an ESP8266 Development Board. I think this is especially true if you are adding peripherals to the supply output of a DEV board.

## Richtek RT9013
Datasheet [Richtek RT9013](https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf), ([backup link](http://web.archive.org/web/20201111225954/https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf)) - CMOS LDO Regulator, 500mA

This one looks nice. While it has an _Absolute Maximum Ratings_ section, it does not specify a value for output current. However, the part addresses the issue by having _Current Limit Protection_ and _Thermal Shutdown Protection_. The typical dropout voltage @ 500mA is specified in the feature list. And, it is detailed in the "Electrical Characteristics" section for the part voltage range it applies to. Also, given is the maximum dropout voltage of 400mV @500mA. This is good information. These are things we must know to make good design decisions.

This looks like a good choice for use with the ESP8266.

## Diodes International AP2112
Datasheet [Diodes International AP2112](https://www.diodes.com/assets/Datasheets/AP2112.pdf) - CMOS LDO Regulator, 600mA 

...

This looks like a good choice for use with the ESP8266. And, at 600mA, there is some reserve capacity for small peripherals.

## Torex Semiconductor XC6204 Marked 4A2X and 4B2X
Datasheet [Torex Semiconductor XC6204/XC6205](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - CMOS LDO Regulator, in 150mA or 300mA parts

I have not seen this part on an ESP8266 Development Board Schematic; however, it shows up on a lot of the boards manufactured and sold. I see it often used as an inferior substitute to the LDO part specified on the schematics. And it is mostly the 150mA part that is being used.

...

Looks like it is a good regulator for its current class; however, it is not a good choice for use with the ESP8266.


## Datasheet Links
* [Torex Semiconductor XC6204/XC6205, Mark 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - CMOS LDO Regulator, in 150mA or 300mA parts
* [Richtek RT9013](https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf), ([backup link](http://web.archive.org/web/20201111225954/https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf)) - CMOS LDO Regulator, 500mA
* [Diodes International AP2112](https://www.diodes.com/assets/Datasheets/AP2112.pdf) - CMOS LDO Regulator, delivers a guaranteed 600mA 
* [Nanjing Micro One Electronics Inc ME6211](file:///home/mhightow/Documents/Parts/ME6211-Microne.pdf) - CMOS LDO Regulator, claims 500mA w/o full operating parameter data. 
