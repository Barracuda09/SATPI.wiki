- Here is an Cross Compiling Toolchain, I use for Vu+/GigaBlue Receivers (Broadcom CPU) it has MIPS, MIPSEL and ARM cross-compiler:<br/>
    `https://github.com/Broadcom/stbgcc-6.3/releases`<br/>
    `https://github.com/Broadcom/stbgcc-8.3/releases`<br/>
  _It should be unpacket it in `~/vu/opt/` on your build environment, because the envARM.sh uses this path_<br/><br/>

- To setup (with above toolchain) the Cross Compile environment for the correct CPU, use one of these in a terminal:<br/>
    - `source envARM.sh` -> _Only once, to enable build environment for ARM Broadcom cross-compiler_<br/>
      - `source envARM.sh gcc12` -> _To use ARM GCC 12 cross-compiler_<br>

    - `source envMIPS.sh` -> _Only once, to enable build environment for MIPS Broadcom cross-compiler_<br/>
    - `source envMIPSEL.sh` -> _Only once, to enable build environment for MIPSEL Broadcom cross-compiler_<br/><br/>

- To run SatPI on Enigma2 you can use:<br/>
    `make ENIGMA=yes` -> _Normal build with Enigma support_<br/>
    `make debug ENIGMA=yes` -> _Debug build with Enigma support_<br/><br/>

- Cross Compiling with DVBCSA, then copy these files to your build environment for example ARM:<br/>
    - The header file `dvbcsa.h` needs to go here:<br/>
      `~/vu/opt/toolchains/stbgcc-8.3-0.4/arm-unknown-linux-gnueabihf/include/c++/8.3.0/dvbcsa/dvbcsa.h`<br/>
    - Find on the receiver `/usr/lib/libdvbcsa.so.1.0.1` and just copy and rename it to:<br/>
      `~/vu/opt/toolchains/stbgcc-8.3-0.4/arm-unknown-linux-gnueabihf/lib/libdvbcsa.so`<br/>
    - You can install `libdvbcsa` package in (OpenATV or Teamblue) with:<br/>
      `opkg install libdvbcsa`<br/>
    - If you use MIPS or MIPSEL you need to copy the files to the appropriate directory for that compiler<br/><br/>

- For Cross Compiling if there is no specific toolchain, here are some tips you can try _**(I did not try this myself)**_:<br/>
    - get the sys root like headers and libraries for your device and copy it to dir<br/>
    `export INCLUDES=--sysroot=dir`<br/>
    - for pointing to a different compiler for your device<br/>
    `export CXXPREFIX=arm-linux-gnueabihf-`<br/>
    `export CXXSUFFIX=`<br/>
    - To buils just run (Or some other build you like)<br/>
    `make debug`<br/>
