
- ADF (Commodore Amiga)
- D81 (Commodore 64 1581)
- DSK (Amstrad CPC, Spectrum +3, Sam Coupe, Microbee)
- IMG, IMA (IBM MFM Raw Sector)
- ST (Atari ST)
- SCP, HFE (Universal)

### SCP, HFE

Reads and writes SCP and HFE raw image files. These can be
used or analysed in several ways:
- WinUAE, FS-UAE (Universal Amiga Emulator): Directly support SCP files
- [Disk-Utilities][du]: A command-line analyser and transcoder
- [HxC Software][hs]: A GUI visualiser, analyser and transcoder

### Amiga ADF

Reads and writes AmigaDOS ADF image files (with automatic
verification and retry).

### DSK (Amstrad CPC)

Only supported for writing existing images to disk (with automatic
verification and retry).

### IMG, IMA

Sector image format. Track geometry is specified to read and write commands
via the `--format=` option.

### IPF

Writes IPF image files to disk (it is not currently possible to create an IPF).

[du]: https://github.com/keirf/Disk-Utilities/blob/master/README.md
[hs]: https://hxc2001.com/download/floppy_drive_emulator/HxCFloppyEmulator_soft.zip
