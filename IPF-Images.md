
Greaseweazle optionally supports reading IPF image files via the CAPS/SPS
library, which must be installed in your Greaseweazle folder, or in a
standard system location.

On Windows the CAPS/SPS library is installed automatically alongside the
Greaseweazle executable. On other platforms the
library should be downloaded as described below.

Please note that the library supports *read-only* access to IPF images: it
is not possible to create new IPF image files.

## Windows

Installed automatically. No further steps required.

## macOS

**Intel:**
1. Download version 5.1 for Mac OS X on 64-bit Intel
([CAPSImg_5.1.3_macOS_x86-64.tar.xz][fsuae-macos]).
2. Copy the `CAPSImage.framework` folder to `/Library/Frameworks`.

**ARM64:**
1. Download version 5.1 for Mac OS X on ARM64
([CAPSImg_5.1.3_macOS_ARM64.tar.xz][fsuae-macos]).
2. Copy the `CAPSImg.framework` folder to `/Library/Frameworks`.

When you first attempt to use the library you may see a dialog appear stating
*"CAPSImage.framework" cannot be opened because the developer cannot be
verified*. In this case:
1. Press **Cancel**
2. Run **Setting** -> **Security**. Click on **Allow Anyway**.
3. Run Greaseweazle again. If the dialog reappears, click **Open**.

## Linux

Download version 5.1 for 64-bit Linux ([CAPSImg_5.1.3_Linux_x86-64.tar.xz][fsuae-linux]).
The file `capsimg.so` should be renamed and installed to a standard system-wide
location. For example (as root):
```
cp capsimg.so /usr/lib/libcapsimage.so.5
ldconfig
```
Alternatively set environment variable `LD_LIBRARY_PATH` to the location
of the library. For example, if the library is in the current working
directory:
```
mv capsimg.so libcapsimage.so.5
export LD_LIBRARY_PATH=`pwd`
```

[fsuae-linux]: https://fs-uae.net/download/linux
[fsuae-macos]: https://fs-uae.net/download/macos
