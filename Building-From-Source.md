This project is cross-compiled on an x86 Ubuntu Linux system. However
other similar Linux-base systems (or a Linux virtual environment on
another OS) can likely be made to work quite easily.

The following instructions apply specifically to **Ubuntu 20.04**. You can
see them applied in practice in Greaseweazle's [CI workflow file][ci].

To install the prerequisites:
```
$ sudo apt install git gcc-arm-none-eabi python3-pip srecord stm32flash zip
$ python3 -m pip install --user bitarray crcmod pyserial requests
```

### Firmware

To build the Greaseweazle firmware, producing a distribution folder and zip
archive:
```
$ git clone https://github.com/keirf/greaseweazle-firmware.git
$ cd greaseweazle-firmware
$ make dist
```

If you wish to build firmware incrementally, for example for development
testing, then you must specify which Greaseweazle model you wish to
build for (F1, F7, or V4 lines):
```
$ make mcu=stm32f1
$ make mcu=stm32f7
$ make mcu=at32f4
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
$ make mcu=stm32f7 debug=y ocd
```

### Host Tools

To build the Greaseweazle firmware, producing a distribution folder and zip
archive:
```
$ git clone https://github.com/keirf/greaseweazle.git
$ cd greaseweazle
$ make dist
```

[ci]: https://github.com/keirf/greaseweazle/blob/master/.github/workflows/ci.yml
