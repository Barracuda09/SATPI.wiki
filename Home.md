### Welcome to the SatPI wiki!

SatPI is an SAT>IP server for linux, suitable for running on an Raspberry Pi, VU+, GigaBlue or any other linux box.

| PayPal | Github Sponsor Page |
|--------|--------------|
| [![PayPal](https://img.shields.io/badge/donate-PayPal-blue.svg)](https://www.paypal.com/donate/?business=H9AX9N7HWSWXE&no_recurring=0&item_name=If+you+use+and+like+SatPI%2C+please+consider+making+a+donation+for+my+effort+in+creating+it+and+make+it+beter.+Thanks%21&currency_code=EUR) | [Sponsor Me](https://github.com/sponsors/Barracuda09) |

Currently supporting:
- DVB-S(2), DVB-T(2) and DVB-C
- Web Interface for monitoring and configuring
- Transform for example DVB-S(2) requests to DVB-C 
- RTP/AVP and RTP/AVP/TCP streaming
- HTTP streaming
- Decrypting of channels via DVB-API protocol implemented by OSCam, therefore you need the dvbcsa library and an official subscription
- ICAM support needs an updated dvbcsa library
- Virtual tuners
  - FILE input, reading from an TS File
  - STREAMER input, reading from an multicast/unicast input
  - CHILDPIPE input, reading from an PIPE input for example wget and [childpipe-hdhomerun-example.sh](https://github.com/Barracuda09/SATPI/blob/master/scripts/childpipe-hdhomerun-example.sh) in combination with [mapping.m3u](https://github.com/Barracuda09/SATPI/blob/master/mapping.m3u)

Work in Progress:
- DVB-CI support (Help with coding is highly appreciated), for implementation use: DVBCA=yes

***