- **Always Update the Web folder on your device as well, because it may contain new features** 
- To build SatPI just run these commands:<br/>
    `git clone git://github.com/Barracuda09/satpi.git`<br/>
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

- [Create SatPI package for Ubuntu/Debian](https://github.com/Barracuda09/SATPI/wiki/08.-Create-SatPI-package-for-Ubuntu-or-Debian)

- If you like to run it on an Enigma2 box **_(With the correct toolchain)_**, use:<br/>
    `source envARM.sh` -> _Only once, to enable build environment for ARM Broadcom cross-compiler_<br/>
    `source envMIPS.sh` -> _Only once, to enable build environment for MIPS Broadcom cross-compiler_<br/>
    `source envMIPSEL.sh` -> _Only once, to enable build environment for MIPSEL Broadcom cross-compiler_<br/>
    `make ENIGMA=yes` -> _Normal build with Enigma support_<br/>
    `make debug ENIGMA=yes` -> _Debug build with Enigma support_<br/><br/>

- Here is an Cross Compiling Toolchain, I use for Vu+/GigaBlue Receivers (Broadcom CPU) it has MIPS and ARM cross-compiler:<br/>
    `https://github.com/Broadcom/stbgcc-6.3/releases`<br/>
    `https://github.com/Broadcom/stbgcc-8.3/releases`<br/>

- For Cross Compiling if there is no specific toolchain, here are some tips you can try _**(I did not try this myself)**_:<br/>
    - get the sys root like headers and libraries for your device and copy it to dir<br/>
    `export INCLUDES=--sysroot=dir`<br/>
    - for pointing to a different compiler for your device<br/>
    `export CXXPREFIX=arm-linux-gnueabihf-`<br/>
    `export CXXSUFFIX=`<br/>
    - To buils just run (Or some other build you like)<br/>
    `make debug`<br/>

- If you like to build the documentation, use:<br/>
    `make docu   (!! you need Doxygen and Graphviz/dot !!)`<br/>

***