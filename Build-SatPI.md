- **Always Update the Web folder on your device as well, because it may contain new features** 
- To build SatPI just run these commands:<br/>
    `git clone https://github.com/Barracuda09/SATPI.git`<br/>
    `cd satpi/`<br/>
    `make`<br/>

- See some new commits/changes you need, rebuild with:<br/>
    `cd satpi`<br/>
    `git pull`<br/>
    `make`<br/>

- If you need to make a debug version to help with testing, use:<br/>
    `make debug`<br/>

- If you need to clean the project (because there was something wrong), use:<br/>
    `make clean`<br/>

- If you like to try OSCam with DVBAPI(ICAM), use:<br/>
    `make LIBDVBCSA=yes` -> _Normal build with DVBAPI(ICAM) support_<br/>
    `make debug LIBDVBCSA=yes` -> _Debug build with DVBAPI(ICAM) support_<br/>
     -> **ICAM requires custom libvdbcsa** 

- [Create SatPI package for Ubuntu/Debian](https://github.com/Barracuda09/SATPI/wiki/08.-Create-SatPI-package-for-Ubuntu-or-Debian)

- [Cross Compiling SatPI](https://github.com/Barracuda09/SATPI/wiki/Cross-Compiling-SatPI)

- If you like to build the documentation, use:<br/>
    `make docu   (!! you need Doxygen and Graphviz/dot !!)`<br/>

***