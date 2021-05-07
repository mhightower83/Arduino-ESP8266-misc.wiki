[SPI Self Study References](https://github.com/mhightower83/MAX31855K/wiki/References#self-study-spi-class)

[SPI RTOS API Reference](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/api-reference/peripherals/spi.html)

[d.av.id.au blog](https://web.archive.org/web/20180425205107/http://d.av.id.au:80/blog/tag/hspi/) some good SPI info also read comments in his about section via Wayback. His signal traces show really high Ringing on the SPI Bus signals. He attributes it to breadboard wiring; however, I had these as well until I added series resistors(not really terminators the connection was too short). I would love to ask him about this; however, he has not accessed Github in 6 years and his blog has gone inactive and fallen to Wayback. Not a good sign. :disappointed: 