[Home](Home)

# Sidebar WIP

## Thoughts
* [Keeping the Lights On](Keeping-the-lights-on) - how to manage GPIO state across reboots and crashes
* [Boot fails when SPI Bus used](ESP8266-Will-Not-Boot)
* GPIO [Drive Strength](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Drive-Strength) and Ringing
* [LDO Regulators](Power,-LDO-Regulators) WIP
* [ESP8266 Power Considerations](Power-Considerations) This is only a rough outline, needs a lot of development. 
* [Upgrading Flash Chips](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Upgrading-Flash-Chips), QIO, and DIO
* [Dodgy Extra  2K of DRAM or CONT](Extra-2K-DRAM---Maybe#extra-2k-dram---maybe) - WIP
* [WDTracks](0-WDTracks#watch-dog-tracks) - Print last call before WDT
* [5V Tolerant I/O?](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/5V-tolerant-I-O%3F)
## Programming
<details open>
<summary>Arduino IDE specific</summary>

* [Global Defines](Global-Defines)
* [build.opt vs caching core.a](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Overzealous-Caching-core.a)
* [ELF-map](ELF-map)
<!--* [Old and outdated ESPurna Build Aids](ESPurna-Build-Aids)-->
</details>

<details open>
<summary>Misc.</summary>

* [Overflow/Underflow, ftrapv](ftrapv)
* [Hints for Smaller Code](Hints-for-Smaller-Code)
* [Memory Fences](Memory-Fences)
* [Critical Sections on the ESP8266](Critical-Sections-on-the-ESP8266)
* [Atomic Operators](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Atomic-Operators)
* [ASM on the ESP8266](ASM-on-the-ESP8266)
* [WiFi and FreeRadius Notes](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/FreeRADIUS)
</details>

[ESP8266 References](ESP8266-References-and-Notes)

## ESP8266 Specific, Programming 
* [Exception Causes](Exception-Causes)
  * [Common EXCCAUSEs Explained](Common-EXCCAUSEs-Explained)
* [ESP8266 will not boot](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/ESP8266-Will-Not-Boot#esp8266-will-not-boot)
* [Stacks sys and cont](Stacks-sys-and-cont)
* [WIP Boot ROM and SDK Notes](Boot-ROM-and-SDK-Notes)
* [Multi-segment Boot ROM Loader, notes](Boot-ROM-Loader) 
* [Cache_Read_Enable](Cache_Read_Enable) How to turn off and on instruction cache execution.

## Peripherals
<details>
  <summary>Displays Notes</summary>

   * [1.8" LCD 128 * 160](Notes,-1.8"-LCD-128-*-160)
   * [2.2" LCD Model MSP2202](Notes,-2.2"-LCD-Model-MSP2202)
   * [MHS-3.5 inch RPi Display](Notes,-MHS-3.5inch-RPi-Display)
   * [0.91 inch I2C OLED Module](Notes,-0.91-inch-I2C-OLED-Display)
</details>

## Other
<details>
  <summary>Project Research Notes</summary>

   * [433MHz Transmitter Receiver](433MHz-Transmitter-Receiver)
   * [Air Quality Sensors](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Air-Quality-Sensor)
   * [Garage Door Openers](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Garage-Door-Openers)
   * [Gas Sensors](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Natural-Gas,-NG-Sensor)
   * [Motion Detection](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Motion-Detection)
   * [GPIO Pins 9 & 10 on ESP-12F](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10)
   * [WiFi Packet Sniffer links](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/WiFi-Packet-Sniffers)
</details>
<details>
  <summary>ESP8266 Libraries</summary>

   * [AbendInfo Library](https://github.com/mhightower83/AbendInfo)
   * [BacktraceLog Library](https://github.com/mhightower83/BacktraceLog)
   * [Arduino wrapper for JedecJep106Lib](https://github.com/mhightower83/JedecJep106Lib)
   * [MAX31855K Library](https://github.com/mhightower83/MAX31855K/wiki)
   * [Spi0 Flash Utilities for GPIO9/10](https://github.com/mhightower83/SpiFlashUtils?tab=readme-ov-file#spi0-flash-utilities)
   * [Stream WiFi to Wireshark (ESP32S3)](https://github.com/mhightower83/WiFiPcap)
</details>
<details>
  <summary>Bash Scripts</summary>

   * [nar.sh Network Archive Script for ESP8266](https://github.com/mhightower83/arduino-esp8266-spiffs-utils)
</details>

<!--
Sources of formating 
[How to get collapsible topics](https://gist.github.com/pierrejoubert73/902cc94d79424356a8d20be2b382e1ab)
-->