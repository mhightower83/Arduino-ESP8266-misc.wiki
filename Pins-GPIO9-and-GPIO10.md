# Research Notes for NodeMCU 1.0

Attempt to reclaim the use of GPIO pins 9 and 10.

References:
[Another ESP8266 NodeMCU Development Board](https://www.sigmdel.ca/michel/ha/esp8266/doit_nodemcu_v3_en.html)
* "However, simple experiments using an LED and a tactile switch showed that SD2 cannot be used as a input or output pin. Attempts to use SD2 would freeze the device. Indeed the schematic in the DOIT [ESP-12F manual](https://github.com/SmartArduino/ESP/blob/master/UserManualForESP-F_doitV1.pdf) (page 8) shows SD2 and SD3 connected to the /HOLD and /WP pins of the flash memory chip." 

This makes sense. When the Flash has QE=0 and the Flash pin /HOLD is held low, the Flash chip's SPI bus operation is put on hold (stopped) while some other activity is allowed. To reclaim GPIO pins 9 and 10, we need the Flash chip to ignore /WP and /HOLD. From the datasheets I have read when QE=1, pins /WP and /HOLD are ignored for Modes DOUT and DIO. For Quad operations, these pins are repurposed for data bits IO<sub>2</sub>(/WP) and IO<sub>3</sub>(/HOLD). Otherwise, they are ignored. If we promise not to use Quad SPI commands, we should be able to use GPIO9 and GPIO10 for our needs.

To complicate things, the BootROM will turn off the QE bit when Flash Mode is DIO in the `.bin` header. We can turn it back on; however, it will be turned off at each boot. (Assumptions made, see [Possible complications](Pins-GPIO9-and-GPIO10/#possible-complications).) Ideally, we should be able to set the volatile copy of the QE bit from `preinit()` (At `setup()` should also work) at each boot before using `pinMode()` to configure GPIO9 and GPIO10.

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
## Conclusion: With proper initialization, GPIO pins 9 and 10 are usable without crashing. 
* Select a non-quad SPI Flash Mode: DIO or DOUT. For the Arduino IDE selection `Tools->Board: "NodeMCU v1.0"`, DIO is internally selected.
* After BootROM and NONOS SDK init, the state of the GPIO pins 9 and 10 is equivalent to `pinMode( , SPECIAL)`. These pins are actively driven. 
* Before taking control of these pins with `pinMode()`, the SPI Flash Chip _must_ be configured to ignore the /WP and /HOLD signal lines.
  * This is the hard part. Most SPI Flash Chips I have seen, differ in how you set them up to ignore the /WP and /HOLD pins.
* After reset the /WP and /HOLD signals are actively driven. When used as an input, use a series resistor (maybe 1K) to limit the virtual short circuit current that occurs. When booting, the ESP8266 must be allowed to win this conflict or the system will not run.
* When used as an output, take into consideration that the output will be driven high at boot time until pinMode is called. 
If this poses a problem, additional logic may be needed to gate these GPIO pins. (A similar issue exists with other GPIOs 0, 1, 2, 3, and 16). Since GPIO15 must be low for the system to boot, this could be leveraged to create a master enable/disable gate signal. 
* Not likely an issue; however, the capacitive load of the Flash Chip's /WP and /HOLD pins may need to be considered on rare occasions.

## Possible complications
Setting the non-volatile copy of QE=1 may not always work for every flash device. The ESP8266 BootROM reads the Flash Mode from the boot image and tries to reprogram the non-volatile QE bit. With a Flash Mode of DIO, the BootROM will try and set QE=0. 
* The BootROM expects a flash chip that supports 16-bit status register writes. 
* Not all Flash chips support a 2nd status register. For example, the EN25Q32C does not have the QE bit as defined by other vendors. It does not have the /HOLD signal. And /WP is disabled by status register-1 BIT6.
* Not all Flash chips support 16-bit status register writes. eg. QD25Q32E
* Not all devices that support 16-bit register writes support 8-bit status register writes to status register-2. eg. BG25Q32A
* Each Flash Chip vendor of interest, may need individual initialization code.

# WIP - Reorganizing Thoughts

## 
# To Safely Use GPIO Pins 9 and 10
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