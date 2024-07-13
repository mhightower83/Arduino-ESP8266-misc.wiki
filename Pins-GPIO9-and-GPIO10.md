# WIP - Using GPIO9 and GPIO10 on ESP-12F Module or NodeMCU 1.0

Spoiler first. This solution should work in most cases for the ESP-12F Module and the NodeMCU 1.0 DEV board. However, It all depends on the SPI Flash chip the module manufacturer selected. The few I have are working. I hope the Flash memory I see on ESP-01 boards is _not_ a fair sampling of what has been installed on ESP-12F modules. If it is this will not go well. With all the variability in SPI Flash memory, I don't believe you can have a comprehensive solution. That said, the modules I have on hand are working! So I think this is worth sharing.

## Pin Name Clarifications and Terms:
* WIP there are inconsistencies in which pin is GPIO9 vs GPIO10 and SD2 vs SD3 - the usage shown here may be confused/reversed.
* GPIO9, /WP, SD2, and IO<sub>2</sub> all refer to the same connection but from different perspectives.
* GPIO10, /HOLD, SD3, and IO<sub>3</sub> all refer to the same connection but from different perspectives.
* The ESP8266 mux decides if the SPI0 controller has the pin connection or if the GPIO has the pin. You alter this assignment when you call `pinMode`. Example `pinMode(9, SPECIAL)` assigns the connection to the SPI0 controller. Where, `pinMode(9, OUTPUT)` connects to a GPIO output function or `pinMode(9, INPUT)` connects to a GPIO input function.
* Quad Enable, QE, is a bit in the Flash Status Register. When QE is set, pin functions /WP[<sup>1</sup>](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10/#1-nuance) and /HOLD are disabled. This allows the Chip to reuse those pins in SPI Modes QIO or QOUT without creating conflicts.
* SR1, SR2, and SR3 refer to 8-bit SPI Status Registers 1, 2, and 3.
* S6, S9, and S15 refer to bits in the SPI Flash Status Registers. SR1 bits 0 - 7 are S0 - S7. SR2 bits 0 - 7 are S8 - S17.

## A Review of Past Attempts
<details>
<summary>Expand or collapse view</summary>

Over the years, attempts to reclaim GPIO9 and GPIO10 have centered around hardware modifications: cutting traces, lifting pads, strapping /WP, and /HOLD Flash pins to +V directly or through pull-up resistors. If you do this, always use a pullup resistor.
* [ESP8266 ESP-201 module - freeing up GPIO9 and GPIO10](https://smarpl.com/content/esp8266-esp-201-module-freeing-gpio9-and-gpio10) 
* [GPIO9 and GPIO10 cause wdt reset](https://bbs.espressif.com/viewtopic.php?t=654)

With an unmodified EPS-12E or NodeMCU, some report that GPIO10 works; however, GPIO9 caused WDT Resets.
* [Another ESP8266 NodeMCU Development Board](https://www.sigmdel.ca/michel/ha/esp8266/doit_nodemcu_v3_en.html)
  * "However, simple experiments using an LED and a tactile switch showed that SD2 cannot be used as a input or output pin. Attempts to use SD2 would freeze the device. Indeed the schematic in the DOIT ESP-12F manual (page 8) shows SD2 and SD3 connected to the /HOLD and /WP pins of the flash memory chip." 

And some clippings from Gitter:
> StanJ @Tech-TX Feb 24 16:02, February 22, 2021 2:51 AM
>
> IF and only if the module/flash is wired for it AND you've programmed the flash in DIO mode, you might be able to use GPIO10? for input. It's very rare that anyone gets it to work. There's also the possibility that you can use that Flash SPI port in 'Overlap Mode' with LCDs, but again it's rare that people get it to work.
>
> Develo @devyte Feb 24 17:05
>
> On the esp12 gpio 9 and 10 are hard-wired to the flash. Whether they are usable or not depends on several things, including the flash brand. Attempting to use them blindly can crash the esp, damage the esp, damage the flash, all of the previous, or none of the previous. There is no guide that provides specifics. If using them is a necessity, there is only one safe solution: you need to open the shield and cut the two PCB tracks that lead to the flash, leaving the esp tracks connected, then change to DIO mode. QIO is then obviously no longer viable. That assumes that your flash supports DIO.
The other pins on that edge are not usable for gpio afaik.

Develo said, "There is no guide that provides specifics." The goal here is to provide some guidance. What has worked, why, and hopefully, enough details to make it repeatable.

## Why does GPIO9 work and not GPIO10?

GPIO9 is connected to the /WP pin on the SPI Flash. Yet in many cases, it works as a GPIO pin without any issue on many devices.
For the why? We focus on SPI Flash Status Register's BIT8 and BIT7 in the Flash memory datasheet. 
When these bits are 0, pin /WP is ignored. 
And, this tends to be the factory default. 
Confirmed with datasheets for: W25Q32 bits SRL:SRP=0:0, GD25Q32C bits SRP1:SRP0=0:0, XM25Q32C SRP1:SRP0=0:0.
However, not all Flash memory is the same. 
For example, EN25Q32C is different; It has only one status register and no QE bit. (more later on QE bit)
It _does_ have a Status Register BIT6, WPDis, to disable pin function /WP.
And, the pin function /HOLD does not exist on this part only an SD3 pin.

It is easy to see why GPIO10 does not work. 
For the case SPI Flash Mode: "DIO", when the Flash pin /HOLD is active, the Flash chip's SPI bus operation is put on hold (stopped) allowing for a higher priority bus activity. 
When held on hold too long, as in the case of the GPIO9 set LOW, a WDT Reset occurs.

However, if your module has an EON EN25Q32C the GPIO10 pin will work. That Flash memory does not have a /HOLD function. The status register bits are quite different, I do not know if GPIO9 works.

Your success with this will vary with the SPI Flash memory used on your ESP module. There are a lot of differences between vendors.
</details>

## A Guide to making GPIO9 and GPIO10 work

### What is the hardware and NONOS SDK expecting?
Espressif's [SPI Flash Modes](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/spi-flash-modes.html) provides good background knowledge of supported Flash Modes and the [FAQ](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/spi-flash-modes.html#frequently-asked-questions) covers when/why they don't work.

The ESP8266EX BootROM expects:
* The Flash to support 16-bit Writes to Flash Status Register-1 using Flash instruction 01h. For many newer Flash parts, the datasheets describe this as legacy support.
* The Flash has a Quad Enable bit in the Status Register at S9/BIT9. AKA BIT1 in Status Register-2.
* WEL Write Enable Latch at BIT1 of SR1 and WIP Write In Progress at BIT0 of SR1.

The NONOS SDK is Prepared to handle:
* The above items for BootROM.
* GigaDevice GD25Q32 and GD25Q128 support only 8-bit Write SR1 and SR2; however, it does have the QE bit at S9.
* ISSI/PMC Flash with the QE/S6 BIT6 in SR1
* Macronix Flash with the QE/S6 BIT6 in SR1

Based on the `SPI Flash Mode` found in the [Firmware Image Header](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/firmware-image-format.html#file-header), the BootROM tries to set or clear the non-volatile QE bit in the SPI Flash Status Register-2, 
using QE=1 for QIO & QOUT and QE=0 for DIO and DOUT.
Some ESP8266 module providers do not pair the ESP8266EX with a 100% compatible SPI Flash Chip. And the BootROM's attempt to update the QE bit fails. 
While some Flash Chips are QIO capable, they are incompatible because they do not support 16-bit status register-1 writes (or don't have a QE bit at S9). 
If the Status Register `WEL` bit is still set after a Write Status Register, this is a good indicator that the 16-bit transfer failed.

This may explain why some ESP8266 Modules have silkscreen marks of DIO or QIO on the back of the antenna area. The ones marked with DIO may have Flash chips that technically support QIO but are incompatible with the ESP8266's BootROM code for QIO. However, they work fine using DIO.

The Winbond W25Q128JVSIQ and others support 8-bit and legacy 16-bit writes to Status Register-1. Note older parts with `only` legacy 16-bit Write Status Register-1 are still in the supply chain and shipping. 
Also, vendors like GigaDevice GD25Q32 only support discrete 8-bit Write Status Registers 1, 2 & 3 then, the BootROM initialization fails to change the current mode. 


### Theory of Operation
<!-- ~We now look at the SPI Flash Status Register-2's QE bit.~  -->
On an 8-pin SPI Flash, two of the pins function as either /WP (Write Protect) and /HOLD or two data pins SD2 and SD3 when in a Quad-data mode. When QE is clear the pin functions /WP and /HOLD are enabled. If the /HOLD pin is held `LOW`, the Flash is put on hold and its output lines float. If /HOLD is `LOW` too long, a WDT Reset will occur. When QE is set, the pin functions /WP[<sup>1</sup>](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10/#1-nuance) and /HOLD are disabled and those physical pins become SD2 and SD3 when Quad transfers are made, which only occurs with a quad Flash instruction. Otherwise, the pins float and are ignored by the Flash. 
<!--
~We will come back and use this to our advantage.~

~Now, we need some background information about the ESP8266 startup.
The BootROM configures the SPI0 controller for accessing the SPI Flash memory. 
This involves reading, in standard mode, the SPI Flash Mode from the `.bin` header. 
Then, initializing the SPI0 controller for the properties specified.
Additional changes will be done later at NONOS SDK init.~

~When `SPI Flash Mode: "DIO"` or `"DOUT"` are selected, the QE bit in the Flash Status Register is cleared by the BootROM. 
This assumes the SPI Flash memory paired with the ESP8266 is 100% compatible. Key features needed: support for 16-bit Write Status Register-1 and support of the QE bit a BIT9.~
-->

By selecting `SPI Flash Mode: "DIO"` for our Sketch build, we have the SPI0 controller setup for DIO operations thus no Quad Flash instructions will be used.
In this ideal case, we set the volatile copy of the QE bit, before calling `pinMode()` to configure GPIO9 and GPIO10 for the Sketch. 
By setting the QE bit in the Flash Status Register, we disable the pin functions /WP[<sup>1</sup>](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10/#1-nuance) and /HOLD so that no crash will occur from reassigning ESP8266's mux pin from /HOLD to GPIO9 or /WP to GPIO10. 
The SPI Flash memory pins for /WP and /HOLD are still connected; however, they stay in the Float state because the SPI0 controller is _not_ configured to use Quad instructions.

This is for the ideal case where an ESP8266 Module works well with all SPI Flash Modes, QIO, QOUT, DIO, and DOUT. While we don't use QIO or QOUT mode, a device that functions with those options is more likely to support turning off pin functions /WP and /HOLD in a way we are familiar with.

#### <sup>1</sup> Nuance 
Not all Flash devices that claim to disable pin function /WP with QE=1, fully do so. To fully ignore the /WP pin, some Flash require SRP1 and SRP0 set to 0. This was my case with BergMicro, Winbond, and XMC Flash; however, GigaDevice worked as I expected. I must be reading something, into the datasheet, that is not there. From what I have seen so far except for the QE bit, it would be best that all bits in SR1 and SR2 are zero.

### Sample Code and Library
Library [SpiFlashUtils](https://github.com/mhightower83/SpiFlashUtils) provides many flash operations that can run from ICACHE and make extensive use of `experimental::SPI0Command` in Arduino ESP8266 core. (With other methods most flash operations would require IRAM.)
* [An Analyze example](https://github.com/mhightower83/SpiFlashUtils/blob/master/examples/Analyze/Analyze.ino) to evaluate if the Flash supports turning off pin features /WP and /HOLD. It also generates a program stub for your Sketch utilizing the SpiFlashUtils library.
* [Link to all of the examples](https://github.com/mhightower83/SpiFlashUtils/tree/master/examples)

<!--
Assumptions have been made in reality it gets complicated. See [Possible complications](Pins-GPIO9-and-GPIO10/#possible-complications). 

In the Status Register, there is the QE bit, Quad Enable. This bit toggles the function of two dual-purpose SPI Flash pins, /WP(IO<sub>2</sub>) and /HOLD(IO<sub>3</sub>).
 to function as data pins when set. Otherwise, 

When the Flash Mode is DIO or DOUT the QE bit is clear. (For QIO and QOUT, the QE bit is set.) Thus, when the ESP8266 is paired with 100% compatible Flash memory, the QE bit will always be 0 for the `SPI Flash Mode: "DIO"` selection. 



In this ideal case, we could set the volatile copy of the QE bit from `preinit()` or `setup()` at each boot, before using `pinMode()` to configure GPIO9 and GPIO10 for our Sketch.
Assumptions have been made in reality it gets complicated. See [Possible complications](Pins-GPIO9-and-GPIO10/#possible-complications). 

To reclaim GPIO pins 9 and 10, we need the Flash chip to ignore /WP and /HOLD functions. From the datasheets I have read when QE=1, pins /WP (IO<sub>2</sub>) and /HOLD (IO<sub>3</sub>) are ignored for Modes DOUT and DIO. For Quad operations, these pins are repurposed for data bits IO<sub>2</sub> and IO<sub>3</sub>. Otherwise, they are ignored. If we promise not to use Quad SPI commands, we should be able to use GPIO9 and GPIO10 for our needs.

> It is easy to see why GPIO9 did not work. You cannot load code from Flash when the device is stuck on hold. Why did GPIO10 work? 
>
> GPIO9 is connected to /WP on the SPI Flash. As long as Status Register BIT8 and BIT7 (split across Status Registers 1 and 2) are 0, the /WP pin is ignored. And, this tends to be the factory default. Confirmed with datasheets for: W25Q32 bits SRL:SRP=0:0, GD25Q32C bits SRP1:SRP0=0:0, XM25Q32C SRP1:SRP0=0:0, ...

The BootROM configures the SPI0 controller and the SPI Flash Status Registers to match the Flash Mode defined in the `.bin` header. When the Flash Mode is DIO or DOUT, the QE bit is cleared. (For QIO and QOUT, the QE bit is set.) Thus, when the ESP8266 is paired with 100% compatible Flash memory, the QE bit will always be 0 for the `SPI Flash Mode: "DIO"` selection. In this ideal case, we could set the volatile copy of the QE bit from `preinit()` or `setup()` at each boot, before using `pinMode()` to configure GPIO9 and GPIO10 for our Sketch.
Assumptions have been made in reality it gets complicated. See [Possible complications](Pins-GPIO9-and-GPIO10/#possible-complications). 
-->



## Review and Considerations
<!-- ~Conclusion: With proper initialization, GPIO pins 9 and 10 are usable without crashing.~ -->
* No generic solution for all modules. There are too many partially compatible Flash memories in use.
* Select a non-quad SPI Flash Mode: DIO or DOUT. For the Arduino IDE selection `Tools->Board: "NodeMCU v1.0"`, DIO is internally selected.
* After BootROM and NONOS SDK init, the state of the GPIO pins 9 and 10 is equivalent to `pinMode( , SPECIAL)`. These pins are actively driven. 
* Before taking control of these pins with `pinMode()`, the SPI Flash Chip _must_ be configured to ignore the /WP and /HOLD signal lines.
  * This is the hard part. Most SPI Flash Chips I have seen, differ in how you set them up to ignore the /WP and /HOLD pins.
* After reset or boot the /WP and /HOLD signals are actively driven. When used as an input, insert a series resistor (maybe 1K) to limit the virtual short circuit current that occurs from connecting two opposing drivers. When booting, the ESP8266 must be allowed to win this conflict or the system will not run. The GPIO pins are rated for 12ma MAX. When calculating the resistor values, between the ESP and the signal source, for computation use the one with the smaller current limit.
* When used as an output, take into consideration that the output will be driven high at boot time until pinMode is called. 
If this poses a problem, additional logic may be needed to gate these GPIO pins. (A similar issue exists with other GPIOs 0, 1, 2, 3, and 16). Since GPIO15 must be low for the system to boot, this could be leveraged to create a master enable/disable gate signal. 
* Not likely an issue; however, the capacitive load of the Flash Chip's /WP and /HOLD pins may need to be considered on rare occasions.
The datasheets have parameters: COUT, CIN, and CL. Only CIN is of interest.
CIN is the capacitance contributed by a Flash pin for an input operation.
The typical capacitive load of a Flash input pin is 6pF. 
This contribution to a circuit should be negligible. 
However, you should include it when calculating the capacitive loading for something like I<sup>2</sup>C.


## Possible complications
Setting the non-volatile copy of QE=1 may not always work for every flash device. The ESP8266 BootROM reads the Flash Mode from the boot image and tries to reprogram the non-volatile QE bit. With a Flash Mode of DIO, the BootROM will try to set QE=0. 
* Caution: some bits in the Flash Status Register are for OTP, One Time Programming. It is strongly recommended that you identify your Flash memory and review its datasheet for issues.
* The BootROM expects a flash chip that supports 16-bit status register writes. 
* Not all Flash chips support a 2nd status register. For example, the EN25Q32C does not have the QE bit as defined by other vendors. It does not have the /HOLD signal. And /WP is disabled by status register-1 BIT6.
* Not all Flash chips support 16-bit status register writes. eg. QD25Q32E
* Not all devices that support 16-bit register writes support 8-bit status register writes to status register-2. eg. BG25Q32A
* Each Flash Chip vendor of interest, may need individual initialization code.


<!--
# WIP - old fragments

<details>
<summary>Redundant Info: Expand or collapse view</summary>

## To Safely Use GPIO Pins 9 and 10
### Overview:
1. The ESP8266's SPI0 controller must be configured for DIO or DOUT.
2. The SPI Flash memory will need a setting that turns off the /WP and /HOLD pin functions. 
This feature is often found when SPI Flash supports QIO. We are not going to use QIO transfers. We need the side effect of QE=1 turning off the /WP and /HOLD pin functions. The SPI Flash will only do a QUAD transfer if it receives a QUAD command. Provided that the SPI0 controller stays in DIO mode we should be safe.
3. Because of the large pool of SPI Flash memory vendors/devices, proper operation should be verified with each new SPI Flash device.

QE stands for Quad Enable, which refers to a bit often found in SPI Flash
Status Register-2 bit S9. When enabled, the SPI Flash no longer uses the /WP and
/HOLD signal pins. When a QUAD command is received, those pins become data pins SD2 and SD3.
While processing non-QUAD commands those pins are ignored.
If we enable QE and keep the system SPI0 controller in DIO mode, then any activity
on the GPIO pins will be ignored by the SPI Flash. In this state, the SPI0 controller
should never send QUAD commands to the SPI Flash. Thus, we have logically isolated 
SPI Flash pins /WP and /HOLD from the GPIO INPUT/OUTPUT operations. 
Now we can use `pinMode()` to change the GPIO pin to INPUT or OUTPUT.

With the QE=1 bit set, this disables the use of /HOLD and /WP signaling on
their respective pin. The ESP8266 BootROM expects the Flash Chip to support
16-bit writes to status register-1 wrapping into status register-2. It also
expects a QE bit in status register-2 at `BIT1` (or S9 from a 16-bit
perspective). When the Flash Chip does not support 16-bit writes, the write
operation does not occur and the WEL bit (Write-Enable-Latch) is left set.
The lack of 16-bit write status register-1 support may explain why some ESP-12 modules with QUAD supporting
Flash Chips do not work with SPI Flash Mode QIO.

There are some Flash Chips that do not conform to this behavior.

Examples:
* EON's EN25Q32C only has an 8-bit status register, /HOLD is not connected, and
BIT6 in status register-1 disables the /WP signal.
* GigaDevice's GD25Q32ET, does not support 16-bit writes to status register-1.
The QE bit (BIT1) must be set via an 8-bit write to status register-2.

While the EN25Q32C and GD25Q32ET may not work with SPI Flash Mode: "QIO", we can use them in DIO mode and with proper initialization access GPIO9 and GPIO10 within our Sketch.

</details>
<details>
<summary>Expand or collapse view</summary>

## Tests for reclaiming the use of GPIO pins 9 and 10.
  * To be tested. 
    1. Build an Arduino project with Flash DIO.
    2. From `preinit()`, set the volatile copy of the QE bit to 1.
       * If the bit is not volatile, then set the non-volatile version.
    3. Try and use GPIO9 and GPIO10 for output.
    4. Using these pins for input or pulling the pins low - may create problems at boot.
  * Done, tested, and works.

Simple Test with Flash Mode DIO:
  1. Place 10K pull-down resistors on GPIO9 and GPIO10. Set QE=0. And set GPIO pins 9 and 10 as inputs.
     * as expected: `ets Jan  8 2013,rst cause:4, boot mode:(3,0)`
  1. Place 10K pull-down resistors on GPIO9 and GPIO10. Set QE=0. And use GPIO pins 9 and 10 as outputs set LOW.
     * as expected: `ets Jan  8 2013,rst cause:4, boot mode:(3,0)`
  2. Place 10K pull-down resistors on GPIO9 and GPIO10. Set QE=1. And use GPIO pins 9 and 10 as inputs.
     * worked. `Result: GPIO_9(0) GPIO_10(0)`
  2. Place 10K pull-down resistors on GPIO9 and GPIO10. Set QE=1. And use GPIO pins 9 and 10 as outputs set LOW.
     * worked. `Passed`

Code snippet:
```cpp
  ETS_PRINTF("  Test: QE=%c, GPIO pins 9 and 10 as INPUT\n", is_QE() ? '1' : '0');
  pinMode(9, INPUT);
  pinMode(10, INPUT);
  ETS_PRINTF("  Result: GPIO_9(%u) GPIO_10(%u)\n", digitalRead(9), digitalRead(10));
  delay(100);
  ETS_PRINTF("  Test: QE=%c, GPIO pins 9 and 10 as OUTPUT set LOW\n", is_QE() ? '1' : '0');
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  digitalWrite(9, LOW);
  digitalWrite(10, LOW);
  delay(100);
  ETS_PRINTF("  Passed\n");
```
</details>
-->