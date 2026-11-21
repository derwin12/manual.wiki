# Controllers

> [!NOTE]
> Since **xLights 2026.14** controllers are set up on the **Controllers** page of the **Layout** tab.
> Earlier versions had a separate *Controllers* (and before that *Setup*) tab, which is what older
> videos and forum posts show.

![Layout tab with the Controllers page selected](images/controllers/layout-controllers-tab.png)

A controller is the hardware (or a show player such as FPP) that receives channel data from xLights
and drives your lights. Every model in the layout is wired to a controller port, which decides the
model's start channel.

## Getting There

1. Open the **Layout** tab.
2. In the left panel, pick the **Controllers** page. The pages are **Models | Groups | Controllers | 3D Objects**.

The lower pane changes to **Controller Properties** for the selected controller.

## The Controller List

![Controller list expanded to a port and its model](images/controllers/controller-tree.png)

- **Filter controllers...** narrows the list by controller name.
- **Show All Info** opens the *All Controller Columns* dialog with every column for every controller.
  It reopens with the controller you last worked on selected.
- Each controller row can be **expanded** to show the ports that have models, for example
  *Pixel Port 1 (ws2811)*, a serial port, a PWM port, a virtual matrix or an LED panel. Expanding a
  port lists its models with their channel range, for example `01 Icicles 1  ch 1-360`.
- **Columns:** Controller Name, Protocol, Address, Universe/ID, Channels, Vendor, Model, Variant,
  Active, Auto Layout, Auto Size, Description, and more.
  - Right-click the column header to show or hide columns.
  - Drag a column header to reorder the columns; the order is remembered.
  - Auto Upload, Full xLights Control, Keep Channels, Port Brightness, Port Gamma and Proxy are hidden by default.
- **Inactive** controllers are shown in grey.
- **Selecting a row highlights it in the preview:**
  - a controller highlights all of its models (and its box, if *Show on Layout* is on)
  - a port highlights the models on that port
  - a model row highlights that model
- **Drag** controller rows to reorder them.
- **Double-click** a controller to open the [Controller Visualizer](Controller-Visualizer).
  **Ctrl/Shift + double-click** opens the controller's web page.
- **Delete** or **Backspace** deletes the selected controllers (after a confirmation). **Ctrl+A** selects them all.

### Status Light

When **Preferences > Other > Controller ping interval in seconds** is above 0, active controllers show a coloured
light, both in the list and next to the **Add** button:

| Colour | Meaning |
|---|---|
| Green | The last ping was answered |
| Red | The controller is not responding |
| Grey | Unknown, or pinging is not available |

## Buttons

| Button | What it does |
|---|---|
| **Add** | Adds a controller: *Add E1.31/ArtNET/DDP*, *Add NULL* or *Add DMX/LOR/DLight/Renard* (see [Ethernet](Ethernet-Controller), [NULL](NULL-Controller) and [USB / Serial](USB-Controller) controllers) |
| **Visualise** | Opens the [Controller Visualizer](Controller-Visualizer) to wire models to ports |
| **Upload Input** | Sends the universe/input setup to the controller. Only shown when **Preferences > Other > Link controller upload** is *None*, and only for controllers that support it |
| **Upload Output** | Sends the port/model setup to the controller |
| **Open** | Opens the controller's web page (through the FPP proxy when one is set) |
| **Open Proxy** | Opens the FPP proxy's web page. Only shown when a proxy is set |
| **FPP Connect** | Opens [FPP Connect](FPP-Connect) |
| **Discover** | Searches the network for FPP, ArtNet, Twinkly, PixLite, DDP and WLED controllers and adds them |

![The Add button menu](images/controllers/controller-add-menu.png)

There is no Delete button: use the right-click menu or the Delete key. While **Output to Lights** is on,
network actions are disabled, except **Open** and **Open Proxy**, which still open the controller's web page.

## Right-Click Menu

![Right-click menu on a controller](images/controllers/controller-right-click-menu.png)

Right-clicking any row acts on the controller(s) of the selected rows:

- **Insert E1.31/ArtNET/DDP**, **Insert NULL**, **Insert DMX/LOR/DLight/Renard**: add a controller at this position in the list
- **Activate**, **Activate in xLights Only**, **Deactivate**: see *Active* under [Controller Settings](Controllers-Settings)
- **Delete**: models that pointed at the controller become unassigned
- **Unlink from Base Show Folder** / **Promote to Base Show Folder**: only when *Enable Base Show Folder Settings* is on in Preferences (see [Show Directory](Show-Directory))
- **Show on Layout ▸** Off / Controller Tab Only / Layout Panel / Always (see [Controller Settings](Controllers-Settings#show-on-layout))
- **Upload Output**, **FPP Connect**: for a single controller; FPP Connect opens aimed at that controller
- **Sort ▸** by Name, ID, IP, FPP Proxy, Controller Model or Controller Protocol
- **Expand All Controllers**, **Collapse All**

## Global Settings

![Controller Properties with no controller selected](images/controllers/controllers-global-settings.png)

With no controller selected, the properties pane shows settings that apply to all controllers:

| Setting | Meaning |
|---|---|
| **Controller Sync** | Send a sync packet after each frame (E1.31, ArtNet). Controller support varies |
| **E1.31 Sync Universe** | Universe used for the sync packet. Shown when Controller Sync is on |
| **Max Duplicate Frames To Suppress** | For controllers with *Suppress Duplicate Frames* on: the most unchanged frames skipped in a row before the data is sent again anyway |
| **Global Force Local IP** | Send all output from this network card. Blank uses the default |
| **Global FPP Proxy** | FPP proxy used by every controller that has no proxy of its own |

## The Preview on This Page

- Clicking a model in the preview switches to the **Models** (or **Groups**) page with that model selected.
- Only controller boxes (see *Show on Layout*) can be moved here.
- Right-click the preview and choose **Show Models Not On Controller** to highlight every model that has no controller.

## Saving

The Layout tab's **Save** button saves both the layout and the controllers (`xlights_networks.xml`).
It turns red when either has unsaved changes.

> [!NOTE]
> If someone else sharing the show folder saved the layout or controllers since you opened them, xLights asks before saving and can merge their changes with yours. See [Shared Show Folders](Shared-Show-Folders).

## In This Section

- [Show Directory](Show-Directory)
- [Shared Show Folders](Shared-Show-Folders)
- [Controller Settings](Controllers-Settings)
  - [USB / Serial Controller](USB-Controller)
  - [Ethernet Controller](Ethernet-Controller)
  - [NULL Controller](NULL-Controller)
  - [Controller Visualizer](Controller-Visualizer)

## See Also
- [[Layout-Tab]]
- [[Quick-Start-Guide]]
- [[FPP-Connect]]

<!-- maintained-in-wiki: rewritten for xLights 2026.19, updated for 2026.21 from source (src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/app-shell/TabSetup.cpp) and screenshots; originally from manual chapters/chapter-four-set-up -->
