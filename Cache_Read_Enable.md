# WIP

## ESP8266 ICACHE vs IRAM

> The documentation description of these is thin.
This is my interpretation of what they mean and their relationship to `Cache_Read_Enable`

What is it?

The ESP8266 has a total of 64K of instruction memory, IRAM. This 64K of IRAM is composed of one dedicated 32K block of IRAM and two 16K blocks of IRAM. The two 16K blocks of IRAM are flexible. They can either be used for IRAM or an instruction cache for executing code out of flash, ICACHE.

The ICACHE implementation specifics are unknown. The general concept is similar to a lot of other virtual memory systems. You have a virtual address space, an I/O storage device, and a small block of memory (a cache). The CPU executes the code out of the cache. When a function call is made to a function that is in the cache, it is called a hit. When the function is not in the cache, that is called a miss. When a miss occurs, the application execution stops, while an I/O operation brings in the missing code to the cache. Then, execution resumes.
I'll leave a deeper description up to you and an Internet search engine.

For the ESP8266 we have a virtual 1 megabyte of execution address space starting at `0x40200000`. This address space is mapped over a section of your Flash memory that is connected to the SPI bus. The Flash and SPI bus are the I/O storage device. One or two of the 16K blocks of the flexible IRAM are repurposed to build the instruction cache (ICACHE).

`Cache_Read_enable` is the name of the Boot ROM API call that enables this virtual memory execution of code in flash. The NONOS SDK uses both blocks of 16K IRAM to give us 32K of ICACHE. The parameters it passes to `Cache_Read_enable` assigns both 16K IRAM blocks to support ICACHE. This gives your application a total cache size of 32K.

With a little code wrapping trick, we can reduce the cache size to 16K, allowing us to keep 16K of the flexible IRAM (`0x40208000`), giving us a total of 48K of IRAM. The trade-off of reducing the cache to 16K will be less executable code in the cache. Thus, more cache misses and more SPI bus transfers, slowing execution.

Whether the 16K cache size is a problem will depend on the application and other trade-offs, it is up to you to decide what works best for your application.

## `Cache_Read_Enable`
This function enables executing code in flash by using a block of IRAM to create an ICACHE for flash execution. You can select a cache size of 16K or 32K. This will reduce the available IRAM by the same amount. When using the 16K option, IRAM will be at `0x40100000` length `0x8000` and `0x40108000` length `0x4000`.

Because the SPI bus is assigned to supporting the virtual memory feature, direct calls to Boot ROM API's for reading/writing/... to flash will not work. The virtual memory operation has to be suspended when direct access to flash is required, as in SPIFF file access. The flash functions supplied by the NONOS SDK will take care of this activity. 

If you need to go it alone. You can surround your Boot ROM API calls with `Cache_Read_Disable_2` and `Cache_Read_Enable_2`. The code that performs this access must be in IRAM since the cache is being disabled to gain access to the SPI interface to directly access the flash.

These requirements are handled by the NONOS SDK wrappers of these APIs and might be callable before the SDK is initialized, assuming they have no init requirements.

I suspect that changing the cache size may require a power cycle or EXT_RST to work properly.
```cpp
extern "C" void Cache_Read_Enable(uint8_t map, uint8_t p, uint8_t v);

#ifdef CONFIG_SOC_FULL_ICACHE
#define SOC_CACHE_SIZE 1 // 32KB
#else
#define SOC_CACHE_SIZE 0 // 16KB
#endif
```

This can be used to reduce the cache size to 16K. It works with NONOS SDK 2.x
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
