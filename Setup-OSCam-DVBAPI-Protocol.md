If you like to try OSCam DVBAPI use (Requires dvbcsa library):

    make debug LIBDVBCSA=yes

You have to go to http://ip.of.your.box:8875 and find the 'Configure' page
to setup the connection with OSCam.<br>
**Press 'Enter' to save/confirm the values.**

Recommended OSCam version is `r11704` and use these api settings:
```
[dvbapi]
enabled = 1
au = 1
pmt_mode = 4
listen_port = 15012
user = TEST
read_sdt = 2
boxtype = pc
```


If you see any issues please report this to me.

Thanks for testing!
***
**If you do not see this page, SatPI is not compiled with:<br> `make LIBDVBCSA=yes ICAM=yes`**
---
![](https://user-images.githubusercontent.com/6542445/110858103-f7082980-82b9-11eb-9c98-398d08ae62bc.png)
