# WIP - Keep the lights on
## Subject: How to maintain GPIO Pin, output state persistence across soft reboots.

It turns out that at boot, Arduino Core in `user_init()`->`init()`->`initPins()` sets all GPIO pins to INPUT.
We can keep a relay or LED on or off by not letting `initPins()` set their pin on reboot or crash; however, we want to allow the set for _Hard Reset_ and _Power On_. Most of the GPIO pins, that do not play a part in the reboot process, retain their respective output states between boots. It is just the Output Enable bit that gets turned off by Arduino Core at `initPins()`.(TODO recheck this and give a complete example of use). The GPIO pins I think that this will work with are 0, ~1, 2~, 3, 4, 5, 12, 13 14, 15, and ~16~.

Example:
```cpp
extern "C" void __pinMode( uint8_t pin, uint8_t mode );

bool before_setup = true;
uint8_t exempt_pin_list[] = { 0, 3, 4, 5, 12, 13, 14, 15 };
extern struct rst_info resetInfo;

extern "C" void pinMode( uint8_t pin, uint8_t mode ) {
  if ( before_setup                                 &&
       REASON_DEFAULT_RST     != resetInfo.reason   &&  // Power On start
       REASON_DEEP_SLEEP_AWAKE > resetInfo.reason )  {  // and reset via chip EXT_RST or CHIP_EN Pin

    for ( uint8_t p : exempt_pin_list )
      if ( p == pin )
        return;
  }

  __pinMode( pin, mode );
}
void setup() {
  before_setup = false;
  ...
}
```
My expectation is that any boot reason that allows RTC memory to be valid, will allow the output state of most GPIO pins to persist. 

### Related Post
>Hey all, I'm wondering if there's any documentation on what the GPIO pins do during startup and following a hardware/software reset? ...

GPIOs 4 and 5 are the only ones that are always high impedance. All others do have internal pull-ups or are even driven low/high during boot.

GPIOs 3, 12, 13 and 14 pulled HIGH during boot. Their actual state does not influence the boot process.

GPIOs 0, 1, 2 and 15 are pulled HIGH during boot and also driven LOW for short periods.
The device will not boot if 0, 1 or 2 is driven LOW during start-up.

GPIO 16 is driven HIGH during boot, don't short to GND.

[ref](https://www.esp8266.com/viewtopic.php?f=32&t=16141#p70685)
### More Pin Options
[here](https://github.com/esp8266/esp8266-wiki/wiki/gpio-registers)