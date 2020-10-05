## After running `WiFi.beginWPSConfig();`
```
wps begin
wps cb status: 0
```
## After a successful WPS, these memory locations were changed:
```
ROM BSS dirt at: *(0x3fffea80) = 0x00000000, length 0x000B0, 176  -- AES buffer
ROM BSS dirt at: *(0x3fffec00) = 0x3FFE9025, length 0x00378, 888  -- Address space used by WPS
ROM BSS dirt at: *(0x3ffff360) = 0x3FFF122C, length 0x00A0C, 2572 -- 3,232, Adjusted SDK stack used
```