**NOTE: If you have a pre-assembled Greaseweazle device then it
is already programmed and you should skip this section!!**

For programming you will need a USB-TTL adapter such as shown below,
available for around £1-2 on Ebay. My own experience is with the
PL2303HX-based adapters, which are automatically detected and
initialised in Linux. In Windows the correct Prolific driver is
installed, but since the cheap adapters are using cloned chips, the
driver may fail to initialise the device. In this case the driver must
be replaced by an older version and auto-update disabled for the
driver, as described
[here](http://www.totalcardiagnostics.com/support/Knowledgebase/Article/View/92/20/prolific-usb-to-serial-fix-official-solution-to-code-10-error).

![Example USB-TTL serial adapter](assets/22_usbttl.jpg)

Now adjust the yellow boot jumpers on the STM32 board and attach the
Dupont jumper cables supplied with the USB-TTL adapter as shown. Note
that 2.54mm header pins have been soldered for this purpose: you may wish
to do similar at least for **5V**, **G**, **A9** and **A10**.
In this example the cables connect back to the following USB-TTL pins:
White to GND, Black to 5V, Purple to RXD, Blue to TXD.

![Programming the STM32](assets/20_programming_stm32.jpg)

Download the firmware zip file from [here](Download) and program according
to OS-specific instructions below. Note that STM32F103 boards such as
Blue Pull should be programmed with the **F1** HEX file (eg.
**Greaseweazle-F1-v0.7.hex**).
Once the device is programmed you should set both yellow boot jumpers
to **0**. This will cause the Greaseweazle firmware to run
automatically when powered on.

**Windows:** The programming process is described, along with suitable
Windows software, on the
[Cortex firmware webpage](https://cortexamigafloppydrive.wordpress.com).

**Linux:** The firmware HEX image can now be programmed with the
stm32flash command-line utility:
```
 # unzip Greaseweazle-v0.3.zip
 # sudo stm32flash -b 115200 -vw Greaseweazle-v0.7/Greaseweazle-F1-v0.7.hex /dev/ttyUSB0
```
