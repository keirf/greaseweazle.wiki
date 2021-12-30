
### Sector Image Types

Supported for read and write, with automatic verification:
- ADF (Commodore Amiga, 880k and 1760k; Acorn ADFS)
- ADS, ADM, ADL (Acorn ADFS)
- DSD, SSD (Acorn DFS)
- D81 (Commodore 64 1581)
- IMG, IMA (IBM MFM Raw Sector)
- SF7 (Sega SF-7000)
- ST (Atari ST)

### Write-Only Image Types

Write-only (existing image to disk), with automatic verification:
- DSK (Amstrad CPC, Spectrum +3, Sam Coupe, Microbee)
- IPF (Universal 'Golden Image' Format)

### Raw Image Types

Universal raw image types supported for read and write, no automatic
verification:
- HFE (Raw Bitcells)
- Kryoflux (Raw Flux)
- SCP (Raw Flux)

These can be used or analysed in several ways:
- WinUAE, FS-UAE (Universal Amiga Emulator): Directly support SCP files
- [Disk-Utilities][du]: A command-line analyser and transcoder
- [HxC Software][hs]: A GUI visualiser, analyser and transcoder

[du]: https://github.com/keirf/Disk-Utilities/blob/master/README.md
[hs]: https://hxc2001.com/download/floppy_drive_emulator/HxCFloppyEmulator_soft.zip
