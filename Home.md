### Welcome to the SatPI wiki!

SatPI is an SAT>IP server for linux, suitable for running on an Raspberry Pi, VU+, BeagleBone or any other linux box.

[![PayPal](https://img.shields.io/badge/donate-PayPal-blue.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=H9AX9N7HWSWXE&item_name=SatPI&item_number=SatPI&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted)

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