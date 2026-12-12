# Controller Settings

[Controllers](Controllers-Tab) › **Controller Settings**

Select a controller on **Layout > Controllers** to see its settings in the **Controller Properties** pane.
The settings change with the controller type and protocol; the ones below are common to every type.
Protocol-specific settings are on the [Ethernet](Ethernet-Controller), [USB / Serial](USB-Controller)
and [NULL](NULL-Controller) pages.

| Falcon (Ethernet, DDP) | FPP (Pi Hat, DDP) |
|---|---|
| ![Properties of a Falcon controller](images/controllers/controller-properties-ethernet.png) | ![Properties of an FPP controller](images/controllers/controller-properties-fpp.png) |

> [!TIP]
> Start a new controller by choosing its **Vendor**, **Model/Category** and **Variant**. xLights then
> knows which protocols, port counts and upload features the hardware supports, and hides settings
> that don't apply.

## Common Settings

| Setting | Meaning |
|---|---|
| **Name** | Unique name. Models refer to their controller by this name, so renaming updates them. Shown in red if it is a duplicate or contains `:` |
| **Description** | Free text for your own notes |
| **Vendor**, **Model/Category**, **Variant** | The hardware, from xLights' controller list. Leave blank if yours isn't listed |
| **Id** | A unique number used for start-channel addressing. Hidden for protocols that don't need it (E1.31, ArtNet, OPC, KiNet) |
| **Auto Layout Models** | xLights works out the models' start channels from their controller port. Needed to move models between ports in the [Visualizer](Controller-Visualizer) |
| **Auto Upload Configuration** | Upload the controller's configuration automatically when **Output to Lights** is turned on. Only for controllers that support it |
| **Auto Size** | Size the controller's channels/universes to fit the models on it. Needs *Auto Layout Models* |
| **Full xLights Control** | On upload, xLights clears the settings of ports that have no models, instead of leaving them as they were |
| **Default Port Brightness**, **Default Port Gamma** | Brightness and gamma for ports with no model-specific value. Shown with *Full xLights Control* on supported controllers |
| **Active** | **Active**: xLights and the show player send data. **xLights Only**: only xLights sends; when uploading to FPP or using xSchedule the controller is treated as inactive (for FPP players/remotes). **Inactive**: no data is sent. Inactive controllers are greyed out |
| **Monitor** | Let the show player monitor whether the controller is reachable |
| **Suppress Duplicate Frames** | Only send data when it changed since the last frame (see *Max Duplicate Frames To Suppress* in [global settings](Controllers-Tab#global-settings)). Useful for slow controllers; most E1.31 and DDP controllers should leave it off |
| **Last Input Upload**, **Last Output Upload** | When the input/output configuration was last uploaded (read-only) |
| **Show on Layout** | Show the controller as a box in the layout preview (see below) |

Controllers linked from a base show folder are read-only, and no settings can be changed while
**Output to Lights** is on.

## Show on Layout

![Show on Layout at the bottom of the property grid](images/controllers/controller-show-on-layout.png)

A controller can be drawn as a movable, resizable box in the 2D or 3D preview, so you can place it where
it physically sits.

| Value | The box is shown |
|---|---|
| **Off** | Never (default) |
| **Controller Tab Only** | Only while the Controllers page is selected |
| **Layout Panel** | Anywhere in the layout editor, but not during playback |
| **Always** | Everywhere |

When it is not *Off*, more settings appear: **Show Label**, **Label Size (%)**, **Locked**, and the box
position, scale and rotation (**X/Y/Z**, **ScaleX/Y/Z**, **RotateX/Y/Z**). The box is created in the middle
of the preview the first time; drag it into place on the Controllers page.
**Show on Layout** is also on the controller's right-click menu.

## Adding, Removing and Discovering

- **Add** (or right-click > **Insert ...**) adds an *E1.31/ArtNET/DDP* (Ethernet), *NULL* or *DMX/LOR/DLight/Renard* (serial) controller.
- **Discover** finds FPP, ArtNet, Twinkly, PixLite, DDP and WLED controllers on the local network.
  WLED devices are added as DDP controllers with Auto Size and Auto Layout on.
  Discover also remembers each device's unique id (the FPP uuid, or the MAC address of an ESPixelStick or WLED),
  shown read-only as **Device ID** in the [Ethernet settings](Ethernet-Controller#network-settings). When a device you
  already have comes back on a new IP address (for example after its DHCP lease changed), Discover updates that
  controller's **IP Address** instead of asking or adding a duplicate. Controllers set up with a host name, and devices
  that answer on more than one address (Wi-Fi and wired), are left alone.
- Right-click > **Delete** (or the Delete key) removes a controller. Models that used it become unassigned.

## Uploading

- **Upload Output** sends the port and model setup (pixel counts, protocols, smart remotes, brightness)
  to the controller. xLights can upload to Falcon, Genius/Experience, PixLite/PixCon, SanDevices, J1SYS,
  AlphaPix, HinksPix, ESPixelStick, Minleon, I Light That (ILT), PowerDMX, WLED and FPP-based hats/capes.
  It works with universe and absolute addressing.
- **Upload Input** sends the E1.31/ArtNet universe setup. It is only shown when **Preferences > Other > Link
  controller upload** is *None*; otherwise it is part of Upload Output.
- To upload several controllers at once use **Tools > Bulk Controller Upload**. For FPP players and
  remotes use [FPP Connect](FPP-Connect).

> [!NOTE]
> I Light That (ILT) controllers: the upload includes each model's pixel grouping, zig zag and start/end
> null pixels. xLights first asks the board which of these its firmware supports; if a model uses one it
> doesn't, or grouping and null pixels make a port longer than the board allows, the upload stops with an
> *ILightThat Upload Error* naming the model or port, and nothing is sent. Update the board's firmware or
> remove the setting.

> [!NOTE]
> Visualise and Upload are not available when two Ethernet controllers share the same IP address.
> This is allowed but not recommended.

## FPP Settings

FPP-based controllers (Pi hats, BeagleBone capes, FPP players) also have:

- **FPP Proxy IP/Hostname**: when the controller sits on a show network behind an FPP that bridges it
  (for example FPP's Wi-Fi address). Used for E1.31, DDP and Twinkly. A proxy for every controller can
  be set in the [global settings](Controllers-Tab#global-settings).
- Serial outputs on the cape/hat, and USB serial adapters plugged into the controller
  (ttyUSB0-7, ttyACM0-3), can carry DMX, Pixelnet, Renard or **LOR Enhanced** (models take a Unit ID
  and Start Pixel). See [USB / Serial Controller](USB-Controller).
- LED panel matrices: the *LED Panel Matrix - Hat/Cap/Cape* and *LED Panel Matrix - ColorLight*
  protocols, and several matrices on one controller.

> [!NOTE]
> Controller changes are saved with the Layout tab's **Save** button. In a shared show folder, xLights asks before replacing controller changes someone else saved, can merge them with yours, and brings their saved changes in while you work; the status bar shows when someone else is editing the controllers. See [Shared Show Folders](Shared-Show-Folders). During a [live collaboration](Live-Collaboration#editing-the-layout-and-controllers) session, editors (on a computer or iPad) can change the controllers too, and only the host saves.

> [!TIP]
> Scripts and AI assistants can wire models to controller ports or start channels through [Automation](Automation), after you allow them. Each change is one step on the Layout tab's **Undo**.

## In This Section

- [USB / Serial Controller](USB-Controller)
- [Ethernet Controller](Ethernet-Controller)
- [NULL Controller](NULL-Controller)
- [Controller Visualizer](Controller-Visualizer)

<!-- maintained-in-wiki: rewritten for xLights 2026.19, updated for 2026.22 and 2026.23 from source (src-core/discovery/Discovery.cpp, src-ui-wx/controllerproperties/ControllerPropertyAdapter.cpp, layout/ControllerListPanel.cpp, app-shell/TabSetup.cpp, src-core/controllers/ILightThat.cpp) and screenshots; originally from manual chapters/chapter-four-set-up/lighting-networks/README.md -->
