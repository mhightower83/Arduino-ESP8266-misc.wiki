# WiFi Packet Sniffers
* [Building sniffer on the basis of ESP32](https://hackmag.com/security/esp32-sniffer/) - Great overview of WiFi packets
   * [RFTool](https://github.com/Xarlan/RFtool)
* [ESP8266 Technical Reference, 14.1. Sniffer Introduction](https://www.espressif.com/sites/default/files/documentation/esp8266-technical_reference_en.pdf#page=106)

There are a few projects out there that use the ESP8266 and ESP32 for packet sniffing. These are the results of a quick search.
* [WiFiPcap](https://github.com/mhightower83/WiFiPcap) Stream WiFi packets encapsulated with PCAP to Wireshark. Uses the WiFi Promiscuous feature of the ESP32-S3 to capture and stream PCAP encapsulated packets to Wireshark through the USB CDC interface. 
  * My contribution to the list. Builds as an Arduino-ESP32 sketch. 
* [simple_sniffer](https://github.com/espressif/esp-idf/tree/master/examples/network/simple_sniffer) - Espressif ESP32 example. Not sure I can build it. `pcap.h` appears to be missing. Still may be a good reference.
  * `pcap.h` moved to [idf-extra-components](https://github.com/espressif/idf-extra-components/tree/master/pcap)
* [ESPProLib](https://github.com/RicardoOliveira/ESPProLib) - ESP8266 Promiscuous Library by Ricardo Oliveira
   * [FriendDetector by Ricardo Oliveira](https://github.com/RicardoOliveira/FriendDetector)
   * [FriendDetector](https://github.com/skickar/FriendDetector), [Blog - Detect When a Device Is Nearby with the ESP8266 Friend Detector](https://null-byte.wonderhowto.com/how-to/detect-when-device-is-nearby-with-esp8266-friend-detector-0188642/)
   * [ESP-Bug](https://github.com/AlexLynd/ESP-Bug) appears to build on FriendDetector switches on/off of Sniffer mode so it can POST to PHP server.
* [ESP8266 Sniffer, Update to Ray Burnette's Sniffer](https://www.hackster.io/kosme/esp8266-sniffer-9e4770)
* Stale - [ArduinoPcap](https://github.com/spacehuhn/ArduinoPcap), [Youtube](https://www.youtube.com/watch?v=3Ac6X6ZBQ0g) - Hint toward the ESP32 maybe having more complete packets. Interfaces to WireShark via serial.
* [PacketMonitor32](https://github.com/spacehuhn/PacketMonitor32#packetmonitor32) This one may be useful for WiFi congestion monitoring. However, this is not a pined project and the author does not appear attentive to inquiries. The hardware used may be unavailable. Needs some work to find libraries to support and port to the available hardware. The last update was 5 years ago. TODO: Look for a fork that is being maintained.
  * completed port to LilyGo T-Display
* [esp8266-simple-sniffer](https://github.com/n0w/esp8266-simple-sniffer), [Blog](https://carvesystems.com/news/writing-a-simple-esp8266-based-sniffer/)
* [016_wifi_sniffer](https://github.com/lpodkalicki/blog/tree/master/esp8266/016_wifi_sniffer), [Blog](https://blog.podkalicki.com/esp8266-wifi-sniffer/)
* [esp8266-sniffer](https://github.com/kalanda/esp8266-sniffer)
* ESP32 WiFi Sniffer - [MetalFace's Blog](https://metalfacesec.github.io/): [Part 1](https://metalfacesec.github.io/programming/security/2020/01/09/esp32-wifi-sniffer-part-1.html) and [Part 2](https://metalfacesec.github.io/programming/security/2020/01/10/esp32-wifi-sniffer-part-2.html)

Other references
* [Espressif's Non-OS SDK - 3.11. Sniffer Related APIs](https://www.espressif.com/sites/default/files/documentation/2c-esp8266_non_os_sdk_api_reference_en.pdf#page=103)
* [Identifying Channel Saturation in Wi-Fi Networks via Passive Monitoring of IEEE 802.11 Beacon Jitter](https://hal.science/hal-01656170/document)
* [802.11 Beacon Frame](https://mrncciew.com/2014/10/08/802-11-mgmt-beacon-frame/)
* [ieee802_11_defs.h](https://cs.android.com/android/platform/superproject/+/master:external/wpa_supplicant_8/src/common/ieee802_11_defs.h) from wpa_supplicant has a lot of useful defines.