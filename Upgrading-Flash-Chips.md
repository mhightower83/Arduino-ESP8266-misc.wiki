# Upgrading Flash Chips

## Flash Memory for ESP8266
Make sure _QIO_ is enabled
* Winbond W25Q128FVSG - This is what I bought 10 of does not have QE set
* Winbond W25Q128JVSIQ - This can replace the above and has status flag QE preset

use `esptool.py` to set _non-volatile_ status register bits

```
esptool.py --chip esp8266 ... ... write_status_flag 0x0200 --non-volatile
```
