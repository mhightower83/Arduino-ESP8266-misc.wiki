# WIP

## `Cache_Read_Enable`

[Another site](https://sming.readthedocs.io/en/latest/_inc/Sming/Components/rboot/Cache_Read_Enable.html) with https://richard.burtons.org/2015/06/12/esp8266-cache_read_enable/ description with an additional reference to the bootloader_support.c that I found.

At Espressif's github ESP8266_RTOS_SDK [bootloader_suppot.c](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/bootloader_support/src/bootloader_utility.c#L498-L502) has a define for `SOC_CACHE_SIZE`. And gets from called [here](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/bootloader_support/src/bootloader_utility.c#L866)