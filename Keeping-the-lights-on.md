# WIP: Keeping the lights on
## GPIO Pin, output state persistence across soft reboots

No code is perfect, sooner or later perhaps due to some unforeseen event, our program will crash. 
We may not be able to prevent a crash; however, we can improve on how we deal with a crash.
In this area, I focus on the situation often found in IoT switches, where the relay turns off and back on as the device reboots. In this case, after the crash, the ESP8266 Core returns the system to a fresh boot state, before running `setup()`. This is where the relay gets turned off. Then via `setup()`, the IoT code would decide the relay should be on.

Looking deeper at the Arduino ESP8266 Core startup. At boot, it sets all GPIO pins to INPUT via `user_init()`->`init()`->`initPins()`. For some set of _reset reasons_ and some set of the GPIO pins, the pin's configuration/state/status does not change and does not need to be reprogrammed. For these cases, we could skip them in `initPins()`. And have an intelligent sketch that does likewise.

The set of _reset reasons_ that this works for are REASON_EXCEPTION_RST, REASON_SOFT_WDT_RST, and REASON_SOFT_RESTART ~, and maybe REASON_DEEP_SLEEP_AWAKE.~ The set of GPIO pins I think this will work with are 0, 2?, 3, 4, 5, 12, 13 14, and 15. While pin 2 might work on soft reset it would not be a wise choice to drive a relay since at _Power On_ boot ROM/SDK writes to that port.

The solution, during `user_init()` if the _reset reason_ is one that preserved the GPIO pin's state, block calls to `pinMode()` from reinitializing the GPIO pins of interest. We can easily do this because `pinMode()` is a weak link to `__pinMode()` And, `initPins()` is the first to call `pinMode()` allowing us to set up a run once like scenario. 

Example:
```cpp
extern struct rst_info resetInfo;
extern "C" void __pinMode( uint8_t pin, uint8_t mode );

// exempt pins are pins that hold their state/status across soft reboots.
//uint32_t const exempt_pin_mask = BIT(0) | BIT(2) | BIT(3) | BIT(4) | BIT(5) |
//                                 BIT(12) | BIT(13) | BIT(14) | BIT(15);
uint32_t const exempt_pin_mask = BIT(LED_BUILTIN) | BIT(RELAY_PIN);

inline bool is_gpio_pin_exempt(int pin) {
  return (exempt_pin_mask & BIT(pin)) ? true : false;
}

inline bool is_gpio_persistent(void) {
  return REASON_EXCEPTION_RST <= resetInfo.reason &&
         REASON_SOFT_RESTART  >= resetInfo.reason;
}

extern "C" void pinMode( uint8_t pin, uint8_t mode ) {
  static bool in_initPins = true;
  if ( in_initPins && is_gpio_persistent() ) {
    if ( 16 == pin )
      in_initPins = false;
      
    if ( is_gpio_pin_exempt(pin) )
      return;
  }

  __pinMode( pin, mode );
}

void setup() {
  // Filter on reset reasons that require GPIO pins
  // to be reprogrammed.
  if ( !is_gpio_persistent() ) {
    pinMode( LED_BUILTIN, OUTPUT );
    pinMode( RELAY_PIN, OUTPUT );
  }
  ...
}
```
TODO: More research on which pins are left alone during various boots. Need a table of which will wiggle due to the boot process. Currently, I think pins 4, 5, 12, 13, 14 are safe from this.
<!--
## ~The Hypothesis~
~Pin activity during various boot causes is not clearly documented. There are bits here and there. My current hypothesis is that at power on, ext_int, and en_pd all ESP8266 pins start with Function5 as specified in~ [Espressif's ESP8266 Pin List Spreadsheet](https://www.espressif.com/sites/default/files/documentation/ESP8266_Pin_List_0.xls). ~This is FUNCTION_4 if you are programming and using the _Arduino ESP8266 Core_. Function5 maps U0TXD, GPIO1, to CLK_RTC and maps U0RXD, GPIO3, to CLK_XTAL and maps GPIO0 to CLK_OUT. As the ROM boot code runs the GPIO pins are initialized to a more neutral idle state. Then when `user_init()` is called in _Arduino ESP8266 Core_ the pins are reinitialized again.~
~It has already been reported that GPIO0 has a clock signal at boot time. The Espressif's documentation indicates a resistor is needed on the TX Data bin to reduce some signal leaking at boot time.~ 

~If this hypothesis is correct I should be able to connect an Oscilloscope to those pins and capture the burst at reset and verify frequencies. Other pins would be set as inputs and outputs, these too could be verified by placing lightweight pullups and watching for change at reset.~

~If this hypothesis is correct it would explain the anecdotal evidence often reported as described below in Related Post.~

~An additional thought, having reset change Pins to Function5 may serve as a way to release the reset signal coming from GPIO16 as part of waking up from DeepSleep. For this GPIO16 would have been connected to EXT_RST. Test this by having GPIO16 not connected and setting it low and watch if it is driven high at reset before returning to input state.~
-->
## [A good summary of pin information](https://www.esp8266.com/wiki/doku.php?id=esp8266_gpio_pin_allocations)
## Related Post
>Hey all, I'm wondering if there's any documentation on what the GPIO pins do during startup and following a hardware/software reset? ...

GPIOs 4 and 5 are the only ones that are always high impedance. All others do have internal pull-ups or are even driven low/high during boot.

GPIOs 3, 12, 13 and 14 pulled HIGH during boot. Their actual state does not influence the boot process.

GPIOs 0, 1, 2 and 15 are pulled HIGH during boot and also driven LOW for short periods.
The device will not boot if 0, 1 or 2 is driven LOW during start-up.

GPIO 16 is driven HIGH during boot, don't short to GND.

[ref](https://www.esp8266.com/viewtopic.php?f=32&t=16141#p70685)
## More Pin Options
[here](https://github.com/esp8266/esp8266-wiki/wiki/gpio-registers)