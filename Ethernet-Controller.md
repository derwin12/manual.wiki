# Ethernet Controller

[Controllers](Controllers-Tab) › [Controller Settings](Controllers-Settings) › **Ethernet Controller**

An Ethernet controller receives its data over Ethernet or Wi-Fi using E1.31, ArtNet, DDP or one of the
other network protocols below. Add one with **Layout > Controllers > Add > Add E1.31/ArtNET/DDP**
(or right-click > **Insert E1.31/ArtNET/DDP**), or let **Discover** find it.

![Properties of an Ethernet (DDP) controller](images/controllers/controller-properties-ethernet.png)

The [common settings](Controllers-Settings#common-settings) (Name, Vendor, Active, Auto Size, ...)
come first, then the network settings below.

## Network Settings

| Setting | Meaning |
|---|---|
| **Multicast** | *(E1.31 only)* Send to every subscribed controller on the network instead of one address. No IP address is needed |
| **IP Address** | The controller's IP address or host name (for example `fpp10.local`). Hidden for multicast. Must be unique for DDP |
| **Device ID** | Read-only, shown only once **Discover** has found the device: the unique id it reported (the FPP uuid, or the MAC address of an ESPixelStick or WLED). Discover uses it to find the device again, and update **IP Address**, when its IP address changes. See [Adding, Removing and Discovering](Controllers-Settings#adding-removing-and-discovering) |
| **FPP Proxy IP/Hostname** | *(E1.31, DDP, Twinkly, Player Only)* Send through an FPP that bridges your home network and the show network, typically that FPP's Wi-Fi address |
| **Protocol** | See below |
| **Force Local IP** | Send this controller's data from a specific network card on this computer. Blank uses the default (see also *Global Force Local IP*) |
| **Priority** | *(E1.31)* 0-100. Some controllers use it to choose between several senders of the same channels |
| **Models** | The models on this controller (read-only) |
| **Managed** | Whether xLights manages this controller's setup (read-only) |

## Protocols

With a **Vendor** chosen, the list only offers protocols that hardware supports. Without one, it offers:

| Protocol | Description |
|---|---|
| **E1.31** | Also called Streaming ACN or sACN: DMX512 data over the network, grouped into universes of up to 512 channels (510 or 512 work with most devices). An industry standard supported by most Ethernet controllers |
| **ArtNet** | DMX512 over the network, also grouped into universes. Supported by most Ethernet controllers |
| **DDP** | Distributed Display Protocol: a more efficient protocol than ArtNet or E1.31, with no universes. Supported by FPP/Kulp, HinksPix, Falcon v3/v4/v5, WLED, Genius and Minleon among others |
| **OPC** | Open Pixel Control, used by some DIY Arduino/Raspberry Pi controllers |
| **KiNet** | Philips Color Kinetics controllers |
| **Twinkly** | Twinkly smart lights (found by **Discover**) |
| **Player Only** | A show player with no lights of its own (for example the *FPP Player Only* model). xLights sends it no channel data. When you pick a player-only controller model such as *FPP Player Only*, **Active** is switched to **xLights Only**; an **Active** setting on such a controller is shown in red |
| **ZCPP** | **Deprecated.** Only offered when the controller's vendor declares it or a controller already uses it; choosing it shows a warning that it will be removed |

## Protocol Settings

### E1.31 and ArtNet

| Setting | Meaning |
|---|---|
| **Start Universe** | First universe the controller listens on: 1-64000 for E1.31, 0-32767 for ArtNet. Don't overlap universes between controllers |
| **Universe Count** | Number of universes. Multiplied by the universe size this gives the channel count. Set automatically with *Auto Size* |
| **Universe Per String** | Resize each universe to match the channels of each string, so a model's strings line up with universes. For controllers without virtual strings, such as HinksPix. Needs *Auto Size* and a controller that supports it |
| **Universes** | The resulting universe range (read-only) |
| **Channels per Universe** | Universe size, up to 512. 510 is recommended; some controllers require 510 or 512. With *Auto Size*, xLights warns if the size is unusual |
| **Individual Sizes** | Set each universe's size separately (adds a *Sizes* list). Not recommended |
| **Force source port** | *(ArtNet only)* Send from the standard ArtNet port (6454) instead of a random port. Also passed on when uploading to FPP 9.5+ |

### DDP

| Setting | Meaning |
|---|---|
| **Channels Per Packet** | Channels in each network packet, 1-1440. Leave at the default of 1440 |
| **Keep Channel Numbers** | Send absolute channel numbers to the controller. Off means the controller's first channel is channel 1. On is recommended. Hidden for FPP |
| **Channels** | Total channels used by the controller. Set automatically with *Auto Size* |

### KiNet

**Version**, **Start Port**, **Port Count**, **Ports** (range, read-only), **Individual Sizes** and **Channels per Port**.

### Twinkly

**HTTP Port** and **Channels**.

### OPC

**OPC Channel** and **Message Data Size**.

### ZCPP (deprecated)

**Multicast Address**, **Supports Virtual Strings**, **Supports Smart Remotes**, **Send Data Multicast**,
**Suppress Sending Configuration** and **Channels**.

## See Also

- [Controller Settings](Controllers-Settings): settings common to every controller, Show on Layout, uploading
- [Controller Visualizer](Controller-Visualizer): wiring models to ports

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/discovery/Discovery.cpp, src-ui-wx/controllerproperties/ControllerPropertyAdapter.cpp, src-ui-wx/controllerproperties/ControllerEthernetPropertyAdapter.cpp, OutputPropertyAdapters.cpp); originally from manual chapters/chapter-four-set-up/lighting-networks/ethernet-controller.md -->
