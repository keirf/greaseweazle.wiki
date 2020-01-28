
**NOTE: If you received a pre-assembled adapter then
you can skip straight to [Hardware Connection](Hardware-Connection).**

- [Parts List](#parts-list)
- [Firmware Programming](#firmware-programming)
- [Assembly](#assembly)

## Parts List

Directly connecting a "Blue Pill" to your floppy drive requires the
following parts:
- STM32 "Blue Pill" board
- Adapter PCB
- 2.54mm-pitch Male Header Pins
- 4 x 0805 1k resistors (optional)
- 1 x 0805 1.5k resistor (optional)

The "Blue Pill" is available very cheaply from many Chinese Ebay
sellers for less than £2 including postage. The best search term is
"*STM32F103C8T6 board*", sorted by lowest price first, and look for a
board identical to below.

**UPDATE**: Please be aware of [fake STM32 chips](STM32-Fakes) flooding
the Chinese market. You may be advised to use a local source for your
Blue Pill: For example, in UK they can be purchased for £3-4, you can more
easily question a local seller, and you have wasted much less time if
your chip does turn out to be fake.

![STM32 Blue Pill](assets/bluepill.jpg)

To source an adapter PCB, ask on the [Facebook group page][facebook].
Two types are available: One for 34-pin PC-compatible floppy drives, the
other for 26-pin 3-inch Amstrad drives (used in CPC and Spectrum +3).

![STM32 Blue Pill Adapters](assets/adapter_rev1/00_bare_pcbs.jpg)

Alternatively you can have the PCBs made yourself:

**DirtyPCBs:** The simplest method, using a [direct purchase
link][dirtypcbs] and costing approximately $25 in total. Once the
design is added to your cart, be sure to increase the *Size* to
*10x10*, or your order will be rejected! You can also choose *Color*,
and optionally increase *Thickness* to *1.6mm* without increasing
purchase cost. Your order will yield 10 PCBs, each containing 4 PC
34-pin adapters and 1 Amstrad 26-pin adapter: 50 in total!

**Custom order (Gerbers):** The Gerber sources for the 10x10cm panel
as in the above DirtyPCBs store link can be downloaded
[here](assets/adapter_rev1/F1_10x10_Gerbers.zip).

**Custom order (KiCad):** The original KiCad PCB design is available in my
[PCB Projects git repository][pcbprojects]. The single-board PC design
is available under *greaseweazle/*, the Amstrad design under *gw-26/*, and
the five-to-a-panel design (as in the DirtyPCBs store link) is under
*panels/GW*. You will need to use KiCad to generate Gerbers.

## Firmware Programming

Before programming your Blue Pill board you should solder the supplied
header pins as shown. Note that pins A9 and A10 point **upwards** so that
they remain accessible after the adapter is assembled!

![STM32 Blue Pill Headers](assets/adapter_rev1/04_pill_headers.jpg)

Please see the [Firmware Programming page](Firmware-Programming) for
further instructions.

After initial programming and adapter assembly, you can fully reprogram
your Greaseweazle in future by connecting your serial programmer as below.
Please note that you must connect to the 3.3v pin of your serial programmer
in this case, as you are bypassing the Blue Pill's voltage regulator.
Connecting to 5v power will kill your Greaseweazle! Most users will never
need to connect in this way, and will use the simpler
[Firmware Update](Firmware-Update) method.

![STM32 Future Programming](assets/adapter_rev1/07_pill_programming.jpg)

## Assembly

First, solder the optional 0805 resistors to the adapter PCB. The four 1k
resistors are highly recommended, and must be installed as a complete set
of four, or else omitted entirely.

![Blue Pill resistors](assets/adapter_rev1/01_resistors.jpg)

The 1.5k resistor is placed at the location marked **USBPU** and replaces
R10 on the Blue Pill: You **must** remove R10 if you install this resistor.
An easy method is to add solder to both sides of R10, and then alternate
your soldering iron from side to side while applying light sideways pressure
with tweezers until the resistor moves.

![Blue Pill R10](assets/adapter_rev1/02_r10_removed.jpg)

Next you must solder male header pins to the floppy and power headers
(note that the power header is omitted on the Amstrad adapter). On the
PC adapter board I recommend that you remove header pin 5, as in the
picture below. This picture also illustrates use of a Berg power
connector in place of 1x4 header pins.

![Adapter Headers](assets/adapter_rev1/03_floppy_headers.jpg)

Now solder the Blue Pill to the adapter board. You will already have soldered
the supplied header pins to the Blue Pill, as described in the
[Firmware Programming](#firmware-programming) section. Be careful to install
your Blue Pill the right way round (the USB end is marked on the adapter),
on the correct side of the adapter, and make sure R10 is removed first if
you have installed USBPU on the adapter!

![Adapter Blue Pill](assets/adapter_rev1/05_pill_soldered_inuse.jpg)

Note that the jumper at A9-A10 is simply to protect those pins from damage
or shorting on metal surfaces. The jumper on the 4-pin header is the
Firmware Update jumper and is moved one location sideways to enter
[Firmware Update mode](Firmware-Update): In normal operation it can be stored
as illustrated, or omitted entirely.

Note also that the boot jumpers are both set to 0. This causes the
Greaseweazle firmware to run at power on.

[facebook]: https://www.facebook.com/groups/greaseweazle/
[dirtypcbs]: https://dirtypcbs.com/store/designer/details/keirfraser/6387/greaseweazle-rev-1-panel
[pcbprojects]: https://github.com/keirf/PCB-Projects
