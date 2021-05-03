# WIP

## Torex Semiconductor's XC6204/XC6205 series
Datasheet for [Torex Semiconductor's XC6204/XC6205, Mark 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - LDO regulator, CMOS based. 
* This part shows up on a lot of ESP8266 development boards. Based on the datasheet this doesn't look like the best match.
* I also see this part on many display boards and various breakout boards. 
* For me, Torex's datasheet is long which makes it very tedious to find the details, specific to a part variation.
* At least for all the variations in parameters that are listed, there is only one "Absolute Maximum Ratings" section shown for all variations.

## Torex's Datasheet TMI Breakdown
* XC6204 vs XC6205, they support different ranges of output voltages.
  * XC6204 - 1.8V to 6.0V, with ripple rejection of 70dB@10kHz. Since we use 3.3V I will focus on this one.
  * XC6205 - 0.9V to 1.75V, with ripple rejection of 60dB@10kHz
* All variants feature a enable pin, [CE](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=2), for power down.
  * One part option has an internal pull-up resistor(~300K) and CE is active low. (Semi-Custom)
  * One part option has an internal pull-down resistor(~300K) and CE is active high. (Semi-Custom)
  * Parts without an internal CE bias resistor.
    * CE is active high. (standard)
    * CE is active low. (Semi-Custom)
* A Vout tolerance of 1% and 2% are available; however, for the SOT-25 package, the part marking scheme used does not preserve this detail. I think it is safe to assume they use the one that was cheaper.
* For the SOT-25 package, there are only 4 characters to encode the part functionality. 
   * The first character is either 4 [(XC6204)](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=44) or 5 [(XC6205)](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=46)
   * The second character encodes the voltage range, incrementation (100mV or 50mV), CE option, and the current rating. Look very closely at the second letter on the part and the matching letter in the table &ndash; for the presence or absence of the underscore. Those with an underscore are 300mA parts; those without are 150mA parts. For example, A mark 4A2D is a 150mA part and 4<u>A</u>2D 300mA part. It is easy to miss the A vs <u>A</u> in the datasheet's table.
   * The third character used with the second character allows you to find the output voltage in the table.
   * The fourth, last, character is the production lot number. Most of us can ignore it.
* Under [PRODUCT CLASSIFICATION - Ordering Information](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=3), a lot of information is encoded in the full part number used to order. The formating of this part number is needed to find the correct relevant graphs for the part we have.
* According to datasheet section [_TYPICAL APPLICATION CIRCUIT_](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=17), we should be good with a value of 0.1&#x03BC;F for CIN and 1.0&#x03BC;F for CL. However, the graph for CL in _OPERATIONAL EXPLANATION_ list CIN as 1.0&#x03BC;F. There are also test circuits that were used for various parameter measurements that used 1.0&#x03BC;F for CIN. I am thinking that - **if they needed 1.0&#x03BC;F to get the values they wanted for publishing, then maybe I should be using the same 1.0&#x03BC;F value for CIN in a design that does not behave properly.**
* IMO, CIN and CL should be at least 1.3&#x03BC;F. For an X7R ceramic, this allows for a part tolerance of 10% and a Capacitance change of 15% over the range -55 to +125 degrees C. Otherwise for a generic unknown ceramic, 2.5&#x03BC;F. This assumes a tolerance of 20% and a Capacitance change of 50% over the range -55 to +125 degrees C. For those of us that grew up with the LM78XX line of voltage regulating ICs, these are very small values to be using. However, 1&#x03BC;F is the minimum value recommended for the XC6204/XC6205 CL

* Voltage spikes for high transient load changes are greatly improved with additional capacitance for [CL, see middle graphics at link](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=30). IMO, the additional CL capacitance beyond what is needed to stabilize the LDO should be placed at the respective devices generating the transient load changes.

* A Schottky diode or connector/socket will introduce resistance to the LDO input supply. The low ESR CAP must be at the LDO regulator pin. Looking at the broader scope. In addition to the LDO's stabilizing CAP, any additional (must be low ESR) CAPs added to any circuit to deal with a transient load must be placed next to the load w/o any connectors or diodes in the path.

* Absolute Maximum Ratings vs Operational Maximum Ratings
  * I think of _Absolute Maximum Ratings_ as "not to be exceeded or a catastrophic failure will occur, the magic smoke escapes."
  * For the _Operational Maximum Ratings_, when above and yet under the _Absolute Maximum Ratings_, you have no parameters that describe the behavior of the part. The part is not designed, tested, or supported for this region. It may work or may not. If it works, it may not work reliably or with the next batch of parts.
* In the _Absolute Maximum Ratings_ section, the Power Dissipation for the SOT-25 is ~[600mW](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=4). The exact value will vary with the PCB. This can easily be reached with: an input supply of 5.3V, 300mA consumed, and an LDO regulator rated for 3.3V. 
In the _Absolute Maximum Ratings_ the current output is rated at 500mA across all variations. This is far outside the part's operating options of 150mA or 300mA. I am not sure how you could reach 500mA when both 150mA and 300mA parts have current foldback.

* Of concern, I do not see Thermal Shutdown as a feature for this part.

### ESP8266 Concerns
* As for the ESP8266 Development Boards that use this 150mA (sometimes 300mA) regulator, in the [Espressif's Hardware Design Guideline, section 1.4.1.2.](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=11) the notes specify **"When using a single power supply, the recommended output current is 500 mA."**
I also think it is instructive to note, all the ESP8266 based IoT devices I have taken apart have a [LM1117 3.3V regulator](https://www.ti.com/lit/ds/symlink/lm1117.pdf?ts=1619240269153&ref_url=https%253A%252F%252Fwww.google.com%252F) or equal, which is rated for an _operational_ 800mA!
* While the typical power consumption of the ESP8266 is documented as [170mA/140mA/120mA for operating in 802.11b/g/n mode](https://bbs.espressif.com/viewtopic.php?t=133), at startup the ESP8266 can pull 430mA. This is shown in [Ondrovo.com article "Determining the ESP8266 power consumption"](https://www.ondrovo.com/a/20170207-esp-consumption/). That is going to trigger current foldback even with the 300mA part current limit expected at typical 380mA ("typical" implies might be better or worse). Even worse, the 150mA part current limits around 280mA - 300mA. The 430mA at startup also explains the need for a 500mA power supply as specified in the "Espressif's Hardware Design Guideline".
* This may be why, some people find, a problem is fixed by reducing the transmit power level and/or adding extra CAPs beyond what should be required. Which could lower the peak current demands within the LDO's capabilities. Even so, I would expect a notable sag in Vcc out from the LDO. A different concern, if too much capacitance is added to the power rail, power-on reset timing requirements will not be met for a reliable reset. 
* Also, a problem described for sleep mode users is that the ESP8266 WiFi doesn't always work after sleep. I am thinking that maybe the WiFi Calibrate was not successful at the restart.
* Considering the above, I also find it **alarming** to see projects power additional devices off the 3.3V output of an ESP8266 Development Board that uses this regulator.





<!--
## Scraps - maybe delete later

For additional information and reference:
* TI also has a CMOS-based regulator TLV701 with a different pinout. [See Application Information](https://www.ti.com/lit/ds/symlink/tlv701.pdf?ts=1618240076937&ref_url=https%253A%252F%252Fwww.google.com%252F#page=7) for additional guidance that I think can be applied to the XC6204 as well.

* A distant cousin, the TI LP298XS has a similar pinout and also supports using low ESR ceramic capacitors.
  * Datasheet for [TI's LP298XS](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F) bipolar based.
  * TI has always had good application note information. In this datasheet, they have important details on selecting ceramic capacitors and for values >= 2.2&#x03BC;F their value can be seriously affected by temperature. [8.2.2.2 Capacitor Characteristics](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F#page=15)
  * Also supporting the idea of using type X7R ceramic CAPs, the _Component List_ (Bill of materials) for the MAX31855PMB1 Peripheral Module (AKA Breakout board) also specifies them. I have since found some older WeMos Mini schematics that show the 1&#x03BC;F as an [X7R](https://escapequotes.net/wp-content/uploads/2017/06/esp8266-wemos-d1-mini-pro-schematics.png) though the LDO is different.


## Unbranded MAX31855K Breakout Board Change Summary
1) The two ~0.5&#x03BC;F ceramic CAPs are almost okay. The net value falls just under 1&#x03BC;F. This may be due to part tolerances. To guarantee stability, add an additional CAP to make the net value, a temperature stable value over 1.0&#x03BC;F.
2) The breakout board is missing a CAP for CIN. Add a CIN to the backside of the board where the header is connected.
3) The MAX31855 is missing a 0.1&#x03BC;F bypass CAP. This value would have a different resonant frequency than the ~0.5&#x03BC;F CAP. I don't know if it matters. No harm in paring one on to the existing CAP near the chip.

## TODO Thoughts to be integrated into the above discussion
* From various _Application Information_ descriptions, it is clear that for an ESP8266 which can idle at ~85mA or less and spike upward to 300mA, more capacitance is needed for CL. Looking at [Espressif's Hardware Design Guideline, Sections 1.4.1.2., 1.6.5. 1.](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=24) for requirements. It looks like 10&#x03BC;F should have been used in the module near pin AVDD. This is in addition to the 10&#x03BC;F referenced in Section 1.4.1.2. Looking at the [Board Schematic](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=32) used for testing, it has both 10&#x03BC;F CAPs at VDDA and VDD3P3. I am confused, if these CAPs are needed to get test data, why would they not always be needed. What am I missing?
     * AI Thinker modules have about a lump (Total) capacitance of 11.1&#x03BC;F, more is usually supplied at the module power pin. NodeMCU's DEV board has a 100uf CAP!
     * while DOIT measures at 3.88&#x03BC;F - this seems too light
     * TODO look at what Sonoff has for lump capacitances well as other IoT devices.
* ~1.0&#x03BC;F alone at the LDO would be grossly inadequate. Espressif Design Guide additional capacitance on the ESP8266 Modules, and a CAP specified to be next to it. To address transients it is usually best for CAPs to be placed next to the transient load. Maybe the >=1.0&#x03BC;F capacitor to stabilize the LDO is enough/correct. CL-total already measures at 20 to 30&#x03BC;F.~
* ~There is a longer discussion to be made about the current limit and current ratings of this part over the operating range of the ESP8266; however, this is not a concern for my breakout board.~
* ~May need to expand on the need for doubling some classes of ceramic CAPs in order to get the required minimum over the operating temperature range. Also, need to consider CAP value tolerances.~
-->