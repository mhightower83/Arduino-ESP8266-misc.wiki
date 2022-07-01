### Good discussion here:
* [Is ESP8266 I/O really 5V tolerant?](https://ba0sh1.com/2016/08/03/is-esp8266-io-really-5v-tolerant/)
* [Espressif's site: What is the voltage tolerance of GPIOs of ESP chips?](https://espressif-docs.readthedocs-hosted.com/projects/espressif-esp-faq/en/latest/hardware-related/hardware-design.html#what-is-the-voltage-tolerance-of-gpios-of-esp-chips)
   * The voltage tolerance is 3.6 V. If the voltage exceeds 3.6 V, please add a voltage divider to protect GPIO pins from damage. 

When considering [ringing](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Drive-Strength/#my-summary-thoughts) for the input case, I prefer to play it safe and incorporate the level conversion in the resistor selection. They are needed anyway to reduce ringing.

### Research References:
Find a FET for those level translator circuits. Also related, [Espressif's Hardware Design Guideline, Figure 1-10b. ESP8266EX UART SWAP](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=15) provides an example circuit to deal with issues that can occur with MCUs connected to GPIO15.
* [What can I replace a BSS138 N-Channel MOSFET with?](https://electronics.stackexchange.com/q/242424)
  * [Picking FET for level translator circuit](https://electronics.stackexchange.com/a/242445)
    * [For easy soldering TN0702 looks promissing](https://ww1.microchip.com/downloads/en/DeviceDoc/TN0702%20C080813.pdf)
  * [FET Alternative Replacement](https://electronics.stackexchange.com/a/587188)
    * [Adafruit: The Great Search: BSS138 Dual N-Channel FET Alternative Replacement](https://blog.adafruit.com/2021/07/27/the-great-search-bss138-dual-n-channel-fet-alternative-replacement-thegreatsearch-digikey/)