# Arduino IDE and ESP8266 - tweaks and more

Some ESP8266 centric tweaks for the Arduino IDE setup, that I find useful. These methods in principle should have applications with other 3rd Party Board Manager selections.

Global Sketch Specific Defines - [global defines](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines)

Adds ESPurna as a board type with multiple board models. This gives a little more build control, when using the [ESPurna project](https://github.com/xoseperez/espurna/wiki), under the Arduino IDE - [ESPurna Build Aids](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/ESPurna-Build-Aids)

Generate MAP or MAP Summary information of your build. In particular get the size of section `.text` (iram) - [ELF map](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/ELF-map)

# Links to Some Useful Information
[Docs for esptool.py](https://docs.espressif.com/projects/esptool/en/latest/esp8266/) - Espressif's site.

[Espressif Technical Documents](https://www.espressif.com/en/support/documents/technical-documents)
  * [ESP8266 Hardware Design Guidelines](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf)
  * [ESP8266 Hardware Design Guidelines, 1.4.3 Flash, Figure 1-6. ESP8266EX Flash](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=14) Take note of the 200&Omega; resistor on the CLK signal to reduce ringing.

[ESP8266, ESP-01](https://www.microchip.ua/wireless/esp01.pdf)
  * [ESP-01 Schematic page](https://www.microchip.ua/wireless/esp01.pdf#page=19)

[ESP8266, ESP-12F Product Specification](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12f_product_specification_en.pdf), AI Thinker
  * [ESP-12F Schematic page](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12f_product_specification_en.pdf#page=13)

[ESP8266, ESP-12S Product Specification](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12s_product_specification_en.pdf), AI Thinker
  * [ESP-12S Schematic page](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12s_product_specification_en.pdf#page=12)

[ESP8266 NodeMCU Development Module v1.0](https://github.com/nodemcu/nodemcu-devkit-v1.0/blob/master/NODEMCU_DEVKIT_V1.0.PDF)

[Comparison of ESP8266 NodeMCU development boards](https://frightanic.com/iot/comparison-of-esp8266-nodemcu-development-boards/) - Shows how some of the NodeMCU different versions differ as well how some of the clones differ as well. The ESP32 advertisements make this site a bit confusing.

[Difference Between ESP-01 and ESP-01S](https://cyberblogspot.com/difference-between-esp-01-and-esp-01s/)

[GPIO Expander MCP23S17](https://www.microchip.com/wwwproducts/en/MCP23S17)
  > :astonished: They actually published their [Errata](https://ww1.microchip.com/downloads/en/DeviceDoc/80311a.pdf) w/o requiring an NDA! Bravo Microchip!<br/>After 40+ years in this industry, I have no doubt that every chip out there has an errata/bugs. Too many manufactures hide them behind NDAs if they will even admit they exist.

[LCD Wiki site](http://www.lcdwiki.com/Main_Page) - Has lots of popular displays with some schematic details. **Very good.**

[Arduino Build](https://github.com/arduino/arduino/wiki/build-process) - describes the Arduino build process

[Platform specification](https://arduino.github.io/arduino-cli/platform-specification/) ~[Arduino IDE 1.5 3rd party Hardware specification](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5-3rd-party-Hardware-specification)~ - describes how to extend the Arduino build process. Defines the elements you can use in `board.local.txt` and `platform.local.txt`.

Arduino ESP8266 [core documentation](https://arduino-esp8266.readthedocs.io/en/latest/index.html)

[A Beginner's Guide to the ESP8266, Pieter P, 08-03-2017-2017](https://tttapa.github.io/ESP8266/Chap01%20-%20ESP8266.html)

[Kolban’s book on the ESP8266](http://neilkolban.com/tech/esp8266/)

Look here for info on creating/managing libraries as well as other useful details for the Arduino-IDE: [Arduino Wiki](https://github.com/arduino/Arduino/wiki)

[Nice collection of Pinouts](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/)

[Contains a discussion of unexpected pin behavior](https://rayshobby.net/wordpress/tips-and-tricks-for-using-esp8266/)

[d-a-v's quick pinout reference](https://d-a-v.github.io/esp8266/pinout.html)