# Generate Custom Model

[Menus](Menus) › [Tools](Menus-Tools) › **Generate Custom Model**

## Generate Custom Model

**Tools › Generate Custom Model** builds an xLights custom model from your real prop: xLights lights the prop's nodes one at a time and works out where each one is from a video or a live camera. Your controller must already be set up, and you need to know the model's start channel and how many nodes or channels it has.

Typical props are:

1. A **static** prop such as a wireframe silhouette (a reindeer, say), where whole runs of lights switch on and off together. You can use a video or even a photograph.
2. A **pixel** prop, where each node is three channels.
3. A **single channel** prop such as a singing face, where several bulbs light together on one channel.

<https://youtu.be/PrvqctYHC7I?si=-B5vEklLsqp1y6Av>

## Choosing a Method

When camera scanning is available, xLights first asks **How do you want to build this model?**

| Method | What it does |
|---|---|
| **Classic flow (record video, decode manually)** | Record a video of the prop running a test pattern, then process it in xLights. Described [below](#the-classic-flow) |
| **Camera scan (KLightMapper, automatic)** | Pick a **Camera** connected to the computer (on macOS this includes Continuity Camera). A scan window lights the prop and maps it automatically |
| **Remote camera (RTSP / IP camera)** | The same automatic scan using a network camera: **Discover Cameras** finds ONVIF cameras, or enter the **Stream URL** with **Username** and **Password** |
| **Webcam node identification (build/fix an existing model's node positions)** | Uses a webcam to map, or fix, the node positions of a model that is already in your layout. See [Webcam Node Identification](#webcam-node-identification) |

When an automatic scan finishes, xLights switches to the Layout tab with the new model ready to place: click the layout to drop it there. Each scan also saves its raw data in a `MapFromLightsDebug` folder in the show folder, so a scan that went wrong can be investigated.

> [!NOTE]
> Camera scanning is available on macOS, Windows and Linux. On Linux it needs the FFmpeg runtime libraries; if they are missing xLights says what to install and goes straight to the classic flow. The webcam option is only offered on builds with live camera support.

<!-- SCREENSHOT: images/menus/custom-model-method.png — the "How do you want to build this model?" picker shown by Tools > Generate Custom Model, with the four methods -->

## The Classic Flow

The **Generate Custom Models** window has two tabs: **Prepare**, which runs the test pattern while you record, and **Process**, which turns the video into a model.

> [!NOTE]
> Record the prop with its lights on in front of a plain, dark background. It shouldn't be too bright (or the bulbs can't be told apart as they light), but not completely dark either, which causes a scattered flash effect. Use a steady camera, ideally on a tripod.

### Prepare

The Prepare tab generates the light pattern you record.

| Setting | Meaning |
|---|---|
| **Type** | **Nodes - Automatic** for a pixel or static prop that xLights will find automatically; **Nodes - Manual** for a prop where you will click each bulb yourself; **Single Channel** for a prop where each channel lights a group of bulbs |
| **Node/Channel Count** | The number of nodes (for Nodes) or channels (for Single Channel). A face with 7 channels has a count of 7; a star with 100 nodes has 100 |
| **Start Channel** | The start channel of the model on your controller |
| **Intensity** | How bright the lights are driven. Leave it at its default unless the video is washed out |

Start recording, then click **Run Capture Pattern**. When the camera is ready, steady and in position, click OK. xLights flashes all the lights twice, then lights each node (or channel) in turn, and tells you when to stop recording. The test pattern must start within the first 30 seconds of the video.

Copy the video from the camera to your computer.

### Process

The Process tab walks through a series of steps; use **Next** and **Back** to move between them.

1. **Model Type** - choose **Nodes - Automatic**, **Nodes - Manual** or **Static Lights** to match the prop.
2. **Choose Media** - select the **Media File** (the video, or a photo for static lights) and check the **Node/Channel Count**. Tick **Video is steady** if the camera didn't move: xLights can then filter out more of the background. Untick it if the camera moved; xLights will try to compensate, but may find extra bulbs. **Preview video during scan (slower)** shows the video as it is scanned.
3. **Start Frame** - xLights looks for the double flash at the start and shows the frame most likely to have every bulb on. It reports whether this looks right, and the time of the start in the video.
4. **Bulb Identify** (automatic) or **Manual Identify** (manual) - see below.
5. **Custom Model** - shows the generated model. Use the **-** and **+** buttons to zoom out and in, and **Save** to save it as an `.xmodel` file.

#### Bulb Identify

The red circles on the image are the bulbs xLights has found. Adjust **Sensitivity** if bulbs are missing (move it right) or if phantom bulbs have been found (move it left).

The text below the picture shows the number of nodes, how many bulbs were found, which nodes are missing, which nodes have more than one bulb, and the size of the model. You want the number of bulbs to match the number of nodes, or be as close as possible.

Tick **Advanced Controls** for more settings:

| Setting | Meaning |
|---|---|
| **Blur** | Blurs the image to merge spots on a single bulb (1-5) |
| **Sensitivity** | How bright a spot must be to count as a bulb |
| **Minimum Separation** | Bulbs closer than this are treated as one. Close bulbs make the model larger |
| **Despeckle** | Removes small specks of light |
| **Contrast**, **Gamma**, **Saturation** | Adjust the image before bulbs are detected |
| **Guess location of missing nodes** | When a node between two found nodes is missed, places it between them |
| **Restore Default** | Puts the settings back to their defaults |

#### Manual Identify

Click on the image where the current bulb is, then move on to the next lit bulb. **Current Bulb** shows which node you are placing; **Back 1 Bulb** goes back one. If the video seems to have lost its place (this can happen in long videos), use **Bump <** and **Bump >** to move back or forward a frame. **Model Scale** sets the size of the generated model. Click **Next** when you have placed all the bulbs.

### Using the Model

After saving, go to the Layout tab and import the `.xmodel` file as a custom model to add it to your layout. See [Download and Import Models](Download-Import-Models).

## Webcam Node Identification

This option opens the **Custom Model Builder**, which drives the nodes of a model that is already in your layout through your controllers and finds each one with a webcam. Use it to build a model's node positions from scratch or to fix a model whose positions are wrong.

1. Choose the **Model** and the **Camera**.
2. Click **Light All (aim camera)** to turn every node on, and aim and focus the camera so the whole prop is in the frame.
3. Set the **Brightness** (or **Auto**, which finds the lowest level the camera can reliably see).
4. Click **Start Mapping**. Each node is lit in turn and its position recorded; **Pause** and **Stop** are available.
5. Fix the result: **Retry All Missing** or **Retry Selected Nodes** re-light and re-detect nodes, **Guess Missing** places missing nodes between their neighbours (shown in orange), and you can click the video to place a node by hand or drag any dot to move it. Scroll to zoom in.
6. Click **Finish...** to update the model (for a custom model) or save the result as a new `.xmodel`.

Use **Clear Mapping** to start over, for example after moving the camera.

## See Also

- [Custom Model](Custom-Model)
- [Remap Custom Model](Menus-Tools#remap-custom-model)
- [Download and Import Models](Download-Import-Models)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/model/GenerateCustomModelDialog.cpp, src-ui-wx/klightmapper/CustomModelMethodPickerDialog.cpp, src-ui-wx/custommodelbuilder/CustomModelBuilderDialog.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/tools/generate-custom-model.md -->
