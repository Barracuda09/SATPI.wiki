- **Always Update the Web folder on your device as well, because it may contain new features** 
- To build SatPI just run these commands:<br/>
    `git clone https://github.com/Barracuda09/satpi.git`<br/>
    `cd satpi/`<br/>
    `make`<br/>

- For building/using special commits or branches, you can use:<br/>
    `git branch -f devtmp 9c4b71d` -> _will make a branch devtmp of commit 9c4b71d_<br/>
    `git checkout devtmp` -> _this will checkout devtmp_<br/>
    <br/>
    `git branch -a` -> _see all available branches_<br/>
    `git branch` -> _see on which branch you are working/building_<br/>
    `git checkout V1.6.2` -> _to checkout (switch to) branch 'V1.6.2'_<br/>

- See some new commits/changes you need, rebuild with:<br/>
    `cd satpi`<br/>
    `git pull`<br/>
    `make`<br/>

- If you need to make a debug version to help with testing, use:<br/>
    `make debug`<br/>

- If you need to clean the project (because there was something wrong), use:<br/>
    `make clean`<br/>

- If you like to try OSCam with DVBAPI, use:<br/>
    `make LIBDVBCSA=yes` -> _Normal build with DVBAPI support_<br/>
    `make debug LIBDVBCSA=yes` -> _Debug build with DVBAPI support_<br/>
    `make debug ENIGMA=yes LIBDVBCSA=yes ICAM=yes` -> _Normal build with DVBAPI and ICAM support_<br/>

- [Create SatPI package for Ubuntu/Debian](https://github.com/Barracuda09/SATPI/wiki/08.-Create-SatPI-package-for-Ubuntu-or-Debian)

- [Cross Compiling SatPI](https://github.com/Barracuda09/SATPI/wiki/Cross-Compiling-SatPI)

- If you like to build the documentation, use:<br/>
    `make docu   (!! you need Doxygen and Graphviz/dot !!)`<br/>

***