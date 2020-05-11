
Greaseweazle optionally supports reading IPF image files via the CAPS/SPS
library, which must be installed in your Greaseweazle folder, or in a
standard system location.

The library should be downloaded from the [SPS website][sps].

Please note that the library supports *read-only* access to IPF images: it
is not possible to create new IPF image files.

## Linux

Download version 4.2 for Linux i686 (32-bit) or x64 (64-bit) as appropriate.
The file `libcapsimage.so.4.2` must be placed in the Greaseweazle folder, or
in a standard system-wide location. To install system-wide, for example
(as root):
```
 # cp libcapsimage.so.4.2 /usr/lib
 # ldconfig
```

## Windows

Download version 4.2 or 5.1 for Windows. The 32-bit version is usually
correct, even for 64-bit Windows, as the default Python installer is 32-bit.

Now copy `CAPSImg.dll` to the Greaseweazle folder, or to
`SYS:\Windows\system32`.

## Mac OS

Download version 4.2 for Mac OS X. Copy the `CAPSImage.framework` folder to the
Greaseweazle folder, or to `/Library/Frameworks`.

When you first attempt to use the library you may see a dialog appear stating
*"CAPSImage.framework" cannot be opened because the developer cannot be
verified*. In this case:
1. Press **Cancel**
2. Run **Setting** -> **Security**. Click on **Allow Anyway**.
3. Run Greaseweazle again. If the dialog reappears, click **Open**.

[sps]: http://softpres.org/download