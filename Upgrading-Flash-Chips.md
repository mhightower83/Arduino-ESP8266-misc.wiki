# Upgrading Flash Chips

## ESP8266EX BootROM Expectations
Based on the `SPI Flash Mode` found in the [Firmware Image Header](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/firmware-image-format.html#file-header), the BootROM tries to set or clear the non-volatile QE bit in the SPI Flash Status Register-2. Some ESP8266 module providers do not pair the ESP8266EX with a compatible SPI Flash Chip. And, the BootROM's attempt to update the QE bit fails. While some Flash Chips are QIO capable, they are not compatible because they do not support 16-bit status register-1 writes (or don't have a QE bit at S9). If the Status Register `WEL` bit is still set after a Write Status Register, this is a good indicator that the 16-bit transfer failed.
> In the NONOS SDK, a bug exists that needlessly turns on the `WEL` bit in the function `uint32_t flash_gd25q32c_read_status(uint32_t status_idx)`.

This may explain why some ESP8266 Modules have silkscreen marks of DIO or QIO on the back of the antenna area. The ones marked with DIO had flash chips that appeared to support QIO. At least, according to the datasheets. However, they only worked when using DIO.

The Winbond W25Q128JVSIQ and others support both 8-bit and legacy 16-bit writes to Status Register-1. Other vendors like GigaDevice GD25Q32E only support the 8-bit Write Status Register-1 option and the BootROM initialization will fail to change it. 


However, for the GD25Q32E, the `esptool.py` write_flash_status option can set the non-volatile status register and turn on the QE bit. Once the QE bit is set, it stays set. The BootROM is unable to change it. Each Flash Chip vendor appears to have its own set of nuances.

Example for setting QE bit on GigaDevice, or mystery vendor 0xD8:
```
esptool.py --chip esp8266 write_flash_status  0x0200 --non-volatile
```
An example for additionally setting driver strength to 25% on GigaDevice. Different vendors have different defaults and different bit values for a given percentage. If you are changing this check the respective datasheet. Unless you know you need this for now, it would be best to ignore this example.
```
esptool.py --chip esp8266 write_flash_status  0x600200 --bytes 3 --non-volatile
```


## Flash Memory for ESP8266
For Winbond, there is no concern for ordering parts with QE preset. The BootROM can successfully update the QE bit as specified by the `SPI Flash Mode` setting.
* W25Q128JVSIQ - This has the status flag QE preset.
* W25Q128FVSG - This does not have QE set

## How to Use GPIO9 and GPIO10
See [Pins GPIO9 and GPIO10](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10#research-notes-for-nodemcu-10) for how to safely use GPIO9 and GPIO10. Note, that this is very SPI Flash Chip vendor-specific.


##
##
##
##
## Ignore below here. These need to be revised and moved to a new page(s)


## DIO vs QIO Concerns
Clippings from Gitter:
> StanJ @Tech-TX Feb 24 16:02, February 22, 2021 2:51 AM
>
> IF and only if the module/flash is wired for it AND you've programmed the flash in DIO mode, you might be able to use GPIO10? for input. It's very rare that anyone gets it to work. There's also the possibility that you can use that Flash SPI port in 'Overlap Mode' with LCDs, but again it's rare that people get it to work.
>
> Develo @devyte Feb 24 17:05
>
> On the esp12 gpio 9 and 10 are hard-wired to the flash. Whether they are usable or not depends on several things, including the flash brand. Attempting to use them blindly can crash the esp, damage the esp, damage the flash, all of the previous, or none of the previous. There is no guide that provides specifics. If using them is a necessity, there is only one safe solution: you need to open the shield and cut the two PCB tracks that lead to the flash, leaving the esp tracks connected, then change to DIO mode. QIO is then obviously no longer viable. That assumes that your flash supports DIO.
The other pins on that edge are not usable for gpio afaik.

**New, additional details for using [Pins-GPIO9-and-GPIO10](https://github.com/mhightower83/Arduino-ESP8266-misc/wiki/Pins-GPIO9-and-GPIO10#research-notes-for-nodemcu-10)**

These comments leave me wondering about some of the ESP8266 Modules I have seen, with silkscreen marks DIO or QIO on the back of the antenna area. The ones marked with DIO had flash chips that appeared to support QIO based on the claims in the datasheets; however, they only worked when using DIO.


## [Resolved see Update - 04/10/24](#update---041024)

This should work, but does not stick:
```
esptool.py --chip esp8266 write_flash_status  0x0200 --non-volatile
```
```
esptool.py v2.6
Found 1 serial ports
Serial port /dev/ttyUSB0
Connecting....
Chip is ESP8266EX
Features: WiFi
MAC: 2c:3a:e8:05:34:6c
Uploading stub...
Running stub...
Stub running...
Initial flash status: 0x0000
Setting flash status: 0x0200
After flash status:   0x0200
Hard resetting via RTS pin...
```
However, after a reset, it reverts back. :frowning_face: 

Just to prove the `--non-volatile` option can work. With this line the setting of the Driver Strength bits does work!
```
esptool.py --chip esp8266 write_flash_status  0x600200 --bytes 3 --non-volatile
```
And persist after a power cycle as you would expect.

## Update - 04/10/24
The "Boot ROM" knows how to change the QE bit on the Flash chip. Functions `Enable_QMode()` and `Disable_QMode()` handle the instruction for changing it. It is very likely the Boot ROM rewrites the non-volatile status register bit QE based on the bits in the bin header for flash mode DIO vs QIO. 

Rely on Arduino ESP8266 `Tools->Flash Mode` for selecting DIO, QIO, etc. 

A side topic for later. While using Flash Mode DIO, GPIO9 and GPIO10 may work as output pins if you turn on the QE bit. With the QE bit set, it disables the "/WP" and "/HOLD" functions of those pins. This method may be different for each manufacturer - use with caution.

## Tangent 
https://github.com/espressif/ESP8266_NONOS_SDK/issues/8#issuecomment-302009367

5. Reduce iRAM usage by transferring some functions to flash；
    * add weak function void user_spi_flash_dio_to_qio_pre_init(void). If the DIO to QIO flash mode is not used, users can add an empty user_spi_flash_dio_to_qio_pre_init on the application side to reduce iRAM usage;

In the current GIT for Arduino ESP8266, an empty `user_spi_flash_dio_to_qio_pre_init()` can be found in `core_esp8266_phy.cpp`
Does this mean QIO is disabled or is this an alternative method to that of setting QIO in the Boot Header? I cannot find a clear discussion on this. The old way to use `user_spi_flash_dio_to_qio_pre_init()` required setting some bits in `blank.bin` when flashing. In NON-OS SDK version 3.0.5 the bits are reset after the first boot. (?) With v2.2.1, this does not happen. 

[Configuring Flash DIO to QIO Mode](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=30)

TODO: write low-level code to read the flash register for operating state/mode.


## `flashchip->deviceId` not updated by NONOS SDK
`flashchip->deviceId` is preset by the Boot ROM and the NONOS SDK does _not_ update to match the actual Flash Chip ID. This failure is not affected by the presence or absence of an empty `user_spi_flash_dio_to_qio_pre_init()`.
`spi_flash_get_id()` or `ESP.getFlashChipId()` return the correct Flash Chip ID. 
```
extern uint32_t spi_flash_get_id (void); // <user_interface.h>
```
However, the NONOS SDK does set `flashchip->chip_size` to the configured size of Flash Chip as supplied by the [Firmware Image Header](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/firmware-image-format.html#file-header). Byte 3, _SPI Flash Info_, at the beginning of the flashed image.

Booting from blank flash
```
└─▶ pyserial-miniterm  /dev/ttyUSB0 74880
--- Miniterm on /dev/ttyUSB0  74880,8,N,1 ---
--- Quit: Ctrl+] | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
--- DTR inactive ---
--- DTR active ---

 ets Jan  8 2013,rst cause:2, boot mode:(3,7)

ets_main.c 
```
## Backup flash notes
Example get Flash Chip info
```
./esptool.py --port /dev/ttyUSB0 flash_id
```
Example of backing up 4MB External Flash
```
cd tools/esptool/
./esptool.py --port /dev/ttyUSB0 read_flash 0x00000 0x400000 image.bin
```

## Other Notes
The BootROM has two functions to manage the SPI Flash Chip setup
> ```cpp 
> err_t Enable_QMode(uint8_t FlashMode);  // sub_44c0, 0x400044c0
> err_t Disable_QMode();                  // sub_4508, 0x40004508
> ```