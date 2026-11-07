# USB / Serial Controller

[Controllers](Controllers-Tab) › [Controller Settings](Controllers-Settings) › **USB / Serial Controller**

A serial controller is driven through a serial port: a physical port on the PC, or a "virtual" one
from a USB adapter (for example an FTDI USB-to-RS485 dongle). It covers DMX, Pixelnet, LOR, D-Light,
Renard, OpenDMX and generic serial devices.

Add one with **Layout > Controllers > Add > Add DMX/LOR/DLight/Renard** (or right-click >
**Insert DMX/LOR/DLight/Renard**). The [common settings](Controllers-Settings#common-settings) come
first, then the serial settings below.

## Serial Settings

| Setting | Meaning |
|---|---|
| **Port** | The serial port. The list shows the ports on this computer; pick **NotConnected** if the device isn't plugged in. Each port can be used by one controller only |
| **Protocol** | See below. With a **Vendor** chosen, only that hardware's protocols are offered |
| **Speed** | Baud rate. Read-only when the protocol has a fixed speed |
| **Prefix**, **Postfix** | *(Generic Serial only)* Bytes sent before and after each frame |
| **Channels** | Number of channels; for most DMX devices 512. Set automatically with *Auto Size*. Not used by LOR Optimised |
| **Models** | The models on this controller (read-only) |

## Protocols

| Protocol | Description |
|---|---|
| **DMX** | Enttec Pro, Lynx DMX, DIYC RPM, DMXking and DIYblinky dongles. Universes are exactly 512 bytes, except DIYblinky which allows up to 3036 |
| **OpenDMX** | Enttec Open DMX, LOR and D-Light dongles, and any other FTDI-based USB-to-RS485 converter |
| **LOR** | LOR controllers on any LOR dongle. Up to 8 channels at 9600 baud, 48 at 57600, 96 at 115200 |
| **LOR Optimised** | LOR controllers using LOR's more advanced commands to send fewer bytes. Set up every controller on the LOR network (see below) |
| **Pixelnet**, **Pixelnet-Open** | Pixelnet controllers; *Pixelnet-Open* is for a generic FTDI USB-to-RS485 dongle |
| **Renard** | Renard controllers on a serial port or USB dongle. 2 stop bits are set automatically. Up to 42 channels at 9600 baud, 260 at 57600 |
| **D-Light** | D-Light controllers on a D-Light dongle. Up to 8 channels at 9600 baud, 48 at 57600, 96 at 115200 |
| **Generic Serial** | Raw channel data, for Arduino-type controllers. 8 data bits, no parity, 1 stop bit (8N1) only |

## LOR Optimised

LOR Optimised is much closer to the real LOR protocol. Besides the port and speed, it has a
**Devices** setting (1-100): the number of LOR controllers on this network. Each device gets its own
group of settings:

| Setting | Meaning |
|---|---|
| **Device Type** | AC Controller, RGB Controller, CCR, CCB, Pixie2, Pixie4, Pixie8 or Pixie16 |
| **Channels** (Pixie: **Channels Per Port**) | Channels on this controller |
| **Unit ID** | The controller's LOR unit ID, entered as a decimal number |
| **Unit ID - Hex** | The same ID in hexadecimal (read-only). LOR's software shows unit IDs in hex, so make this match it: LOR unit `0x11` is Unit ID 17 |
| **Address Mode** | Normal, Legacy or Split. Not shown for Pixie controllers |
| **Description** | Your own label for this device |
| **Delete this device** | Removes this device from the list |

> [!NOTE]
> xLights cannot set a controller's unit ID. Set it with the LOR software or the DIP switches on the board.
> Older black or white LOR dongles don't support speeds over 115200; only the red dongle does.

The controller's **Id** is a unique number xLights uses to address this output. It is **not** an LOR unit ID.

## Serial Ports on FPP Controllers

FPP hats and capes (and their USB serial adapters) are set up as [Ethernet](Ethernet-Controller)/FPP
controllers, and their serial outputs are assigned in the [Controller Visualizer](Controller-Visualizer):

- **Ports:** the cape's own serial ports, plus USB serial adapters plugged into the controller (ttyUSB0-7, ttyACM0-3).
  Add one with the Visualizer's **Add Serial Adapter Port...**.
- **Protocols** depend on the hat/cape; a Pi hat, for example, offers DMX-Open, DMX-Pro, Generic Serial,
  LOR, **LOR Enhanced**, Pixelnet-Lynx, Pixelnet-Open and Renard. With LOR Enhanced, models take a
  Unit ID and Start Pixel instead of a channel, and long strings carry on into the next unit ID.
- **Uploading** turns off a serial output that xLights set up earlier once its port has no models.

Serial controllers defined with an FPP **Model/Category** instead show the FPP's **IP Address** and
**FPP Proxy IP/Hostname**, and a **Port** of ttyS0-5, ttyUSB0-5, ttyACM0-5 or ttyAMA0 (or an I2C/SPI device
with its own speed setting).

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/controllerproperties/ControllerSerialPropertyAdapter.cpp, OutputPropertyAdapters.cpp) and the 2026.19 changelog; originally from manual chapters/chapter-four-set-up/lighting-networks/usb-controller.md -->
