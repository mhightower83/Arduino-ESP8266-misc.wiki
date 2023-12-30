# Natural Gas Sensor

Research:
* **There are at least two brands of MQ sensors Winsen and Hanwei with datasheet differences**. 
  * [Hackaday.io: MQ-4 Buyer Beware](https://hackaday.io/project/163937-mq-4-buyer-beware)
  * Strange, Zhengzhou Winsen Electronics Technology Co., Ltd. is a subsidiary of Hanwei Electronics Group Corporation. [ref](https://www.hwsensor.com/company-news/273.html)
  * Looking at an eBay seller, the data they present doesn't match either of these :(
  * Lacking a precision calibration environment and the sensor's sensitivity to a _group_ of gases, these sensors can only function as a general indicator of a collection of gasses present.
* Blogger "One Transistor"
  * [Compute ppm of MQ sensors from datasheet graphs](https://www.onetransistor.eu/2022/12/mq-sensors-compute-gas-ppm.html)
    * The author uses [WebPlotDigitizer](https://automeris.io/WebPlotDigitizer/) to extract numerical data from pdf datasheet.
  * [Influence of temperature and humidity on MQ gas sensors](https://www.onetransistor.eu/2023/01/mq-sensors-temperature-humidity.html)
  * References cited are good.
* [Arduino Sketches and Libraries to look through](https://github.com/miguel5612/MQSensorsLib)
  * An excellent tutorial. With this, the datasheets make a lot more sense. [Understanding a Gas Sensor](https://jayconsystems.com/blog/understanding-a-gas-sensor) 
  * Missing - apply temperature and humidity compensation to the measured resistive results. However, no one else has done it either.
* [A collection of the MQ series datasheets](https://www.mpja.com/download/32507mp.pdf)
* Most of the search engine results that come up are for the MQ parts.
* I found an obsolete sensor in a broken CO Alarm [TGS-203](https://pdf.dzsc.com/88888/2008617161056961.pdf). This never showed up in my previous searches. This pdf offers more insight into what is going on.

Other references:
  * [MQ-5 circuit](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/MQ5-Gas-Sensor-Circuit.jpg)
  * [MQ-5 datasheet](https://files.seeedstudio.com/wiki/Grove-Gas_Sensor-MQ5/res/MQ-5.pdf)
  * [MQ-5 Combustible Gas Sensor Interfacing with Arduino](https://circuitdigest.com/microcontroller-projects/interfacing-mq5-gas-sensor-with-arduino)
  * [Gas leakage module using the MQ-5 gas sensor](https://wisense.wordpress.com/2015/07/06/gas-leakage-module-using-the-mq-5-gas-sensor/)
  * [TGS 2611C00 datasheet](https://www.figarosensor.com/product/docs/TGS%202611C00(1013).pdf)
     * [Info](https://www.figarosensor.com/product/docs/tgs2611-c00_product%20information%28fusa%29rev01.pdf)
  * [MQ-4 Methane Natural Gas Sensor ADC121C 12-Bit ADC I2C Mini Module](https://store.ncd.io/product/mq-4-methane-natural-gas-sensor-adc121c-12-bit-adc-i2c-mini-module/)
  * [MQ-4, DFRobot Product details](https://www.dfrobot.com/product-683.html)
  * Interesting stuff on Davide Gironi's blog
    * [MQ gas sensor correlation function against temperature and humidity](https://davidegironi.blogspot.com/2017/07/mq-gas-sensor-correlation-function.html)
    * [MQ gas sensor correlation function estimation by datasheet](https://davidegironi.blogspot.com/2017/05/mq-gas-sensor-correlation-function.html)
    * [Cheap CO2 meter using the MQ135 sensor with AVR ATmega](https://davidegironi.blogspot.com/2014/01/cheap-co2-meter-using-mq135-sensor-with.html)