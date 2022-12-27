The watchdog timer hardware supports a level-1 interrupt and/or a hardware reset (EXT_RST). NON-OS SDK does not supply an ISR handler for the WDT level-1 interrupt. The event is ignored; however, the elapsed time is added to the total time for a WDT Reset to occur. The SDK builds a separate Soft WDT using a timer with NMI support. These det

```cpp
#define REG_WRITE(_r, _v)       (*(volatile uint32_t *)(_r)) = (_v)
#define REG_READ(_r)            (*(volatile uint32_t *)(_r))
//
//Watch dog reg {{
#define PERIPHS_WDT_BASEADDR        0x60000900

#define WDT_CTL_ADDRESS             0
#define WDT_OP_ADDRESS              0x4             // WDT Primary Interval
#define WDT_OP_ND_ADDRESS           0x8             // WDT Seconday Interval
#define WDT_RST_ADDRESS             0x14

#define WDT_CTL_RSTLEN_MASK         0x38
#define WDT_CTL_RSPMOD_MASK         0x6
#define WDT_CTL_EN_MASK             0x1

#define WDT_CTL_RSTLEN_LSB          0x3
#define WDT_CTL_RSPMOD_LSB          0x1
#define WDT_CTL_EN_LSB              0

#define WDT_FEED_VALUE              0x73

#define WDT_REG_READ(_reg)                  REG_READ(PERIPHS_WDT_BASEADDR + _reg)
#define WDT_REG_WRITE(_reg, _val)           REG_WRITE(PERIPHS_WDT_BASEADDR + _reg, _val)
#define CLEAR_WDT_REG_MASK(_reg, _mask)     WDT_REG_WRITE(_reg, WDT_REG_READ(_reg) & (~_mask))
#define SET_WDT_REG_MASK(_reg, _mask)       WDT_REG_WRITE(_reg, WDT_REG_READ(_reg) & (~_mask))
#undef WDT_FEED
#define WDT_FEED()                          WDT_REG_WRITE(WDT_RST_ADDRESS, WDT_FEED_VALUE)

//}}
```


```cpp
    xt_rsil(15);

    CLEAR_WDT_REG_MASK(WDT_CTL_ADDRESS, BIT0);  // This will disable HWDT
    const uint32_t panic_time_param = 11;

    our_wdt_init(panic_time_param);

    // Assume both WDT Interrupt and WDT Reset are turned on.
    // The sum of these two is the time before HWDT
    // Note these appear to be reversed in the RTOS SDK examples

    // Duration of "Not Feed Interrupt" before WDT Interrupt is generated.
    WDT_REG_WRITE(WDT_OP_ADDRESS, panic_time_param);    // 2^n * 0.8ms, mask 0xf, n = 11 -> (2^11 = 2048) * 0.8 * 0.001 = 1.6384


    // Duration after the "Not Feed Interrupt" before the Hardware WDT reset is generated.
    WDT_REG_WRITE(WDT_OP_ND_ADDRESS, 13);               // 2^n * 0.8ms, mask 0xf, n = 13 -> (2^13 = 8192) * 0.8 * 0.001 = 6.5536


    SET_PERI_REG_BITS(PERIPHS_WDT_BASEADDR + WDT_CTL_ADDRESS, WDT_CTL_RSTLEN_MASK, 7 << WDT_CTL_RSTLEN_LSB, 0);
```
    

Values for `WDT_CTL_RSPMOD_MASK`:
 * BIT1 0x02 - 0 Hardware Reset enabled
 * BIT2 0x04 - 0 level-1 interrupt enabled - install handler for "#define ETS_WDT_INUM 8"
 * 0, Both WDT Interrupt and WDT Reset are enabled, using WDT_OP_ADDRESS and WDT_OP_ND_ADDRESS respectfully.
If an ISR is not attached, then the two counter values are summed for the duration before HWDT Reset.
NON-OS SDK implements an NMI Timer-based Soft WDT instead of using a level-1 WDT handler.
 * 1, Disables WDT Reset. We have WDT Interrupt after the duration defined by WDT_OP_ADDRESS.
To receive another interrupt, you must feed the dog.
 * 2, Disables WDT Interrupt. We have WDT Reset after the duration defined by WDT_OP_ADDRESS
 * 3, same as 2. You cannot disable the WDT with this option.

```cpp
    // interrupt then reset
    SET_PERI_REG_BITS(PERIPHS_WDT_BASEADDR + WDT_CTL_ADDRESS, WDT_CTL_RSPMOD_MASK, 0 << WDT_CTL_RSPMOD_LSB, 0);

    // start task watch dog1
    SET_PERI_REG_BITS(PERIPHS_WDT_BASEADDR + WDT_CTL_ADDRESS, WDT_CTL_EN_MASK, 1 << WDT_CTL_EN_LSB, 0);
```