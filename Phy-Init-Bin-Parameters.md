## Phy Init Bin Parameters
At this time there appear to be two versions of "Phy Init Bin Parameters" version V05 and V08. I cannot find any information about what changed. The current documentation is for V08.
* [ESP8266 Phy Init Bin Parameter Configuration Guide](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf)
  * [8. RF Calibration](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf#page=12)

| Location in<br>phy init data | Parameter<br>Name | Default<br>Value | Description |
|:---:|----|:---:|---|
| 114 | RF_calibration | 3 | 0: No RF calibration, use RF_CAL data in flash.
|||| 1: Only Perform TX power control calibration, for all others use RF_CAL data in flash.
|||| 3: Perform full RF calibration 

Curiously, the values found in the RTOS and NONOS SDKs are all "1" yet the manual says "3" is the default. Is full calibration done one time when the `RF_CAL` sector is loaded with `blank.bin`?
* [`esp_init_data_default_v05.bin`](https://github.com/espressif/ESP8266_NONOS_SDK/tree/master/bin)
* `esp_init_data_default_v08.bin`
* [`phy_init_data` in RTOS SDK](https://github.com/espressif/ESP8266_RTOS_SDK/blob/7ab9602e72262c26f997150178819be57ef92d1b/components/esp8266/include/internal/phy_init_data.h#L29) (Note, this is `V05`.)

## WiFi Channel Regulatory Issues
This document alerts, for the need to block the operator from using some WiFi Channels. Each locale will have different regulatory requirements. eg. In the US the FCC only allows Channels 1 - 11. This is just the tip of the iceberg for this subject.
* [ESP8266 Wi-Fi Channel Selection Guidelines](https://www.espressif.com/sites/default/files/documentation/esp8266_wi-fi_channel_selection_guidelines_en.pdf)
* ESP8266 Phy Init Bin Parameter Configuration Guide
  * [7.2. Parameters for the TX Power Limits 7.2, Pages 10 & 11](https://www.espressif.com/sites/default/files/documentation/esp8266_phy_init_bin_parameter_configuration_guide_en.pdf#page10)

