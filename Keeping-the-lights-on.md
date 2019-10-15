# Keeping the lights on
## GPIO Pin, output state persistence across soft reboots

No code is perfect sooner or later, perhaps due to some unforeseen event, our program will crash. 
We may not be able to prevent a crash; however, we can improve on how we deal with a crash.
In this area, I focus on the situation often found in IoT switches, where the relay turns off and back on as the device reboots. In this case, after the crash, the ESP8266 Core returns the system to a fresh boot state, before running `setup()`. This is where the relay gets turned off. Then via `setup()`, the IoT code decides the relay should be on.

Looking deeper at the Arduino ESP8266 Core startup. At boot, it sets all GPIO pins to INPUT via `user_init()`->`init()`->`initPins()`. For some _reset reasons_ and some of the GPIO pins, the pin's configuration/state/status does not change and does not need to be reprogrammed. For these cases, we could skip them in `initPins()`. And have an intelligent sketch that does likewise for the same pins.

The _reset reasons_ that this works for are REASON_EXCEPTION_RST, REASON_SOFT_WDT_RST, REASON_SOFT_RESTART, and maybe REASON_DEEP_SLEEP_AWAKE. The GPIO pins I think that this will work with are 0, 2?, 3, 4, 5, 12, 13 14, and 15.

The solution, during `user_init()` if the _reset reason_ is one that preserved the GPIO pin's state, block calls to `pinMode()` from reinitializing the GPIO pins of interest. We can easily do this because `pinMode()` is a weak link to `__pinMode()` And, `initPins()` is the first to call `pinMode()` allowing us to set up a run once like scenario. 

Example:
```cpp
extern struct rst_info resetInfo;
extern "C" void __pinMode( uint8_t pin, uint8_t mode );

// uint8_t const exempt_pin_list[] = { 0, 2, 3, 4, 5, 12, 13, 14, 15 };
uint8_t exempt_pin_list[] = { LED_BUILTIN, RELAY_PIN };

inline bool is_gpio_persistent(void) {
  return REASON_EXCEPTION_RST <= resetInfo.reason &&
         REASON_SOFT_RESTART  >= resetInfo.reason;
}

extern "C" void pinMode( uint8_t pin, uint8_t mode ) {
  static bool is_initPins = true;
  if ( in_initPins && is_gpio_persistent() ) {
    if ( 16 == pin )
      is_initPins = false;
      
    for ( uint8_t p : exempt_pin_list )
      if ( p == pin )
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