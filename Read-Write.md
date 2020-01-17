
Instructions here apply to Windows. See
[Software Installation](Software-Installation) for how to run the control
program on Mac and Linux.

Greaseweazle reads and writes SCP image files. These can be used or
analysed in several ways:
- WinUAE, FS-UAE (Universal Amiga Emulator): Directly support SCP files
- [Disk-Utilities][du]: A command-line analyser and transcoder
- [HxC Software][hs]: A GUI visualiser, analyser and transcoder

## Reading a Disk

Default 80-cylinder disk:
```
 # python gw.py read mydisk.scp COM3
```

To read a 40-cylinder single-sided disk:
```
 # python gw.py read --ecyl=39 --single-sided mydisk.scp COM3
```

## Writing a Disk

As above but change the command `read` to `write`. In addition, if writing
an SCP image, you probably want to use the option `--adjust-speed` which
adjusts track timings to fit the exact motor speed of the drive you
are writing to.

[du]: https://github.com/keirf/Disk-Utilities/blob/master/README.md
[hs]: https://hxc2001.com/download/floppy_drive_emulator/HxCFloppyEmulator_soft.zip

