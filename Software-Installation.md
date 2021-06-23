
First [download](Downloads) Greaseweazle. These instructions assume
the download has been unzipped to the **Greaseweazle** folder.

Further steps depend on your host OS:
- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)

## Windows

Greaseweazle is packaged as a Windows executable, hence there are no
extra application components to download or install.

Greaseweazle uses Microsoft's **usbser.sys** device driver. The steps
to install the driver depend on your Windows OS version.

**Windows 10:** The correct driver is automatically installed.

**Windows 7 & 8:** The driver must be manually installed as follows:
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
Greaseweazle\gw info
```

After installing the Greaseweazle command-line tools, you may be interested
in a Windows GUI wrapper. There are two available, maintained by third parties:
- [FluxMyFluffyFloppy][fmffgui] (Frank Bopple)
- [GreaseweazleGUI][ggui] (Don Mankin)

## macOS

Download and run the Python v3 installer. Then, in a Terminal,
run the Greaseweazle tools setup script:
```
Greaseweazle/scripts/setup.sh
```

When you connect Greaseweazle it will automatically appear as a
**/dev/cu.usbmodem** device. To test correct connection to Greaseweazle
hardware:
```
Greaseweazle/gw info
```

**Big Sur (macOS v11.0):** The latest macOS release breaks older
versions of pyserial and you may need to upgrade:
```
python3 -m pip install --user --upgrade pyserial
```

## Linux

The Greaseweazle control program requires Python v3 to be installed.
For example, on Ubuntu:
```
sudo apt install gcc python3
```

Now run the Greaseweazle tools setup script:
```
Greaseweazle/scripts/setup.sh
```

To make the Greaseweazle device accessible as a normal user, and to
avoid conflicts with ModemManager under Ubuntu Linux, you need
to add some udev rules:
```
sudo cp Greaseweazle/scripts/49-greaseweazle.rules /etc/udev/rules.d/.
sudo udevadm control --reload-rules && udevadm trigger
```

When you connect Greaseweazle it will automatically appear as a
**/dev/ttyACM** device (typically **/dev/ttyACM0**). To test correct
connection to Greaseweazle hardware:
```
Greaseweazle/gw info
```

If you install the Ubuntu udev rules, Greaseweazle should also appear
as **/dev/greaseweazle** (this is a symlink to the correct ttyACM device).

[fmffgui]: https://www.dropbox.com/sh/nkbh6rybz73p8cy/AABYCyAZZTzMx4N2_j0qdjKUa?dl=0&lst
[ggui]: https://desertsagesolutions.com/greaseweazlegui
[bitarray]: https://www.lfd.uci.edu/~gohlke/pythonlibs/#bitarray
[zadig]: https://zadig.akeo.ie/
