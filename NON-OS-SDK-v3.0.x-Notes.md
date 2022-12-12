# DRAFT - WIP

With Arduino ESP8266, use the Arduino IDE Tools menu to make a config selection for an IRAM Heap. Choose `16KB cache + 48KB IRAM and 2nd Heap (shared)`. To make your Sketches easy to build with older SDKs stick to the menu options documented for the Arduino ESP8266.
Do not use the "add function `user_iram_memory_is_enabled`" method found in the Espressif documentation.

```cpp
extern "C"
bool user_iram_memory_is_enabled(void) 
{ 
  return true;
}
```