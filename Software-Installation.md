
Installation steps depend on your host OS:
- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)

## Windows

Greaseweazle is packaged as a Windows executable, hence there are no
extra application components to download or install. Simply
[download](Download-Host-Tools) the Greaseweazle host software, unzip,
and run it in place from a CMD window.

Greaseweazle uses Microsoft's **usbser.sys** device driver. The steps
to install the driver depend on your Windows OS version.

**Windows 10 & 11:** The correct driver is automatically installed.

**Windows 8.1:** The driver must be manually installed as follows:
1. Download and install [**Zadig**][zadig]
2. Connect Greaseweazle via USB
3. Start Zadig
4. Select "*List all devices*" from the Options pull-down menu
5. Select "*Greaseweazle*" in the dropdown list
6. Select "*USB Serial (CDC)*" as the driver
7. Select "*Install driver*" or "*Replace driver*"

From now on Greaseweazle will automatically appear as a **COM** device
(typically **COM3**). To test correct connection to Greaseweazle hardware:
```
gw info
```

After installing the Greaseweazle command-line tools, you may be interested
in a Windows GUI wrapper. There are two available, maintained by third parties:
- [FluxMyFluffyFloppy][fmffgui] (Frank Bopple)
- [GreaseweazleGUI][ggui] (Don Mankin)

## macOS

Greaseweazle tools are installed as a Python 3 package from the command line.

To install Python 3 and Xcode tools:
```
$ xcode-select --install
$ brew install python@3.10
$ python3 -m pip install setuptools_scm
```

To install the latest Greaseweazle release into a Python 3 environment:
```
$ python3 -m pip install git+https://github.com/keirf/greaseweazle@latest
```

Alternatively, [download](Download-Host-Tools) and install the zip:
```
$ python3 -m pip install greaseweazle-1.16.2.zip
```

Or [download](Download-Host-Tools), unzip, and then install from the
unzipped folder:
```
$ cd greaseweazle-1.16.2 && python3 -m pip install .
```

When you connect Greaseweazle it will automatically appear as a
**/dev/cu.usbmodem** device.

To test correct connection to Greaseweazle hardware:
```
$ gw info
```

## Linux

Greaseweazle tools are installed as a Python 3 package from the command line.
You may install to your [system-wide Python](#system-wide-python-installation)
or to a [local virtual environment](#virtual-environment-installation).
The latter is required by recent versions of Debian and its derivatives,
or if your system-wide Python is older than v3.8.

To make the Greaseweazle device accessible as a normal user, and to
avoid conflicts with ModemManager under Ubuntu Linux, you need
to add some udev rules (included in the
[release download](Download-Host-Tools)):
```
$ sudo cp scripts/49-greaseweazle.rules /etc/udev/rules.d/.
$ sudo udevadm control --reload-rules && udevadm trigger
```

When you connect Greaseweazle it will automatically appear as a
**/dev/ttyACM** device (typically **/dev/ttyACM0**). To test correct
connection to Greaseweazle hardware (after installing the Greaseweazle
software package):
```
$ gw info
```

If you install the Ubuntu udev rules, Greaseweazle should also appear
as **/dev/greaseweazle** (this is a symlink to the correct ttyACM device).

### System-wide Python installation

To install Python 3 and C compiler on Ubuntu and other Debian-derived Linux:
```
$ sudo apt install gcc python3-pip python3-dev
$ python3 -m pip install setuptools_scm
```

To install the latest Greaseweazle release into a Python 3 environment:
```
$ python3 -m pip install git+https://github.com/keirf/greaseweazle@latest
```

Alternatively, [download](Download-Host-Tools) and install the zip:
```
$ python3 -m pip install greaseweazle-1.16.2.zip
```

### Virtual environment installation

To install a Python 3 virtual environment:
```
$ sudo apt install gcc python3-full
$ python3 -m venv path/to/venv
```

To install the latest Greaseweazle release into the virtual environment:
```
$ path/to/venv/bin/python -m pip install git+https://github.com/keirf/greaseweazle@latest
```

Alternatively, [download](Download-Host-Tools) and install the zip:
```
$ path/to/venv/bin/python -m pip install greaseweazle-1.16.2.zip
```

You can now access the Greaseweazle tool on the Python binary path:
```
$ path/to/venv/bin/gw info
```

[fmffgui]: https://github.com/FrankieTheFluff/FluxMyFluffyFloppy
[ggui]: https://desertsagesolutions.com/greaseweazlegui
[bitarray]: https://www.lfd.uci.edu/~gohlke/pythonlibs/#bitarray
[zadig]: https://zadig.akeo.ie/
