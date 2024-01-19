**It is important to remember to press 'Enter' key after changing values to save your changes**
<br>
<br>
Test was performed with Enigma2 **not running** (headless) on the following devices:
- Vu+ Uno 4K with FBC Tuners _(DVB-S2 and DVB-C)_
- Vu+ Zero 4K _(DVB-S2X)_
- GigaBlue UHD Quad 4K with FBC-Tuner _(DVB-S2X)_


It is possible to install SatPI directly in OpenATV/TeamBlue images with:
- opkg update
- opkg install satpi
- See for more info [OpenATV HowTo](https://www.opena.tv/howtos/54527-satpi-satip-server-im-openatv-image.html)

To setup SAT>IP Client through vtuner(satipclient):
- Use a Universal LNB in Enigma when using vtuner to 'interface' between SatPI frontends. And setup the correct LNB in SatPI (see below)

To setup SatPI:
- In _Frontend_ Info page (see below image) you can enable or disable a frontend for use in SAT>IP.<br>
  - SatPI will check if a tuner is locked and try the next available tuner.<br>
  - SatPI will not use the Disabled tuners, so it leaves them for other processes.<br>
  - **IMPORTANT**: The enabled tuners in SatPI, need to be **disable** in **Enigma**.<br>
    Because Enigma does not check if tuners are usable, or locked by other processes, and therefor not go to next available tuner. So leave      the first tuners for Enigma to prevent this situation.
  - If there are no kabels connected to the physical tuner, you need to disable them in Enigma.<br>
- DVB-S2
  - [Setup-Unicable-and-JESS](https://github.com/Barracuda09/SATPI/wiki/Setup-Unicable-and-JESS)
  - [Setup-DVB-S2(X)-FBC-Tuners](https://github.com/Barracuda09/SATPI/wiki/Setup-DVB-S2(X)-FBC-Tuners)
  - [Setup the correct LOF for LNB](https://github.com/Barracuda09/SATPI/wiki/Setup-the-correct-LNB)
- DVB-C does not need any configuration
***
![image](https://user-images.githubusercontent.com/6542445/111830530-68655f00-88ee-11eb-9bf3-e1fd6a915213.png)
