# WIP

## `Cache_Read_Enable`
This function enables executing code in flash by using a block of IRAM to create an ICACHE for flash execution. You can select a cache size of 16K or 32K. This will reduce the available IRAM by the same amount. When using the 16K option, IRAM will be at 0x40100000 length 0x8000 and 0x40108000 length 0x4000.

Once enabled, direct calls to Boot ROM API's for reading/writing/... flash will not work. You must surround your calls with `Cache_Read_Disable_2` and `Cache_Read_Enable_2`. The code that performs this access must be in IRAM since the cache is being disabled to gain access to the SPI interface to directly access the flash.

These requirements are handled by the NONOS SDK wrappers of these APIs and maybe callable before SDK is initialized, assuming they have no init requirements.

I suspect that changing the cache size may require a power cycle or EXT_RST to work properly.
```cpp
extern "C" void Cache_Read_Enable(uint8_t map, uint8_t p, uint8_t v);

#ifdef CONFIG_SOC_FULL_ICACHE
#define SOC_CACHE_SIZE 1 // 32KB
#else
#define SOC_CACHE_SIZE 0 // 16KB
#endif
```

This appear to work with NONOS SDK 2.x
```cpp
#ifdef SELECT_CACHE_SIZE_16K
extern "C" void Cache_Read_Enable(uint32_t map, uint32_t p, uint32_t v);

#define ICACHE_SIZE_16K 0
#define ICACHE_SIZE_32K 1

#ifndef ROM_Cache_Read_Enable
#define ROM_Cache_Read_Enable         0x40004678
#endif

typedef void (*fp_Cache_Read_Enable_t)(uint32_t map, uint32_t p, uint32_t v);
constexpr fp_Cache_Read_Enable_t real_Cache_Read_Enable = (fp_Cache_Read_Enable_t)ROM_Cache_Read_Enable;

extern "C" void IRAM_ATTR Cache_Read_Enable(uint32_t map, uint32_t p, uint32_t v) {
  (void)v;
  real_Cache_Read_Enable(map, p, ICACHE_SIZE_16K);
}

constexpr uint32_t *new_ram = (uint32_t *)0x40108000;
constexpr size_t new_ram_sz = 16*1024;
#endif
```


## `Cache_Read_Disable`

```cpp
extern "C" void Cache_Read_Disable(void);
```


##  research pointers
[Another site](https://sming.readthedocs.io/en/latest/_inc/Sming/Components/rboot/Cache_Read_Enable.html) with https://richard.burtons.org/2015/06/12/esp8266-cache_read_enable/ description with an additional reference to the bootloader_support.c that I found.

At Espressif's github ESP8266_RTOS_SDK [bootloader_suppot.c](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/bootloader_support/src/bootloader_utility.c#L498-L502) has a define for `SOC_CACHE_SIZE`. And gets from called [here](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/bootloader_support/src/bootloader_utility.c#L866)

Also has call to `Cache_Read_Enable()` [bootloader_flash.c](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/bootloader_support/src/bootloader_flash.c#L299)

These functions get a lot of use, switching back and forth during Flash reads.
```cpp
#define CACHE_FLASH_CTRL_REG           0x3ff0000C
#define CACHE_FLUSH_START_BIT          BIT0
#define CACHE_EMPTY_FLAG_BIT           BIT1
#define CACHE_READ_EN_BIT              BIT8

#define PERIPHS_SPI_FLASH_CTRL         SPI_CTRL(SPI)
#define SPI 0
#define SPI_CTRL(i)                    (REG_SPI_BASE(i)  + 0x8)
#define REG_SPI_BASE(i)                (0x60000200-i*0x100)

#define SPI_ENABLE_AHB                 BIT17
#define SPI_EXT2(i)                    (REG_SPI_BASE(i)  + 0xF8)
#define SET_PERI_REG_MASK(reg, mask)   WRITE_PERI_REG((reg), (READ_PERI_REG(reg) |   (mask)))
#define CLEAR_PERI_REG_MASK(reg, mask) WRITE_PERI_REG((reg), (READ_PERI_REG(reg) & (~(mask))))

void Cache_Read_Disable_2(void)
{
    CLEAR_PERI_REG_MASK(CACHE_FLASH_CTRL_REG,CACHE_READ_EN_BIT);
    while(REG_READ(SPI_EXT2(0)) != 0) { }
    CLEAR_PERI_REG_MASK(PERIPHS_SPI_FLASH_CTRL,SPI_ENABLE_AHB);
}

void Cache_Read_Enable_2()
{
    SET_PERI_REG_MASK(PERIPHS_SPI_FLASH_CTRL,SPI_ENABLE_AHB);
    SET_PERI_REG_MASK(CACHE_FLASH_CTRL_REG,CACHE_READ_EN_BIT);
}
void Cache_Read_Enable_New(void) __attribute__((alias("Cache_Read_Enable_2")));
```
Defined in [spi_flash_raw.c](https://github.com/espressif/ESP8266_RTOS_SDK/blob/da76910690f3dca100a230e60ba874b86edd2b7d/components/spi_flash/src/spi_flash_raw.c#L24-L36)
