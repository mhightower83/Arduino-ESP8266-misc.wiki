# My Notes on 2.2" LCD Model MSP2202
## Links
* [LCD Wiki web page for 2.2inch SPI Module ILI9341 SKU:MSP2202](http://www.lcdwiki.com/2.2inch_SPI_Module_ILI9341_SKU:MSP2202)
* [ILI9341 Datasheet](https://www.displaytech-us.com/sites/default/files/driver-ic-data-sheet/Ilitek-ILI9341.pdf)

If you did not buy from Adafruit, this is an alternative to using their Libraries:
* [LCD Wiki Github link for LCDWIKI_GUI](https://github.com/lcdwiki/LCDWIKI_GUI)
* [LCD Wiki Github link for LCDWIKI_SPI](https://github.com/lcdwiki/LCDWIKI_SPI)
* For more Libraries [Search for ILI9341 under Arduino Libraries Display](https://www.arduino.cc/reference/en/libraries/category/display/)

### Pin settings used
```cpp
// ESP8266
//                  CS  DC/RS  RESET  SDI/MOSI  SDO/MISO  SCK  LED     VCC     GND
//Arduino ESP8266    5   15     3.3V     13        12      14  3.3V     5V     GND
//
#define TFT_DC   15
#define TFT_CS    5
#define TFT_MOSI 13
#define TFT_CLK  14
#define TFT_RST  -1       // wire to 3.3V
#define TFT_MISO 12
//#define SD_CS     2     // Note used
//#define STMPE_CS 16     // Note used, no touch screen
```