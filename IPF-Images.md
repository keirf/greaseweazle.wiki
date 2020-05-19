
Greaseweazle optionally supports reading IPF image files via the CAPS/SPS
library, which must be installed in your Greaseweazle folder, or in a
standard system location.

The library should be downloaded from the [SPS website][sps].

Please note that the library supports *read-only* access to IPF images: it
is not possible to create new IPF image files.

## Windows

Download version 4.2 for 32-bit Windows ([ipflib42_w32.zip][sps-w32]).

Copy `CAPSImg.dll` to the Greaseweazle folder, or to
`SYS:\Windows\system32`.

## Mac OS

Download version 4.2 for Mac OS X
([ipflib42_macosx-universal.dmg.zip][sps-mac]).

Copy the `CAPSImage.framework` folder to the Greaseweazle folder, or
to `/Library/Frameworks`.

When you first attempt to use the library you may see a dialog appear stating
*"CAPSImage.framework" cannot be opened because the developer cannot be
verified*. In this case:
1. Press **Cancel**
2. Run **Setting** -> **Security**. Click on **Allow Anyway**.
3. Run Greaseweazle again. If the dialog reappears, click **Open**.

## Linux

Download version 4.2 for 32-bit ([ipflib42_linux-i686.tar.gz][sps-linux32])
or 64-bit ([ipflib42_linux-x86_64.tar.gz][sps-linux64]) Linux as appropriate.
The file `libcapsimage.so.4.2` must be placed in the Greaseweazle folder, or
in a standard system-wide location. To install system-wide, for example
(as root):
```
 # cp libcapsimage.so.4.2 /usr/lib
 # ldconfig
```

[sps]: http://softpres.org/download
[sps-w32]: http://softpres.org/_media/files:ipflib42_w32.zip
[sps-mac]: http://softpres.org/_media/files:ipflib42_macosx-universal.dmg.zip
[sps-linux32]: http://softpres.org/_media/files:ipflib42_linux-i686.tar.gz
[sps-linux64]: http://softpres.org/_media/files:ipflib42_linux-x86_64.tar.gz
