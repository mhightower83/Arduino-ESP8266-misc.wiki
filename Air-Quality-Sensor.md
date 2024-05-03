Initial search results for IKEA Air Quality Sensor
* [MQTT connectivity for the Ikea VINDRIKTNING](https://github.com/Hypfer/esp8266-vindriktning-particle-sensor)
* [IKEA Vindriktning air quality sensor running Tasmota](https://blakadder.com/vindriktning-tasmota/)
* [IKEA Vindriktning air quality sensor manual](https://www.ikea.com/us/en/manuals/vindriktning-air-quality-sensor__AA-2289325-1.pdf)
* [Connect IKEA Air Quality Sensor to Apache NuttX OS in lupyuen.github.io](https://lupyuen.github.io/articles/ikea)
* 3ATIVE VFX Studio [How to Convert and Upgrade the IKEA Air Quality Sensor for Home Assistant](https://youtu.be/YmqtMTO5NVc?si=9j72ugSWsGaRe3aq)
  * 3ative GitHub project [IKEA Air Quality Sensor](https://github.com/3ative/IKEA-Air-Quality-Sensor)
* [KEA AIR quality sensor Home Assistant upgrade - video](https://www.youtube.com/watch?v=h3QuWfF-MU0) - Interesting replacement board; however, shipping cost too high.
  * [LaskaKit ESP-VINDRIKTNING ESP-32 I<sup>2</sup>C - Replacement board](https://www.laskakit.cz/laskakit-esp-vindriktning-esp-32-i2c/)
  * [LASKAKIT ESP-VINDRIKTNING - GitHub](https://github.com/LaskaKit/ESP-Vindriktning)
* [PM1006K datasheet](https://en.gassensor.com.cn/Product_files/Specifications/LED%20Particle%20Sensor%20PM1006K%20Specification.pdf)

Other Air Quality sensors/projects
* [Module GY-MCU681](GY-MCU681)
* [Open Airgradient Kits](https://www.airgradient.com/open-airgradient/kits/)
   * No warranty on parts when purchasing kit
   * LED Bar uses 11, WS2812B-5050 LEDs, black trim
   * [PMS5003 Datasheet](https://www.digikey.jp/htmldatasheets/production/2903006/0/0/1/pms5003-series-manual.html)
   * [Senseair S8](https://rmtplusstoragesenseair.blob.core.windows.net/docs/publicerat/PSP126.pdf), NDIR CO<sub>2</sub> Sensor
     * Uses an Async Serial protocol, [Modbus protocol](https://rmtplusstoragesenseair.blob.core.windows.net/docs/Dev/publicerat/TDE2067.pdf)
     * [A rough serial protocol example using RPI and java](https://joshefin.xyz/measure-co2-with-senseair-s8-raspberry-pi-java/)
     * [How does an NDIR CO<sub>2</sub> Sensor Work?](https://www.co2meter.com/blogs/news/how-does-an-ndir-co2-sensor-work)
   * The CO<sub>2</sub> sensor and particle sensor died after about 3 weeks :frowning_face: The LDO regulator was charred on the CO<sub>2</sub> sensor. My only thought is the QC 3.0 USB Charger, responding to wiggling USB Data lines from debug prints. Or it is defective. Is it safe to use these chargers with ESP32 DEV boards?
