
- [Overview](#overview)
- [Features](#features)
- [Gallery](#gallery)
- [Design Files & Ready-Made Boards](#design-files--ready-made-boards)
- [Previous Models](#previous-models)

## Overview

There are two broad categories of Greaseweazle:
- **Greaseweazle F1**: Based on the STM32F103 MCU and the "Blue Pill"
development board.
- **Greaseweazle F7**: Based on the STM32F730 MCU and a fully custom PCB,
available in a range of models.

## Features

**Feature** | F1   | F1 Plus | F7 Plus | V4 | F7 Lightning Plus 
------------|------|---------|---------|---------|-------
Jumperless Update |    | Yes | Yes | Yes | Yes
Multiple Drives  |     | Yes | Yes | Yes | Yes 
Write-Protect Jumper | | Yes | Yes | Yes | Yes
Buffered Outputs |     | Yes | Yes | Yes | Yes 
High-Speed USB   |     |     |     |     | Yes 
12v Power        |     | Yes | Yes |     | Yes 
Flippy Drive     |     | Yes |     | Yes | Yes
Disk Change Detect |   | Yes |     | Yes | Yes
User Outputs | 1 | 3 | 2 | 3 | 3

**Multiple Drives:** Allows simultaneous connection
to two PC, or three Shugart, drives on a single ribbon cable. Useful for
cased installations.

**Write-Protect Jumper:** Physically disables write capability, making it
impossible to accidentally overwrite disks during preservation.

**Buffered Outputs:** Higher (40mA) output drive capability, needed for
older floppy drives with strong input pull-ups (resistance <1kOhm).

**High-Speed USB:** 480Mbps bus transfer rate, compared with 12Mbps on
Full-Speed models. Provides greater bandwidth headroom and future
expandability. Not needed for floppy disks up to High Density data rates
(eg 1.44MB PC disks).

**12v Power:** Allows board and drive to be powered from a single 12v
power brick. These models are the only ones to directly support drives
requiring a 12v supply; other models require such drives to be separately
powered.

**Flippy Drive:** Supports [flippy-modded][fmyt] Panasonic drives for reading
5.25" *flippy disks* in a single pass. 

**Disk Change Detect:** Allows disk change signal to be monitored at floppy
interface pin 34. Used by projects such as Rob Smith's
[WinUAE Greaseweazle integration][rsmith].

**User Outputs:** User-configurable outputs. Useful for non-standard
control signals such as *reduced write current* (8" drives).

## Gallery

Model | Picture
------|--------
F1 | ![F1](assets/gallery/f1.jpg)
F7 Plus | ![F7 Plus](assets/gallery/f7_plus.jpg)
F7 Lightning Plus | ![F7 Lightning Plus](assets/gallery/f7_lightning_plus.jpg)
V4 | ![V4](assets/gallery/V4.jpg)

## Design Files & Ready-Made Boards

- **F1, F7 v3, F7 Lightning Plus:**
  - Design files: [Wiki page](Hardware-Assembly)
  - Purchase: Available from me via email or [Facebook][facebook]
- **F1 Plus:** Created by Monideth Pen
  - Design files: [Github][f1plusdiy]
- **F7 Plus:** Created by Ant Goffart
  - Design files: [Github][f7plusdiy]
  - Purchase: Available from Ant via [SellMyRetro.com][f7plusbuy]

Design files are free for you to create your own boards. Hence you may also
find third party sellers on sites such as Ebay.

## Previous Models

These models are no longer available, but continue to be supported
by the Greaseweazle software. [Design files](Hardware-Assembly) are
available for DIY makers.

**Feature** | F7 v1 | F7 v2 | F7 v3 | F7 Lightning | F7 Slim<sup>1</sup>
------------|-------|-------|-------|--------------|--------------------
Jumperless Update | Yes | Yes | Yes | Yes | Yes
Multiple Drives  | Yes | Yes | Yes | Yes | 
Write-Protect Jumper |     | Yes | Yes | Yes | Yes
Buffered Outputs |     | | Yes | Yes | 
High-Speed USB   |     | | | Yes | 
12v Power | | | | |
Flippy Drive | | | Yes | | 
Disk Change Detect | | | Yes | | 
User Outputs | 1 | 3 | 3 | 3 | 0
1. F7 Slim has 26-pin FFC connector, supporting slim-line 3.5-inch
laptop/embedded drives.

Model | Picture
------|--------
F7 v1 | ![F7 v1](assets/gallery/f7_v1.jpg)
F7 v2 | ![F7 v2](assets/gallery/f7_v2.jpg)
F7 v3 | ![F7 v3](assets/gallery/f7_v3.jpg)
F7 Lightning | ![F7 Lightning](assets/gallery/f7_lightning.jpg)
F7 Slim | ![F7 Slim](assets/gallery/f7_slim.jpg)

[fmyt]: https://www.youtube.com/watch?v=WcqluH7dEj4
[rsmith]: https://amiga.robsmithdev.co.uk/winuae
[facebook]: https://www.facebook.com/groups/greaseweazle/
[f1plusdiy]: https://github.com/solarmon/Greaseweazle
[f7plusdiy]: https://github.com/aerobaticant/Greaseweazle-F7-Plus
[f7plusbuy]: https://sellmyretro.com/offer/details/43881
