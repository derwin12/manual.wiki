# Controller Visualizer

[Controllers](Controllers-Tab) › [Controller Settings](Controllers-Settings) › **Controller Visualizer**

The Controller Visualizer is where you wire models to controller ports by drag and drop. Changes
are applied immediately.

**To open it:** go to **Layout > Controllers**, select a controller and click **Visualise**, or
double-click the controller in the list.

![Controller Visualiser for a Falcon controller](images/controllers/controller-visualiser.png)

The title shows the controller, its protocol, address and channel range. The window has:

- **Left:** the controller's ports. Each port lists its models with their pixel counts.
- **Right:** the models you can add. **Hide models assigned to other controllers** narrows the list
  to models that are free or already on this controller, and **Filter models...** narrows it by name.
- **Bottom:** **Box Size** and **Font Size** sliders, and a status box.

Hover over a model to see its current settings. A model you pick in the Visualiser is also
highlighted in the Layout preview, in the colour set by **Model Picked In Visualiser** under
[Preferences > Colors](Preferences-Colors) (Layout Tab colours).

> [!NOTE]
> Visualise is not available for NULL controllers, or when two controllers of the same type share an IP address.

## Which Models Are Listed

- Active, non-group models are listed. Models whose **Preview** is *Unassigned* are left out; when
  more than 10 are left out, the status box says so.
- If the controller does not have **Auto Layout Models** on, only models already in its channel range are
  listed, and the status box shows *"Auto Layout not set. Some functionality disabled."*
- Typing in **Filter models...** hides non-matching models in the list and dims non-matching models on the ports.
- Models that come from the base show folder (only when *Enable Base Show Folder Settings* is on in
  Preferences) show a link icon.

## Status Box

The status box lists problems with the controller setup, for example *Auto Size not set*,
shadow models, or hidden *Unassigned* models. If it shows an error, xLights will not upload the
controller configuration.

## Adding and Moving Models

Drag a model from the list on the right onto a port on the left. Drag models between ports to move them.

To move everything on a port at once, drag the port's label (the box on the left naming the port) onto another port of the same kind (pixel or serial). Every model on it moves to that port, after the models already there.

> [!NOTE]
> If a model takes the wrong number of ports, change its string count in the Layout tab,
> or use **Change String Count** below.

## Removing Models

Drag a model from its port on the left back to the model list on the right. Drag a port's label onto the model list to remove every model on that port.

## Right-Click Menu

Right-clicking in the controller area always offers:

- **Print...**: opens a print preview where you choose paper size, orientation, box size and *Fit to Page*.
- **Save As Spreadsheet...**: saves the controller's port layout as an `.xlsx` file. You first pick the **Fields to Include** (**Port Start Channel**, **Port Universe Start Channel**, **Port Channel Count**, **Port Pixel Count**, **Port Current**, **Model Description**, **Model Start Channel**, **Model Universe Start Channel**, **Model Channel Count**, **Model Pixel Count**, **Model Current** and **Model NULL Pixels**). With **Model NULL Pixels** ticked, a model's start and end null pixels get their own cells ("NULL Pixels:*n*") before and after the model, and the column headings read **Connection 1**, **Connection 2**... instead of **Model 1**, **Model 2**...; serial ports never show null pixels.
- **Remove All Models From Controller**.
- **Add Serial Adapter Port...**: for FPP controllers, adds a USB serial adapter port (see [USB / Serial Controller](USB-Controller#serial-ports-on-fpp-controllers)).

### On a Port

| Item | What it does |
|---|---|
| **Set Protocol** | The port's pixel or serial protocol. On KulpLights controllers with two serial ports each port can have its own protocol |
| **Set Smart Remote Type** | The smart receiver type for the port. On controllers that need one type per port block, it is set for the whole block ("All Ports In Block") |
| **Set Smart Remote ID and Increment** | Give the port's models consecutive smart remote IDs |
| **Remove Smart Remote** | Clear the port's smart remote settings |
| **Remove All Models From Port** | |
| **Move All Models To Port** | Move every model on this port to another port |

### On a Model (pixel port)

| Item | What it does |
|---|---|
| **Change String Count** | The number of strings (ports) the model uses. xLights adjusts nodes per string to keep the model's total pixel count. Tree, Matrix and Custom models only |
| **Smart Remote ▸** | *None*, *A*, *B*, *C*... (numbers for HinksPix) sets the smart receiver; *None* is for ordinary receivers. Also **Type**, **Cascade Down Port** and **Cascaded Remotes** (below) |
| **Set Brightness** / **Clear Brightness** | Brightness for this model on the controller |
| **Set Gamma** | Gamma for this model |
| **Set Start Nulls** / **Set End Nulls** | Null pixels before / after the model |
| **Set Color Order** | RGB order for this model |
| **Set Group Count** | Pixel grouping |

Items only appear when the controller supports them.

### On a Model (serial port)

**Set Channel** sets the model's DMX/serial channel; **Set Channel and Chain** also chains the following models after it.

## Smart Remotes

![Smart Remote menu](images/manual/image-20.png)

- **Type:** V1 "white" receivers are *falconv1*; "blue" or "black" receivers are *falconv2* or *fppv2*.
- **Cascade Down Port:** strings run down the daisy-chained receivers on the current chain first.
  Needed for controllers without virtual strings, such as the HinksPix Pro.
- **Cascaded Remotes:** lets a multi-string model use several daisy-chained smart receivers. With 4,
  xLights assigns the strings across 4 receivers.

![4 cascaded remotes with Cascade Down Port off](images/manual/2022-08-02-12h04-24.png)

![4 cascaded remotes with Cascade Down Port on](images/manual/image-50.png)

Ports on a smart receiver are coloured by receiver: green A, purple B, orange C, light blue D,
then repeating (green E, ...).

![Smart receiver colours](images/manual/image-801.png)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/setup/ControllerModelDialog.cpp, src-ui-wx/import_export/ExportSettings.cpp, src-core/controllers/ControllerUploadData.cpp) and screenshots; originally from manual chapters/chapter-four-set-up/lighting-networks/controller-visualizer.md -->
