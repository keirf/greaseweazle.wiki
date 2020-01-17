In general it is a very good idea to use matching versions of the
Greaseweazle device firmware and host-side control tools. Fortunately
it is very easy to update the firmware when you download a new version
of Greaseweazle.
Specific steps depend on your Greaseweazle model: [**F1**](#f1)
or [**F7**](#f7).

## F1

Before connecting Greaseweazle F1 to your host PC, install a jumper across
**GND** and **DCLK** pins on the 4-pin header situated at one end of the
Blue Pill board, as indicated in the following diagram.

![Jumper connection diagram](assets/update_jumper.jpg)

When you connect Greaseweazle it will now run its built-in
**Update Bootloader**. You can update the firmware to the latest
version from the host PC:
```
 # python gw.py update Greaseweazle-v1.0.upd COM3
```

On report of successful update you should disconnect Greaseweazle
and then remove the Programming Jumper (**DCLK**-**GND**).

[hires]: https://github.com/keirf/Greaseweazle/wiki/assets/dupont.jpg

## F7

Firmware update requires no hardware jumper. Simply run the update command
on your host PC, for example:
```
 # python gw.py update Greaseweazle-v1.0.upd COM3
```

In the unlikely event that your Greaseweazle F7 is not recognised by your
PC, or otherwise fails to accept the update command, you can force
Greaseweazle into update mode:
- Disconnect USB
- Place a jumper across the **TXO/RXI** pins of the **UART** header
- Connect to USB
- Run the update command
- Disconnect USB and remove the jumper
