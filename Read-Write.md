
## Basic Command Syntax

Type **gw -h** to see available commands and get started.

Subcommands also accept the **-h** option (eg. **gw read -h**)

## Support Image Types

### SCP, HFE

Reads and writes SCP and HFE raw image files. These can be
used or analysed in several ways:
- WinUAE, FS-UAE (Universal Amiga Emulator): Directly support SCP files
- [Disk-Utilities][du]: A command-line analyser and transcoder
- [HxC Software][hs]: A GUI visualiser, analyser and transcoder

### Amiga ADF

Reads and writes AmigaDOS ADF image files (with automatic
verification and retry).

### IPF

Writes IPF image files to disk (it is not currently possible to create an IPF).

## Specifying Tracks

The read, write and erase commands can all act on a specified set of
disk tracks. The format specifier is presented by **--track=** and can
contain any of the following elements:
- **c=\<set\>**: Set of cylinders to access
- **h=\<set\>**: Set of heads (sides) to access
- **step=[0-9]**: Number of head steps between cylinders (default 1)
- **h[01].off=[+-][0-9]**: Physical cylinders of the specified head are offset by the specified amount (used for flippy-modded 5.25" drives only!)

**\<set\>** is a comma-separated list of integers and integer ranges.

For example:
- `c=0-7,9-12:h=0-1`: Accesses both sides of cylinders 0-7 and 9-12.
- `c=0-39:h=0:step=2`: Read a single-sided 40-cyl disk in an 80-cyl drive.
- `c=0-39:h=0,1:step=2:h1.off=-8`: Read both sides of a C64 flippy disk in one pass.

[du]: https://github.com/keirf/Disk-Utilities/blob/master/README.md
[hs]: https://hxc2001.com/download/floppy_drive_emulator/HxCFloppyEmulator_soft.zip

