[![Latest release](https://img.shields.io/github/v/release/barracuda09/satpi?label=current%20version)](https://github.com/<eigenaar>/satpi/releases/latest)

### Welcome to the SatPI wiki!<br>
SatPI is an SAT>IP server for linux, suitable for running on an Raspberry Pi, VU+, GigaBlue or any other linux box.<br>

**Check your version** in the web GUI or via `satpi --version`. It is recommended to update to at least version 2.1.4; this version includes important security fixes
## Scope and Hardening

SatPI is meant for use in a **trusted home network**:
- The web interface HTTP, RTSP and SSDP have no authentication.
- Do not expose the HTTP or RTSP port to the internet. Restrict them with a
  firewall to hosts that you trust.
- SatPI often runs with high privileges on a set-top box, so treat every
  device that can reach its ports as trusted.

***

If you find this SAT>IP server useful, please consider making a donation for my effort in creating it.<br>
| PayPal | Github Sponsor Page |
|--------|--------------|
| [![PayPal](https://img.shields.io/badge/donate-PayPal-blue.svg)](https://www.paypal.com/donate/?business=H9AX9N7HWSWXE&no_recurring=0&item_name=If+you+use+and+like+SatPI%2C+please+consider+making+a+donation+for+my+effort+in+creating+it+and+make+it+beter.+Thanks%21&currency_code=EUR) | [Sponsor Me](https://github.com/sponsors/Barracuda09) |
***
Currently supporting:
- DVB-S(2), DVB-T(2) and DVB-C
- Web Interface for monitoring and configuring
- Transform for example DVB-S(2) requests to DVB-C 
- RTP/AVP and RTP/AVP/TCP streaming
- HTTP streaming
- RTP/AVP Multicast streaming [see howto](https://github.com/Barracuda09/SATPI/wiki/Setup-Multicast-stream-via-HTTP-request)
- Decrypting of channels via DVB-API protocol implemented by OSCam, therefore you need the dvbcsa library and an official subscription
- ICAM support needs an custom dvbcsa library
- Virtual tuners
  - FILE input, reading from an TS File
  - STREAMER input, reading from an multicast/unicast input
  - CHILDPIPE input, reading from an PIPE input for example wget and [childpipe-hdhomerun-example.sh](https://github.com/Barracuda09/SATPI/blob/master/scripts/childpipe-hdhomerun-example.sh) in combination with [mapping.m3u](https://github.com/Barracuda09/SATPI/blob/master/mapping.m3u)
***
Tested Programs:
- Tvheadend: this is a TV streaming server see [Howto](https://tvheadend.org)
- DVBviewer Lite Edition see [Satip Info](http://www.satip.info/products)
- Elgato Sat>IP App for Android
- VDR
- satip-client for Enigma2 boxes
- VLC see [Howto](http://satip.info/sites/satip/files/files/Microsoft%20Word%20-%20mini-howto_satip_with_vlc_v2.pdf)
***

Work in Progress:
- DVB-CI support (Help with coding is highly appreciated), for implementation use: DVBCA=yes

