
## USB

- **Greaseweazle is not detected by my host PC**
  - Test your USB cable with another device. Charging-only cables which
  omit the data wires are very common and will
  not work to connect Greaseweazle (or any other device) to your PC.
  - If using an STM32 Blue Pill board, check the resistance between
  pins **A12** and **3.3**. If this is not 1.5k ohms then you should
  remove Blue Pill surface-mounted resistor R10 and manually connect a
  1.5k resistor between **A12** and **A0**.
  - Be aware of [STM32 fake chips](STM32-Fakes) which do not work properly.

- **Greaseweazle does not reconnect to my host PC if I press
    GW's Reset button**
  - The Blue Pill board is not capable of transmitting a Device Disconnect
  signal to the host. If you need this functionality (eg for firmware
  testing) then remove Blue Pill resistor R10 and manually connect a 1.5k
  resistor between **12** and **A0**.

## Control Program

- **Fails with 'SyntaxError: invalid syntax'**
  - You must have Python v3 installed. If it is installed, try referring
  to it explicitly when running the control program: `python3 gw.py`
  
- **Occasionally a read or write command hangs forever**
  - Greaseweazle is not yet mature and may contain bugs which lose sync
  with the host PC. If this
  happens you should exit the Greaseweazle control program (eg. CTRL-C) and
  retry. If failure occurs again, physically unplug and replug Greaseweazle.
  