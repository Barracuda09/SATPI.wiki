- Here is an Cross Compiling Toolchain, I use for Vu+/GigaBlue Receivers (Broadcom CPU) it has MIPS and ARM cross-compiler:<br/>
    `https://github.com/Broadcom/stbgcc-6.3/releases`<br/>
    `https://github.com/Broadcom/stbgcc-8.3/releases`<br/>

- If you like to run it on an Enigma2 box **_(With the correct toolchain)_**, use:<br/>
    `source envARM.sh` -> _Only once, to enable build environment for ARM Broadcom cross-compiler_<br/>
    `source envMIPS.sh` -> _Only once, to enable build environment for MIPS Broadcom cross-compiler_<br/>
    `source envMIPSEL.sh` -> _Only once, to enable build environment for MIPSEL Broadcom cross-compiler_<br/>
    `make ENIGMA=yes` -> _Normal build with Enigma support_<br/>
    `make debug ENIGMA=yes` -> _Debug build with Enigma support_<br/><br/>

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
