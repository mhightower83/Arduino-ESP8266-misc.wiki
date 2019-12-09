# WIP

## Phy Init Bin Parameters
At this time there appear to be two versions of "Phy Init Bin Parameters" version V05 and V08. I cannot find any information about what changed. The current documentation is for V08.
* [ESP8266 Phy Init Bin Parameter Configuration Guide](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf)
### RF Calibration
From [ESP8266 Phy Init Bin Parameter Configuration Guide - 8. RF Calibration](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf#page=12)

| Location in<br>phy init data | Parameter<br>Name | Default<br>Value | Description |
|:---:|----|:---:|---|
| 114 | RF_calibration | 1 | 0, 2: Only a VDD33 calibration is performed during the RF initialization. It takes about 2 ms and the least initial current. No RF calibration, uses RF_CAL data in flash.
|||| 1: Only perform VDD33 and TX power calibrations during the RF initialization. It takes about 18 ms and small initial current. Use RF_CAL data in flash for other parameters.
|||| 3. All calibrations are performed during the RF initialization. It takes about 200 ms and a large initial current.

More info in:
* [4.2 OTA Firmware 4.2.1. Flash Map](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=20)
* [ESP8266 SDK Getting Started Guide - 6.3.2. Configuration of RF InitConfig Parameters](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=31)
* [ESP8266 Non-OS SDK API Reference - 3.3.12. system_phy_set_powerup_option](https://www.espressif.com/sites/default/files/documentation/2c-esp8266_non_os_sdk_api_reference_en.pdf#page31)
* [Espressif FAQ - 7.1. How can I modify the default method of RF calibration?](https://www.espressif.com/sites/default/files/documentation/Espressif_FAQ_EN.pdf#page=39)
  * For Arduino ESP8266 Core use something like:
```cpp
extern "C" void __run_user_rf_pre_init(void)
{
    system_phy_set_powerup_option(3);
}
```

Curiously, the values found in the RTOS and NONOS SDKs are all "1" yet the manual says "3" is the default. [Table 6-5 in ESP8266 SDK Getting Started Guide - 6.3.2. Configuration of RF InitConfig Parameters](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf#page=31) says the default is 1. Is full calibration done one time when the `RF_CAL` sector is loaded with `blank.bin`?
* [`esp_init_data_default_v05.bin`](https://github.com/espressif/ESP8266_NONOS_SDK/tree/master/bin)
* `esp_init_data_default_v08.bin`
* [`phy_init_data` in RTOS SDK](https://github.com/espressif/ESP8266_RTOS_SDK/blob/7ab9602e72262c26f997150178819be57ef92d1b/components/esp8266/include/internal/phy_init_data.h#L29) (Note, this is `V05`.)

## WiFi Channel Regulatory Issues
This document alerts, for the need to block the operator from using some WiFi Channels. Each locale will have different regulatory requirements. eg. In the US the FCC only allows Channels 1 - 11. This is just the tip of the iceberg for this subject.
* [ESP8266 Wi-Fi Channel Selection Guidelines](https://www.espressif.com/sites/default/files/documentation/esp8266_wi-fi_channel_selection_guidelines_en.pdf)
* ESP8266 Phy Init Bin Parameter Configuration Guide
  * [7.2. Parameters for the TX Power Limits 7.2, Pages 10 & 11](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf#page=10)

