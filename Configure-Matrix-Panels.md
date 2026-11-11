# Configure Matrix Panels

[Home](Home) › **Configure Matrix Panels**

This tutorial sets up a matrix of P10 (or P5, P4...) HUB75 LED panels driven by the Falcon Player (FPP).
In the example, 8 P10 panels (2 wide x 4 high) are driven by a BeagleBone Black (BBB) with an
Octoscroller cape running FPP. The process is the same for a Raspberry Pi running FPP with a panel hat,
or for ColorLight receiver cards driven by FPP.

The steps are:

1. Add the FPP controller in xLights.
2. Set up the panel matrix on FPP's **LED Panels** page.
3. Add a Matrix model in xLights and connect it to the controller's LED panel port.
4. Upload the configuration to FPP.

> [!NOTE]
> Since **xLights 2026.15** one FPP controller can drive several panel matrices at once (FPP allows up to 5),
> each driven its own way - for example panels on a cape or hat and ColorLight receivers on the network.
> The model's **Port** is the matrix number FPP shows on its LED Panels page.

## Add the Controller

On the **Layout** tab pick the **Controllers** page and choose **Add > Add E1.31/ArtNET/DDP**
(see [Ethernet Controller](Ethernet-Controller)). DDP is recommended for FPP; E1.31 also works.

![The Add menu on the Controllers page](images/reference/matrix-panels-add-controller.png)

Set the controller properties (see [Controller Settings](Controllers-Settings)):

| Setting | Example | Notes |
|---|---|---|
| **Name** | `FPPBB` | Models refer to the controller by this name |
| **Description** | `P10Matrix` | Your own notes |
| **Vendor** | `FPP` | |
| **Model/Category** | `Octoscroller` | Use `Pi Hat` for a Pi with a panel hat, or `LED Panels` for a Pi or BBB driving panels (including ColorLight). The models that support panel matrices are *LED Panels*, *Virtual Matrix*, *Pi4/Pi5 Virtual Matrix*, *Pi Hat* and *Octoscroller* |
| **IP Address** | `192.168.5.200` | The FPP's address |
| **Protocol** | `DDP` | |
| **Auto Layout Models** | on | Start channels follow the controller ports |
| **Auto Size** | on | The channel count is sized to fit the models |
| **Auto Upload Configuration** | on (optional) | Uploads when **Output to Lights** is turned on |

![FPPBB, an FPP Octoscroller on DDP at 192.168.5.200, with Auto Layout Models and Auto Size ticked](images/reference/matrix-panels-controller-properties.png)

With **Auto Size** off, set **Channels** by hand: channels per LED (3 for RGB) x LEDs per panel
(512 for a 32x16 P10) x number of panels. For this example: 3 x 512 x 8 = **12288** channels.

## Set Up the Panels on FPP

Open the FPP web page by entering its IP address in a browser (or select the controller on the **Controllers** page and click
**Open**). These screenshots are of FPP's own web interface from an older FPP version, so
your FPP may look different.

![FPP main page](images/manual/image-503.png)

FPP must be able to accept the DDP data from xLights. On older FPP versions this meant **Bridge** mode;
for the show you can also run FPP as a player or remote. No channel inputs need to be set up: DDP
handles that.

Open **Input/Output Setup > Channel Outputs** and select the **LED Panels** tab.

![Channel Outputs menu](images/manual/image-1189.png)

![LED Panel Output page](images/manual/image-274.png)

- Tick **Enable LED Panel Output**.
- **Panel Layout (WxH)**: `2x4` in this example.
- **Single Panel Size (WxH)**: the panel size and scan rate. Most indoor P10 panels are *32x16 1/8 Scan*.
- **Model Start Corner**: must match **Starting Location** of the xLights model.
- **Default Panel Color Order**: as the panel vendor recommends. Vendors differ, so you may have to try
  the options until the colours are right.
- **Brightness**: 10 is 100%, 1 is 10%.
- **Connection**: how the panels are driven - a *Hat/Cap/Cape*, or *ColorLight* receiver cards.
- Leave the other settings at their defaults. **Start Channel** is filled in by xLights when you upload.

The **LED Panel Layout** grid is seen from the **front** of the panels. The arrows show the up/down
direction of the arrows printed on the back of each panel. *O-1*, *O-2*... are the outputs of the
Octoscroller; *P-1*, *P-2*... is the panel's position on that output (the first panel plugged into an
output is P-1, the next P-2, and so on).

![Octoscroller outputs](images/manual/image-1015.png)

If the controller drives more than one panel matrix, each one has its own number on this page
(Panel Matrix 1, 2...). Note which number this matrix has - it is the **Port** of the xLights model.

> [!NOTE]
> xLights does not create panel matrices on FPP. Add the matrix on FPP's LED Panels page first; uploading
> only sets its start channel and turns it on.

## Add the Matrix Model

