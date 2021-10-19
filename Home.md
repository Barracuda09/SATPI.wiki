### Welcome to the SatPI wiki!

SatPI is an SAT>IP server for linux, suitable for running on an Raspberry Pi, VU+, BeagleBone or any other linux box.

Currently supporting:
- DVB-S(2), DVB-T(2) and DVB-C
- Web Interface for monitoring and configuring
- Transform for example DVB-S(2) requests to DVB-C 
- RTP/AVP over UDP and TCP
- Decrypting of channels via DVB-API protocol implemented by OSCam, therefore you need the dvbcsa library and an official subscription
- FILE input, reading from an TS File
- STREAMER input, reading from an multicast/unicast input
- CHILDPIPE input, reading from an PIPE input for example wget

Work in Progress:
- DVB-CI support (Help with coding is highly appreciated), for implementation use: DVBCA=yes

***