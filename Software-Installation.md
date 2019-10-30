
First [download](Downloads) Greaseweazle. These instructions assume
the download has been unzipped to the **Greaseweazle** folder.

The Greaseweazle control program requires Python v3 to be installed on
your host PC.
- [Linux](#linux)
- [Windows](#windows)
- [Mac OS](#mac-os)

## Linux

These instructions apply to Ubuntu:
```
 # sudo apt install python3
 # sudo pip3 install crcmod pyserial
```

Ubuntu runs a daemon called ModemManager which will attempt to connect
to Greaseweazle and probe it with modem commands. To avoid this,
and to make the Greaseweazle device accessible as a normal user, you need
to add some udev rules:
```
 # sudo cp Greaseweazle/scripts/49-greaseweazle.rules /etc/udev/rules.d/.
```

When you connect Greaseweazle it will automatically appear as a
**/dev/ttyACM** device (typically **/dev/ttyACM0**). To run the
Greaseweazle program, for example:
```
 # python3 Greaseweazle/gw.py read mydisk.scp /dev/ttyACM0
```

## Windows

Download and run the Python v3 installer. Be sure to tick the box to add
Python to your PATH. Then, in a Command Shell:
```
 # pip3 install crcmod pyserial
```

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

**Windows Vista and earlier (XP, 2000, ...):** Currently unsupported.
An INF file will be required to associate Greaseweazle with
**usbser.sys**. Contact me if you can help with development or testing.

From now on Greaseweazle will automatically appear as a **COM** device
(typically **COM3**). To run the Greaseweazle program, for example:
```
 # python Greaseweazle\gw.py read mydisk.scp COM3
```

## Mac OS

Download and run the Python v3 installer. Then, in a Terminal:
```
 # sudo pip3 install crcmod pyserial
```

When you connect Greaseweazle it will automatically appear as a
**/dev/cu.usbmodem** device.  To run the Greaseweazle program, for
example:
```
 # python3 Greaseweazle/gw.py read mydisk.scp /dev/cu.usbmodem1A13101
```

[zadig]: https://zadig.akeo.ie/
