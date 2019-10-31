# Upgrading Flash Chips

## Flash Memory for ESP8266
Make sure _QIO_ is enabled
* Winbond W25Q128FVSG - This is what I bought 10 of does not have QE set
* Winbond W25Q128JVSIQ - This can replace the above and has status flag QE preset

use `esptool.py` to set _non-volatile_ status register bits

This was in my original notes and is not accepted today.
```
esptool.py --chip esp8266 ... ... write_status_flag 0x0200 --non-volatile
```

This was accepted:
```
esptool.py --chip esp8266 write_flash_status  0x0200 --non-volatile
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
However, after a reset, it reverts back. Something has changed since I originally did this. :(

In contrast, the setting of the Driver Strength bits does work!
```
esptool.py --chip esp8266 write_flash_status  0x600200 --bytes 3 --non-volatile
```
 