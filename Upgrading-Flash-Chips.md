# Upgrading Flash Chips

## DIO vs QIO Concerns
Clippings from Gitter:
> StanJ @Tech-TX Feb 24 16:02, February 22, 2021 2:51 AM
>
> IF and only if the module/flash is wired for it AND you've programmed the flash in DIO mode, you might be able to use GPIO10? for an input. It's very rare that anyone gets it to work. There's also the possibility that you can use that Flash SPI port in 'Overlap Mode' with LCDs, but again it's rare that people get it to work.
>
> Develo @devyte Feb 24 17:05
>
> On the esp12 gpio 9 and 10 are hard wired to the flash. Whether they are usable or not depends on several things, including the flash brand. Attempting to use them blindly can crash the esp, damage the esp, damage the flash, all of the previous, or none of the previous. There is no guide that provides specifics. If using them is a necessity, there is only one safe solution: you need to open the shield and cut the two pcb tracks that lead to the flash, leaving the esp tracks connected, then change to DIO mode. QIO is then obviously no longer viable. That assumes that your flash supports DIO.
The other pins on that edge are not usable for gpio afaik.

These comments leave me wondering about some of the ESP8266 Modules I have seen, with silkscreen marks DIO or QIO on the back of the antenna area. The ones marked with DIO had flash chips that appeared to support QIO based on the claims in the datasheets; however, they only worked when using DIO.

## Flash Memory for ESP8266
Make sure _QIO_ is enabled before buying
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