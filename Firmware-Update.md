In general it is a very good idea to use matching versions of the
Greaseweazle device firmware and host-side control tools. Fortunately
it is very easy to update the firmware when you download a new version
of Greaseweazle.

Before connecting Greaseweazle to your host PC, install a jumper across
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
