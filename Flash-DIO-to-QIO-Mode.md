# Configuring Flash DIO to QIO Mode
In favor of more IRAM space, this NONOS SDK option was not utilized by the Arduino ESP8266 Core.

Most SPI Flash memory, that supports a QE (Quad Enable) bit at S9 and 16-bit Write Status Register-1 should work. For QIO support, use the Arduino IDE->Tools->SPI Flash Mode: "QIO" option.

### What is this `user_spi_flash_dio_to_qio_pre_init`
NONOS SDK Release note 5 for Version 2.1.0
[ref](https://github.com/espressif/ESP8266_NONOS_SDK/issues/8#issuecomment-302009367)

5. Reduce iRAM usage by transferring some functions to flash；
    * add weak function void user_spi_flash_dio_to_qio_pre_init(void). If the DIO to QIO flash mode is not used, users can add an empty user_spi_flash_dio_to_qio_pre_init on the application side to reduce iRAM usage;

### What does that mean? 
I cannot find a list of the SPI Flash memory supported by the ESP8266. 
However, from what I have deciphered to use QIO or QOUT Flash, the ESP8266 expects the Flash memory to have a QE (Quad Enable) bit at S9 and support for 16-bit Write Status Register-1. Some non-compliant Flash memory can be supported through the callback function `user_spi_flash_dio_to_qio_pre_init()`. 

With `user_spi_flash_dio_to_qio_pre_init` (weak link), the NONOS SDK supports non-S9 QE bit Flash Vendors ISSI, MXIC, and GigaDevice's GD25Q16C and GD25Q32C. For `user_spi_flash_dio_to_qio_pre_init` to be called, this method also required setting some bits in [`blank.bin`](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=30).

My guess, this was viewed as too much complication for a beginner and it was opted to specify an empty function to free up the IRAM.
In the current GIT for Arduino ESP8266, an empty `user_spi_flash_dio_to_qio_pre_init()` can be found in `core_esp8266_phy.cpp`.
> In NON-OS SDK version 3.0.5 the bits are reset after the first boot. (?) With v2.2.1, this does not happen. 
> [Configuring Flash DIO to QIO Mode](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=30)
