Checklist for boot fails:
* [write_flash succeeds but the program doesn't run](https://github.com/espressif/esptool#write_flash-succeeds-but-program-doesnt-run)

Some References:
* [Good Pin Information](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/)
  * [Pin information for Huzzah](https://cdn-learn.adafruit.com/assets/assets/000/046/249/original/adafruit_products_Huzzah_ESP8266_Pinout_v1.2-1.png?1504885873)
  * [Schematic for Huzzah](https://cdn-learn.adafruit.com/assets/assets/000/088/838/original/adafruit_products_Feather_ESP8266_HUZZAH_sch.png?1583183441)
* [ESP8266 Hardware Design Guideline](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf)
   * [GPIO Maximum current I-max](https://bbs.espressif.com/viewtopic.php?t=139)
       * Typical output current 6mA (info source origin unknown)
       * Maximum output (source) current from one GPIO pin is 12mA
       * Maximum sink current about 20mA
  * [The 12mA *is* the maximum amount of current you can safely pull from the ESP32](https://esp32.com/viewtopic.php?f=2&t=2027#p9557) - While this is about the ESP32. it has good information about how to think about maximum drive strength vs. current. 
* [ESP8266EX Datasheet](https://www.espressif.com/sites/default/files/documentation/0a-esp8266ex_datasheet_en.pdf) - seems to be missing AC Characteristics of the GPIO pins. :frowning_face: 
  * [Here](https://www.electroschematics.com/wp-content/uploads/2015/02/esp8266-datasheet.pdf) is a very old datasheet with potentially incorrect info. It has some info I cannot find in the current datasheet.  :frowning_face: And also [here](https://www.digikey.com/en/datasheets/sparkfun-electronics/sparkfun-electronics-esp8266_specifications_english).<br/>These older datasheets have an "8.4.3 Digital IO Pads" section which I have not found in any current Espressif documents. It shows an "Input pin capacitance Cpad" of 2pF. That is really low and there is no indication as to how it was measured. I found measuring simple capacitance with a DMM, to be about 75pF from pin-to-ground. Which most likely, is not a valid way to measure the property.
* [ESP8266 SDK Getting Started Guide Version 3.1](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf)
* [ESP8266 Non-OS SDK API Reference Version 3.0](https://www.espressif.com/sites/default/files/documentation/2C-ESP8266_Non_OS_SDK_API_Reference__EN.pdf)
* [ESP8266 Reset Causes and Common Fatal Exception Causes](https://www.espressif.com/sites/default/files/documentation/esp8266_reset_causes_and_common_fatal_exception_causes_en.pdf)
* [ESP8266 SDK Application Note Firmware Download Protocol](https://www.espressif.com/sites/default/files/documentation/esp8266-sdk_application_note_firmware_download_protocol_en.pdf#page=8)
  * Among other things, it has the *Firmware Image Format*. 
* [Expressif's ESP8266 Documents](https://www.espressif.com/en/support/download/documents)
* [esp-open-sdk](https://github.com/pfalcon/esp-open-sdk)
* [GPIO Pin tricks for driving multiple LEDs](http://lednique.com/gpio-tricks/)
* [GPIO Pin tricks _Charlieplexing_ for driving multiple LEDs. 4 pins to drive 12 LEDs](https://northcoastsynthesis.com/news/driving-leds-digitally/)
* [ESP8266 pinout reference and how to use GPIO pins](https://microcontrollerslab.com/esp8266-pinout-reference-gpio-pins/) good overview

Pointers to lwIP stuff:
* [lwIP wiki](http://lwip.wikia.com/wiki/LwIP_Wiki)
* [m-lab lwIP](https://github.com/m-labs/lwip)
* [m-labs/lwip/doc](https://github.com/m-labs/lwip/tree/master/doc)
* [Self documentation of the source code, extracted from Git sources.](http://www.nongnu.org/lwip/2_0_x/index.html)
* [esp82xx-nonos-linklayer](https://github.com/d-a-v/esp82xx-nonos-linklayer)
  * [Instructions for building](https://github.com/d-a-v/esp82xx-nonos-linklayer/issues/41#issuecomment-572556704)

Interesting Arduino ESP8266 Projects:
* [fauxmoESP (Alexa support via Philips Hue)](https://bitbucket.org/xoseperez/fauxmoesp)