On the **Layout** tab pick the **Models** page, click the **Matrix** button in the model toolbar, then
click and drag in the preview to draw the model (see [Matrix Model](Matrix-Model)).

![The Create new Matrix button in the model toolbar](images/reference/matrix-panels-matrix-button.png)

![The P10Matrix model selected in the layout preview](images/reference/matrix-panels-matrix-in-preview.png)

Set the model properties:

| Property | Example | Notes |
|---|---|---|
| **Name** | `P10Matrix` | Any name |
| **Direction** | `Horizontal` | |
| **# Strings** | `64` | Number of rows (height in pixels) |
| **Nodes/String** | `64` | Number of columns (width in pixels) |
| **Strands/String** | `1` | |
| **Starting Location** | `Top Left` | Must match FPP's **Model Start Corner** |

![P10Matrix Model Properties: 64 strings of 64 nodes. This example starts Bottom Right; use whatever corner matches FPP](images/reference/matrix-panels-matrix-properties.png)

> [!NOTE]
> A single 32x16 P10 panel has 16 rows and 32 columns. 2 panels wide x 4 high gives 64 x 64.
> Right-click the model in the layout and choose **Node Layout** to check the node numbering.

### Connect the Model to the Panel Port

Set **Controller** to the FPP controller (`FPPBB`), then in the **Controller Connection** section:

| Property | Meaning |
|---|---|
| **Port** | The panel matrix number on FPP's LED Panels page (1-5) |
| **Protocol** | Which kind of panel matrix the model targets (see below) |

You can also drag the model onto an **LED Panel** port in the [Controller Visualizer](Controller-Visualizer)
(the **Visualise** button on the Controllers page).
A model dropped there gets the *LED Panel Matrix* protocol.

![The P10Matrix model on FPPBB, Controller Connection Port 1, with the Protocol list showing the three LED Panel Matrix protocols](images/reference/matrix-panels-controller-connection.png)

| Protocol | Use for |
|---|---|
| **LED Panel Matrix - Hat/Cap/Cape** | Panels driven by a Pi hat or BeagleBone cape (e.g. Octoscroller) |
| **LED Panel Matrix - ColorLight** | Panels driven by ColorLight receiver cards |
| **LED Panel Matrix** | The original protocol. It matches whatever panel matrix is on that port, so existing shows keep working |

If the protocol doesn't match the kind of matrix FPP has at that number, the upload stops with a message
like *"LED Panel Matrix port 1 is set to 'LED Panel Matrix - Hat/Cap/Cape' but panel matrix 1 on ... is a
'ColorLight5a75' matrix. Nothing was uploaded to it."* This protects you from writing a start channel onto
the wrong matrix if the numbers no longer line up.

With **Auto Layout Models** on, xLights sets the start channel from the port, shown as `!FPPBB:1`, and
works out the end channel.

#### Setting the Start Channel by Hand

While the controller has **Auto Layout Models** ticked, the model's **Start Channel** row is greyed out. With it
unticked, select the **Start Channel** row and click its **...** button,

![The Start Channel row selected, with its ... button at the right](images/reference/matrix-panels-start-channel-button.png)

choose **Controller**, pick the controller from the list and leave **Start Channel** at 1. The start
channel becomes `!FPPBB:1`.

![The Start Channel dialog with Offset From set to Controller and FPPBB picked](images/reference/matrix-panels-start-channel-dialog.png)

![P10Matrix in the Models list, from !FPPBB:1 to !FPPBB:12288 on LED Panel Matrix:1](images/reference/matrix-panels-model-list.png)

## Upload to FPP

On the **Controllers** page select `FPPBB` and click **Upload Output** (or turn on **Output to Lights**
if Auto Upload Configuration is ticked). xLights sets the start channel of each panel matrix that has
models and turns it on. A panel matrix port with models but no matching matrix on FPP gives the message
*"Models are assigned to LED Panel Matrix port N but ... has no panel matrix N configured. Add it on the
controller's LED Panels page first."*

![An FPP Pi Hat controller selected, with the Upload Output button above its properties](images/reference/matrix-panels-upload-output.png)

Check that FPP's **Start Channel** and **Channel Count** now match the model in xLights.

To send sequences to a show player, use [FPP Connect](FPP-Connect).

## See Also

- [Matrix Model](Matrix-Model)
- [Controller Settings](Controllers-Settings#fpp-settings)
- [Ethernet Controller](Ethernet-Controller)
- [Controller Visualizer](Controller-Visualizer)
- [FPP Connect](FPP-Connect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-core/controllers/FPP.cpp, src-core/models/Pixels.h, src-core/controllers/ControllerCaps.cpp, resources/controllers/fpp.xcontroller, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, src-ui-wx/modelproperties/adapters/MatrixPropertyAdapter.cpp, src-ui-wx/setup/ControllerModelDialog.cpp); originally from manual tutorials/configure-matrix-panels.md -->
