**NOTE: If you have a pre-assembled Greaseweazle device, or a kit
with the STM chip pre-soldered, then it is already programmed and
you should skip this section!!**

**WARNING:** Do not connect to the Greaseweazle USB port during
programming. Greaseweazle is powered by your programmer:
bad things may happen if you simultaneously provide USB power.

Programming requires an ST-Link v2 programmer, clones of which are
available cheaply on Ebay. The clones are recommended over the
official programmer because they are much cheaper, and because they
also power the board during programming; the official programmer requires
the Greaseweazle to be powered separately.

![Example ST-Link v2 clone](assets/stlink-v2-clone.jpg)

Connect the programmer to the **DEBUG** header of the F7 board, or the
right-angle four-pin header of the Blue Pill board:

Programmer | Blue Pill | F7 DEBUG
-----------|-----------|----------------
SWCLK | DCL | CK
SWDIO | DIO | DIO
GND   | GND | GND
3.3V  | 3.3 | 3V3<sup>1</sup>
1. F7 PCB Rev 1: Pin is named VCC

**WARNING: Do not connect to the programmer's **5.0V** pin as you
will destroy your STM32 chip!**

**Windows:**
- Download the firmware zip file from [here](Download).
- Download and run the ST-Link software ([STSW-LINK004](https://www.st.com/en/development-tools/stsw-link004.html)).
- Connect your ST-Link programmer (**not** Greaseweazle!) to your Windows PC via USB.
- Click **Connect to the target** in the ST-Link software.
- Click **Open file**, naviugate to the **hex/** subfolder, and open the correct hex file for your board
  - **F1** hex file for Blue Pill, **F7** hex file for F7 boards
- Click **Program verify**

**MacOS / Linux:**
- Download the firmware zip file from [here](Download).
- Install [stlink](https://github.com/stlink-org/stlink): `brew install stlink`
- Connect your ST-Link programmer (**not** Greaseweazle!) to your Mac via USB.
- Identify the correct hex file for your board in the **hex/** subfolder
  - **F1** hex file for Blue Pill, **F7** hex file for F7 boards
- Write the file: `st-flash --reset --format ihex write filename`
- Ensure no errors were reported
