This project is cross-compiled on an x86 Ubuntu Linux system. However
other similar Linux-base systems (or a Linux virtual environment on
another OS) can likely be made to work quite easily.

The Ubuntu package prerequisites include:
- git
- gcc-arm-none-eabi
- python3-pip
- srecord
- stm32flash
- zip

If the stm32flash package is unavailable on your system then it must
be downloaded from Sourceforge and built locally.

To install the prerequisites on Ubuntu:
```
 # sudo apt install git gcc-arm-none-eabi python3-pip srecord stm32flash zip
 # python3 -m pip install --user crcmod pyserial
```

To build the Greaseweazle firmware, producing a distribution folder and zip
archive:
```
 # git clone https://github.com/keirf/Greaseweazle.git
 # cd Greaseweazle
 # make dist
```

If you wish to build firmware incrementally, for example for development
testing, then you must specify which Greaseweazle model you wish to
build for (F1 or F7 line):
```
 # make stm32=f1
 # make stm32=f7
```

This will produce a HEX file for flashing to your Greaseweazle via
serial or ST-Link. The `serial` and `ocd` build targets may be
useful for automatically doing this on Linux, via
serial adapter or OpenOCD/ST-Link.

If you require debug logging over the serial line at 3Mbaud then
additionally specify `debug=y` when building.

For example, to build the F7 firmware with debug logging, and automatically
Flash an attached Greaseweazle via ST-Link and OpenOCD:
```
 # make stm32=f7 debug=y ocd
```
