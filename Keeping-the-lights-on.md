# WIP - Keep the lights on
It turns out that at boot, Arduino Core in `user_init()`->`init()`->`initPins()` sets all GPIO pins to INPUT.
We can keep a relay or LED on or off by not letting `initPins()` set their pin on reboot or crash; however, we want to allow the set for _Hard Reset_ and _Power On_. The GPIO pins already retain the output state between boots it is just the Output Enable bit that gets turned off. Note exceptions found so far are GPIO-16, and maybe serial pins.

Example:
```cpp
extern "C" void __pinMode(uint8_t pin, uint8_t mode);

bool before_setup = true;
extern struct rst_info resetInfo;

extern "C" void pinMode(uint8_t pin, uint8_t mode) {
  if ( before_setup                                 && 
       (BUILTIN_RELAY == pin || BUILTIN_LED == pin) &&
       REASON_DEFAULT_RST != resetInfo.reason       &&  // Power On start
       REANSON_DEEP_SLEEP_AWAKE > resetInfo.reason )    // and reset via chip EXT_RST or CHIP_EN Pin
    return;

  __pinMode(pin, mode);
}

void setup() {
  before_setup = false;
  ...
}
```

My expectation is that any boot reason that allows RTC memory to be valid, will allow the output state of most GPIO pins to persist. 

