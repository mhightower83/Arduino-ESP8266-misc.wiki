# Upgrading Flash Chips

## Flash Memory for ESP8266
Make sure _QIO_ is enabled
* Winbond W25Q128FVSG - This is what I bought 10 of that does not have QE set
* Winbond W25Q128JVSIQ - This can replace the above and has the status flag QE preset

From my read of the datasheets, you should be able to modify the non-volatile flash QE status bit. I would expect the `esptool.py` to able to set _non-volatile_ status register bits; however, for the QE bit, it does not appear to survive past a reset or power cycle.

> I guess I am having a wetware memory error. My recollection is that this previously worked; however, as I reexamine the devices I thought I had set, they are not. I feel very confused.

This should work:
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
However, after a reset, it reverts back. Has something changed since I originally did this? I guess its a wetware memory error. :frowning_face: 

Just to prove the `--non-volatile` option can work. With this line the setting of the Driver Strength bits does work!
```
esptool.py --chip esp8266 write_flash_status  0x600200 --bytes 3 --non-volatile
```
And persist after a power cycle as you would expect.