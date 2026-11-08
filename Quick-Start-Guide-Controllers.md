# Controllers

[Quick Start Guide](Quick-Start-Guide) › **Controllers**

> [!NOTE]
> **You can skip this page if you don't have any hardware yet.** Controllers are only needed to send data to real lights, and you can add or change them at any time.

A controller is the box (or show player such as FPP) that receives channel data from xLights and drives your lights. Each model you add later is connected to a port on a controller, and xLights works out the channel numbers from that.

The settings don't have to be exactly right yet; you can correct them when your hardware arrives.

## Add an Ethernet Controller

Most pixel controllers use E1.31, ArtNet or DDP over your network.

1. Open the **Layout** tab and click **Controllers** in the left panel (the pages are **Models**, **Groups**, **Controllers**).
2. Click **Add** and choose **Add E1.31/ArtNET/DDP**.

   ![The Add button menu](images/controllers/controller-add-menu.png)

3. A new controller (named *Ethernet_...*) is added to the list. Select it, then in **Controller Properties** below the list:
   1. **Name**: type something easy to remember, for example *Main Controller*, and press **Enter**.
   2. **Vendor**, **Model/Category** and **Variant**: pick your hardware from the lists. Not every controller has a variant. If yours isn't listed, leave them blank.
   3. **IP Address**: the controller's address. If you don't know it yet, use a placeholder such as `192.168.1.50`.
   4. **Protocol**: choose what your controller uses (DDP if it supports it, otherwise E1.31). With a vendor chosen, only the protocols that hardware supports are offered.
4. Leave **Auto Layout Models** and **Auto Size** ticked (they are on for a new controller). xLights then sizes the controller's channels (or universes) to fit the models you connect to it, so you don't have to work out universe counts yourself.
5. Click **Save** at the bottom of the Layout tab. It is red while there are unsaved changes.

![Properties of an Ethernet controller](images/controllers/controller-properties-ethernet.png)

> [!TIP]
> If the controller is already on your network, **Discover** can find FPP, ArtNet, Twinkly, PixLite, DDP and WLED controllers and add them for you.

For USB/serial (DMX, Renard, LOR) controllers choose **Add DMX/LOR/DLight/Renard** instead. See [Controllers](Controllers-Tab), [Controller Settings](Controllers-Settings) and [Ethernet Controller](Ethernet-Controller) for every setting.

Next: [Layout and Background Image definition](Layout-and-Background-Image-definition)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/layout/ControllerListPanel.cpp, src-core/outputs/Controller.h, src-core/outputs/ControllerEthernet.cpp, src-ui-wx/app-shell/TabSetup.cpp) and the Controllers-Tab, Controllers-Settings and Ethernet-Controller pages; originally from manual chapters/chapter-two-quick-start-guide/network-definition.md -->
