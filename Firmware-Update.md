In general it is a very good idea to use matching versions of the
Greaseweazle device firmware and host-side control tools. Fortunately
it is very easy to update the firmware when you download a new version
of Greaseweazle.
Specific steps depend on your Greaseweazle board type:
- [**STM32F103 (Blue Pill)**](#stm32f103-blue-pill)
- [**STM32F730**](#stm32f730)

## STM32F103 (Blue Pill)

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

## STM32F730

Firmware update requires no hardware jumper. Simply run the update command
on your host PC, for example:
```
 # python gw.py update Greaseweazle-v1.0.upd COM3
```

In the unlikely event that your Greaseweazle is not recognised by your
PC, or otherwise fails to accept the update command, you can force
Greaseweazle into update mode:
- Disconnect USB
- Place a jumper across the **TXO/RXI** pins of the **UART** header
- Connect to USB
- Run the update command
- Disconnect USB and remove the jumper
