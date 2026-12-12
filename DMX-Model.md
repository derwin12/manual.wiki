# DMX Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **DMX Model**

DMX models represent fixtures that are controlled channel by channel rather than as strings of pixels: generic DMX devices, floodlights, moving heads, servos, animatronic skulls and special-effects hardware (fountains, cold sparks, flames, CO2 jets and smoke machines). Each DMX model has a number of channels, and its settings say which of those channels does what (red, pan, shutter and so on), so effects such as the Moving Head and Servo effects can drive the fixture and the layout can draw it.

## Adding a DMX model

Click the **DMX** button in the model bar and pick the kind of fixture:

| Menu item | Use it for |
| --- | --- |
| **General** | Any generic DMX fixture, for example a 3/4-channel RGB(W) light. |
| **Floodlight** | A multi-channel flood or wash light, drawn as a single light. |
| **Area Flood** | A floodlight variant with a different layout drawing. Same settings as Floodlight. |
| **Fountain** | *Experimental.* A line or ring of variable-height water jets with optional valve and RGB/RGBW light channels. See [DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models](DMX-Effect-Models#fountain). |
| **Cold Spark** | *Experimental.* A line or ring of cold spark machines with an optional arm channel. See [Cold Spark](DMX-Effect-Models#cold-spark). |
| **Flame** | *Experimental.* A line or ring of flame projectors (or poofers) with an optional safety channel. See [Flame](DMX-Effect-Models#flame). |
| **CO2 Jet** | *Experimental.* A line or ring of on/off CO2 jets. See [CO2 Jet](DMX-Effect-Models#co2-jet). |
| **Smoke Machine** | *Experimental.* A line or ring of smoke (fog or low fog) machines. See [Smoke Machine](DMX-Effect-Models#smoke-machine). |
| **Moving Head Adv** | A moving head drawn with 3D meshes, with detailed pan/tilt motor setup and Position Zones. See [DMX Moving Head Advance](DMX-Moving-Head-Advance). |
| **Moving Head** | A moving head drawn with a simple 2D or 3D style. |
| **Servo** | One or more hobby servos (8 or 16 bit), drawn with images. |
| **Servo 3D** | Servos that move 3D meshes. Only offered when the layout is in 3D mode. |
| **Skull** | An animatronic skull with jaw, pan, tilt, nod and eye servos, including Skulltronix skulls. |

![DMX button menu](images/layout/dmx-menu.png)

### Importing a GDTF fixture

Many fixture makers publish a `.gdtf` (General Device Type Format) file for each fixture. Click **Import Custom** in the model bar, click the layout where the fixture should go and pick the `.gdtf` file (see [Download/Import Models](Download-Import-Models#import-custom)). If the fixture has more than one DMX mode, xLights asks you to **Select the model mode**. A fixture with pan and tilt becomes a **Moving Head Adv** model; anything else becomes a **Moving Head** drawn with the **Moving Head Bars** style.

The import fills in as much of the model as the file describes:

| From the GDTF file | Becomes |
| --- | --- |
| Pan and tilt | The pan and tilt channels, with their fine channels (even when the fine channel is not next to the coarse one) and the travel of each motor: limits, range of motion, reverse rotation and **Orient to Zero**, so the preview matches the fixture |
| Colour | RGB mixing, or CMY mixing (Color Type **CMYW**) when the fixture has no RGB mixing. A fixture with only a colour wheel becomes a **ColorWheel** model, with the wheel's colours, split colours and scroll ranges |
| Dimmer | The dimmer channel |
| Shutter | The shutter channel and its **Shutter Ranges** |
| Zoom, iris, focus and frost | Their channels and travel, including the zoom's beam angles |
| Gobo wheels | Each wheel's slots, shake ranges and rotation ranges. The fixture's gobo pictures are saved in the show folder under `gobos/<fixture name>` and used by the slots |
| Prism | The prism slots (facet count, ring or linear) and the prism rotation ranges |
| Channel sets | States on the model, for use with the State effect |

When a channel's functions depend on a mode channel (one channel doing different jobs depending on another), the functions of the fixture's default mode are used.

## Settings on every DMX model

Name, start channel, controller connection and the other settings shared by all models are described in [Model Settings](Model-Settings). DMX models always use **Single Color White** channels, so **String Type**, **Color**, **Faces** and **Dimming Curves** are greyed out. **States** stay available, as they are useful for fixtures that pick a colour or behaviour from a value range.

| Setting | Meaning |
| --- | --- |
| **# Channels** | Number of DMX channels the fixture uses. 1-512. |
| **Number of Fixed Channels** | Channels that are always sent a fixed value whenever the model is rendered, for example a fixture's mode or macro channel. 0 up to **# Channels**. Each fixed channel has a **Fixed Channel *n* DMX Channel** (which channel of the fixture), **Fixed Channel *n* DMX Value** (0-255) and **Fixed Channel *n* Description**. A channel or value of 0 is ignored. |

Channel settings below (Red Channel, Pan, Shutter Channel and so on) are numbered from 1 within the fixture; 0 means "not used".

### Color properties

Floodlights, General and Skull models use RGBW colour channels. Moving heads have a **Color Type** choice:

| Setting | Meaning |
| --- | --- |
| **Color Type** | Moving heads only. **RGBW** (separate red, green, blue and white channels), **ColorWheel** (a colour wheel channel), **CMYW** (cyan, magenta, yellow and white channels) or **Unused**. |
| **Red Channel**, **Green Channel**, **Blue Channel**, **White Channel** | RGBW: the channel for each colour. 0-512. |
| **PWM Red/Green/Blue/White Brightness** and **Gamma** | RGBW, shown only when the model is on a PWM port of a controller that supports PWM. Brightness 0-200, gamma 0.1-5.0, per colour. |
| **Cyan Channel**, **Magenta Channel**, **Yellow Channel**, **White Channel** | CMYW: the channel for each colour. 0-512. |
| **Color Wheel Channel** | ColorWheel: the colour wheel channel. 0-512. |
| **Dimmer Channel** | ColorWheel: optional channel that is turned on when a colour is picked on the wheel. Set to 0 if the dimmer is set directly. |
| **Color Wheel Delay(ms)** | ColorWheel: time the wheel takes to move one colour position, used by the Moving Head effect when it changes colour. 0-10000. |
| **Color Wheel Size** | ColorWheel: number of colours on the wheel. Each one has a **Color *n*** (the colour) and **Color *n* DMX** (the value, 0-255, that selects it). |
| **Split Colors** | ColorWheel: the wheel moves smoothly with its channel, so a value between two colours' DMX values shows both colours in the beam, as a real wheel does when it stops between slots. |
| **Scroll Ranges** | ColorWheel: slices of the colour wheel channel that spin the wheel continuously. 0-8 ranges. Each has **Scroll *n* DMX Min** / **DMX Max** (0-255) and **Scroll *n* Speed at Min (rpm)** / **Speed at Max (rpm)** (wheel turns per minute, -300 to 300; negative turns it backwards). The Moving Head effect's colour scroll uses them. |

### Shutter, Dimmer and Beam properties

Floodlights and moving heads have these groups.

| Setting | Meaning |
| --- | --- |
| **Shutter Channel** | The shutter channel. 0-512. |
| **Shutter Open Threshold** | -255 to 255. Used when there are no **Shutter Ranges**. A positive value: the shutter is open (the beam is drawn) when the channel is at or above this value. A negative value: open when the channel is at or below the value without its sign. |
| **Shutter On Value** | The value sent to open the shutter (used, for example, by the Moving Head effect's **Enable Shutter** option). 0-255. With 0, the start of the first **Open** shutter range is used instead. Check Sequence warns if a shutter channel has an On Value of 0 and no Open range. |
| **Shutter Ranges** | Describes the shutter channel slice by slice, so the preview can strobe and the Moving Head effect can set a strobe rate. 0-16 ranges; with none, the **Shutter Open Threshold** decides open or closed. Each range has **Range *n* Type** (see below), **Range *n* DMX Min** and **DMX Max** (0-255), and for the flashing types **Range *n* Rate at Min (Hz)** and **Rate at Max (Hz)** (0-100). A new range starts where the last one ends. Check Sequence warns about a range that ends before it starts. |
| **Dimmer Channel** | Moving heads: the dimmer channel. 0-512. |
| **Beam Display Length** | How long the beam is drawn on the layout. 0-100. |
| **Beam Display Width** | How wide the beam is drawn. 0.01-150. |

Shutter range types:

| Type | The shutter |
| --- | --- |
| **Closed** | Is closed (no beam). |
| **Open** | Is open. |
| **Strobe** | Flashes at the range's rate, from **Rate at Min** at the range's DMX Min to **Rate at Max** at its DMX Max. |
| **Pulse** | Fades up and down at the rate. |
| **Ramp Up** / **Ramp Down** | Fades up (or down) then snaps back, at the rate. |
| **Random** | Flashes at the rate, skipping some flashes at random. |

A value outside every range leaves the shutter open. Strobes faster than the preview can show are drawn flashing on alternate frames.

<!-- SCREENSHOT: Layout tab property grid of a Moving Head with Shutter Properties expanded and three Shutter Ranges (Closed, Open, Strobe 1-20 Hz) -->

## General

![](images/manual/image-19.png)

**# Channels**, **Number of Fixed Channels** and the RGBW channels. Use it for anything without pan/tilt.

## Floodlight and Area Flood

![](images/manual/image-10.png)

**# Channels**, fixed channels, RGBW channels, Shutter and Beam properties. **Pixel Size** and **Pixel Style** are greyed out for these models.

## Moving Head

![](images/manual/image-18.png)

| Setting | Meaning |
| --- | --- |
| **DMX Style** | How the head is drawn: **Moving Head Top**, **Moving Head Side**, **Moving Head Bars**, **Moving Head Top Bars**, **Moving Head Side Bars**, **Moving Head 3D**. |
| **Fixture** | **MH1**-**MH8**: the head's position in a group of heads, used when an effect spreads (fans) several heads out. |
| **Hide Body** | Draws only the beam, not the fixture body. |
| **PanMotor** / **TiltMotor** | Pan and tilt motor settings, the same as on [Moving Head Adv](DMX-Moving-Head-Advance#motor-settings). |
| Color, Dimmer, Shutter and Beam properties | As above. |
| **Zoom, Iris, Focus & Frost**, **Gobo Wheels**, **Prism** | The beam optics, below. The [Moving Head Adv](DMX-Moving-Head-Advance) model has the same groups. |

The preview draws the beam as a round cone (a fan in the flat top and side views) that the zoom and iris make wider or narrower, focus and frost soften, and the shutter ranges strobe. A gobo is projected into the beam, a prism fans it into several beams, and split wheel colours show side by side. Where beams overlap they add together like light. The Moving Head effect drives all of these from its [Beam tab](Effect-MovingHead#beam-tab); a head only acts on a feature it has a channel (or, for strobe, a **Strobe** shutter range) for.

### Zoom, Iris, Focus & Frost

Each of the four has a **Zoom Channel**, **Iris Channel**, **Focus Channel** or **Frost Channel** (0-512, 0 = not used). Once a channel is set, it also has:

| Setting | Meaning |
| --- | --- |
| **Zoom Fine Channel** (and so on) | The fine channel of a 16-bit control. 0 = not used. |
| **DMX Min** / **DMX Max** | The DMX values at the two ends of the travel. 0-255. |
| **Beam Angle at DMX Min (deg)** / **Beam Angle at DMX Max (deg)** | Zoom: the full beam angle at each end. 0-170. Default 10 and 40. |
| **Open % at DMX Min** / **Open % at DMX Max** | Iris: how far open the iris is at each end. 0-100. Default 100 and 10. |
| **Frost % at DMX Min** / **Frost % at DMX Max** | Frost: the amount of frost at each end. 0-100. Default 0 and 100. |
| **Sharp at % of Travel** | Focus: where in the focus travel the beam is sharp at your throw distance. The preview softens the beam either side of it. 0-100. Default 50. |

### Gobo Wheels

A head can have up to two gobo wheels, **Gobo Wheel 1** and **Gobo Wheel 2**. Each has a **Gobo Wheel *n* Channel** (0-512, 0 = no wheel), the channel that picks the gobo. Once it is set, the wheel has:

| Setting | Meaning |
| --- | --- |
| **Slots** | Number of gobos on the wheel, 0-32. Each slot has **Slot *n* Name** (the effect picks gobos by this name), **Slot *n* Image**, **Slot *n* File**, and **Slot *n* DMX Min** / **DMX Max** (0-255, the values that select it). New slots are named **Open**, **Gobo 1**, **Gobo 2**... and take the next ten DMX values. |
| **Slot *n* Image** | A built-in gobo: **Open**, **Dots**, **Star**, **Breakup**, **Spiral**, **Lines**, **Triangle**, **Ring**, **Flower**, **Bubbles**, **Vortex**, **Rays**, **Tunnel**, **Cross**, **Trefoil**, **Water**, **Wave**, **Flames** or **Reducer**; or **Image File** for a picture of the real gobo. |
| **Slot *n* File** | A picture of the gobo (PNG, BMP, JPG, GIF, WebP or SVG): bright parts let light through. Choosing a file sets the slot's image to it. A file from outside the show and media folders is copied into the show folder's `gobos` folder, so it travels with the show (packaging, collaboration and Check Sequence include it). |
| **Shake Ranges** | Slices of the gobo channel that shake a slot, 0-16 ranges. Each has **Shake *n* Slot**, **DMX Min** / **DMX Max**, and **Rate at Min (Hz)** / **Rate at Max (Hz)** (0-50). |
| **Rotation Channel** / **Rotation Fine Channel** | The channel that turns the gobo, and an optional fine channel for 16-bit rotation. 0-512. |
| **Rotation Ranges** | Slices of the rotation channel, 0-16 ranges. Each has a **Type**: **Index** (turns the gobo to an angle, **Angle at Min (deg)** / **Angle at Max (deg)**, -720 to 720), **Spin** (turns it continuously, **Speed at Min (rpm)** / **Speed at Max (rpm)**, -300 to 300; negative turns counter-clockwise) or **Stop**; and **DMX Min** / **DMX Max**. |

**Tools › Cleanup File Locations** also moves gobo files from outside the show folder into `gobos`.

<!-- SCREENSHOT: DMX gobo wheel properties (skipped for now) -->

### Prism

**Prism Channel** (0-512, 0 = no prism) is the channel that puts a prism in the beam. Once it is set:

| Setting | Meaning |
| --- | --- |
| **Slots** | 0-16. Each slot has **Slot *n* Name** (the effect picks prisms by this name), **Slot *n* Facets** (how many beams the prism makes, 0-16; 0 for no prism), **Slot *n* Linear** (the beams are in a row rather than a ring) and **Slot *n* DMX Min** / **DMX Max**. New slots are named **Off** (0 facets), then **3 Facet**, **4 Facet**... |
| **Rotation Channel** / **Rotation Fine Channel** | The channel that turns the prism, and an optional fine channel for 16-bit rotation. 0-512. |
| **Rotation Ranges** | 0-16 ranges, with the same **Index**, **Spin** and **Stop** types as the gobo rotation ranges. |

<!-- SCREENSHOT: DMX prism properties (skipped for now) -->

## Servo

| Setting | Meaning |
| --- | --- |
| **Num Servos** | Number of servos in the model. 1-24. |
| **16 Bit** | Servos use two channels (16-bit values) instead of one. |
| **Brightness** | Brightness of the model's images. 0-100. |
| **Transparency** | Transparency of the model's images. 0-100. |
| **Servo1**, **Servo2**, ... | One group per servo; see [Servo settings](#servo-settings). |
| **StaticImage*n*** / **MotionImage*n*** | For each servo, an image that stays still and an image that moves. Each has **Image**, **Offset X/Y/Z**, **ScaleX/Y/Z** and **RotateX/Y/Z** (-180 to 180). |

## Servo 3D

| Setting | Meaning |
| --- | --- |
| **Servo Config** | Click to set **Number of Servos**, **Number of Static Meshs**, **Number of Motion Meshs** and **16 Bits**. |
| **Show Pivot Axes** | Draws each servo's pivot axes on the layout. |
| **Servo1**, **Servo2**, ... | One group per servo; see [Servo settings](#servo-settings). |
| **StaticMesh*n*** / **MotionMesh*n*** | 3D meshes: **ObjFile** (a Wavefront .obj), **Mesh Only** (draw as a wireframe), **Brightness** (0-100), **Offset X/Y/Z**, **ScaleX/Y/Z**, **RotateX/Y/Z**. |
| **Servo *n* Linkage** / **Mesh *n* Linkage** | **Servo *n* Linkage**: which motion mesh (**Mesh 1**, **Mesh 2**, ...) the servo moves; by default servo *n* moves mesh *n*. **Mesh *n* Linkage**: another mesh this mesh is attached to, so it also follows that mesh's movement (for example a jaw attached to a head). |

## Skull

![](images/manual/image-38.png)

| Setting | Meaning |
| --- | --- |
| **Skull Config** | Click to choose which parts the skull has: **Jaw Servo**, **Pan Servo**, **Tilt Servo**, **Nod Servo**, **Eye Up/Down Servo**, **Eye Left/Right Servo**, **Color Channels**, plus **16 Bits** and **Skulltronix** (fills in the servo channels, limits, orientations and channel names of a Skulltronix skull). |
| **Mesh Only** | Draws the skull meshes as wireframes instead of solid. |
| **Jaw**, **Pan**, **Tilt**, **Nod**, **EyeUpDown**, **EyeLeftRight** | One group per enabled servo; see [Servo settings](#servo-settings). |
| **Jaw Orientation**, **Pan Orientation**, **Tilt Orientation**, **Nod Orientation**, **Eye Up/Down Orientation**, **Eye Left/Right Orientation** | Angle offset for each enabled servo so the model matches the real skull. -360 to 360. |
| **Eye Brightness Channel** | With Color Channels enabled: the channel for eye brightness, followed by the RGBW eye colour channels. |

> [!NOTE]
> Fountain, Cold Spark, Flame, CO2 Jet and Smoke Machine models are experimental and subject to change. Their settings, the **Per Head** render style and their Check Sequence limits are described in [DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models](DMX-Effect-Models).

## Servo settings

Each servo group (on Servo, Servo 3D and Skull models) has:

| Setting | Meaning |
| --- | --- |
| **Channel** | The servo's channel. 0-512. |
| **Min Limit** / **Max Limit** | The lowest and highest value sent to the servo. 0-255, or 0-65535 for 16-bit servos. |
| **Range of Motion** | How far the servo moves over its range, used to draw it. |
| **Servo Style** | What the servo moves: **Translate X**, **Translate Y**, **Translate Z**, **Rotate X**, **Rotate Y**, **Rotate Z**. |
| **Pivot Offset X** / **Y** / **Z** | Rotate styles only: where the pivot point is (Z only on 3D models). |
| **Drive** | Servo and Servo 3D only. **Proportional** (default): a servo, positioned by its channel value between the limits. **Pneumatic**: an air cylinder on one valve, all the way out while the channel is at or above half (128) and spring-returned below it. **Pneumatic Double**: a double-acting cylinder with separate extend and retract valves; with neither (or both) open it stays where it is. |
| **Travel Time (ms)** | **Proportional** only. How long the servo takes to move from one limit to the other. The preview never moves it faster, and Check Sequence warns when the sequence asks for more. 0-60000, default 0 (instant). |
| **Extend Time (ms)** / **Retract Time (ms)** | **Pneumatic** and **Pneumatic Double** only. How long the cylinder takes to go all the way out, and all the way back. 0-60000, default 300 each. |
| **Retract Channel** | **Pneumatic Double** only. The channel of the retract valve. 0-512. Check Sequence reports an error if it is 0 or past the model's last channel. |
| **Air Supply** | **Pneumatic** and **Pneumatic Double** only. A name for the compressor feeding the cylinder. Give cylinders on the same compressor the same name, so Check Sequence can count how many move at once. |
| **Air Max** | **Pneumatic** and **Pneumatic Double** only. The most cylinders on this air supply that can move at once. 0-512, default 0 (not checked). When cylinders on one supply have different values, the smallest is used. |
| **Contoller Min Limit**, **Controller Max Limit**, **Controller Reverse**, **Controller Zero Behavior** (**Hold**, **Min**, **Max**, **Center**, **Stop PWM**), **Controller DataType** (**Scaled**, **Absolute**, **1/2 Absolute**, **2x Absolute**) | Shown only when the model is on a PWM port of a controller that supports PWM; these are sent to the controller to set up the servo output. |

The new settings default to a plain servo with no travel time, so existing layouts look and behave as before.

<!-- SCREENSHOT: Layout › Models property grid of a DMX Servo model with the Servo1 group expanded, Drive set to Pneumatic Double, showing Extend Time, Retract Time, Retract Channel, Air Supply and Air Max -->

### Travel time and cylinders in the preview

With a **Travel Time**, or with **Extend Time** and **Retract Time** on a cylinder, the preview moves the part at that speed instead of jumping to the position the channel asks for. A proportional servo whose channel is 0 holds its last position. When you jump to another point in the sequence the part snaps straight to its position there.

### Moving servos with pixel effects (Per Servo)

Servo and Servo 3D models add a **Per Servo** choice to the **Render Style** in [Layer Settings](Layer-Settings#render-style). With **Per Servo** the model's render buffer is one row with one pixel per servo, so ordinary pixel effects (Bars, Wave, Single Strand chases, ...) can move the servos:

| Servo | Written from the pixel |
| --- | --- |
| **Proportional** | The pixel's brightness (its brightest colour) sets the position: unlit writes the **Min Limit**, full brightness the **Max Limit**, and levels in between move it part way. 16-bit servos get both bytes |
| **Pneumatic** | Half brightness or more extends the cylinder (255 on its channel); dimmer retracts it (0) |
| **Pneumatic Double** | Half brightness or more opens the extend valve and closes the retract valve; dimmer does the opposite |

With any other render style the model works like other DMX models (one buffer pixel per channel), so the [Servo effect](Effect-Servo) and the [DMX effect](Effect-DMX) behave as before.

In a [model group](Model-Groups), a Servo or Servo 3D model always takes part as one pixel per servo, whatever the group's render style. With the *Per Preview* styles its servos are spread across the model's place in the preview, so an effect sweeping across the group moves the servos in turn.

### Check Sequence servo warnings

After the sequence is rendered, [Check Sequence](Menus-Tools#check-sequence) follows each Servo and Servo 3D model's output and warns, in **Sequence Issues**, when:

| Warning | When |
| --- | --- |
| *the cylinder is sent back before its stroke finishes* | A cylinder is told to change direction while it is still part way through a stroke (shorter than its **Extend Time** or **Retract Time**) |
| *asked to move faster than its travel time of ... ms allows* | A proportional servo with a **Travel Time** falls behind the position the sequence asks for |
| *Air supply '...': up to ... cylinders move at once but it can feed ...* | More cylinders sharing an **Air Supply** move at the same moment than its **Air Max** |
| *the cylinder is left extended when the sequence ends* | A cylinder is still told to be out at the end of the sequence |

Each warning gives the number of times and the first time it happens.

![A Moving Head (DmxMovingHeadAdv) model selected on Layout › Models, with Color Properties expanded: Color Type ColorWheel, the wheel channel and each wheel colour with its DMX value](images/layout/dmx-moving-head-color-properties.png)

## Models that follow a moving part (Motion Parent)

Pixels, props or other models can ride on a moving part of a Servo, Servo 3D or Skull model, so in the preview they move with it: pixels on a waving arm, or a pop-up skull's eyes.

1. Lay the model (for example a pixel string or a Custom model) out over the moving part at its **rest position**.
2. In the model's settings, set **Motion Parent** to the Servo, Servo 3D or Skull model. Only models with moving parts are listed.
3. Pick the **Motion Part** it follows:

| Motion Parent type | Motion Part choices |
| --- | --- |
| Servo | **Servo 1**, **Servo 2**, ... (one per servo) |
| Servo 3D | **Mesh 1**, **Mesh 2**, ... (one per motion mesh) |
| Skull | **Head** or **Jaw** |

The model then follows that part's movement in the House Preview as the sequence plays. On the Layout tab it stays where you laid it out, so it can still be placed and edited. A Motion Parent can itself have a Motion Parent (a skull on an arm on a body), up to 8 levels deep.

To share a whole prop, for example a servo plus the pixels that ride on it, select all of its models and use **Export xLights Model** from the right-click menu. They are saved as one multi-model `.xmodel` file; when it is imported (see [Download/Import Models](Download-Import-Models#import-custom)) the models keep their positions relative to one another, and the Motion Parent links between them are kept even when the models are given new names.

<!-- SCREENSHOT: House Preview of a Servo model arm with a pixel line set to Motion Parent = the servo, Motion Part = Servo 1, shown part-way through its swing -->

## In this section

- [DMX Moving Head Advance](DMX-Moving-Head-Advance)
- [DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models](DMX-Effect-Models)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-ui-wx/modelproperties/adapters/Dmx*PropertyAdapter.cpp, src-core/models/DMX/DmxShutterAbility.cpp, src-core/models/DMX/DmxOpticsAbility.cpp, src-core/models/DMX/DmxGoboAbility.cpp, src-core/models/DMX/DmxGoboImages.cpp, src-core/models/DMX/DmxPrismAbility.cpp, src-core/models/DMX/DmxColorAbilityWheel.cpp, src-core/XmlSerializer/GdtfParser.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, src-core/models/Model.cpp, src-ui-wx/modelproperties/helpers/DmxAbilityPropertyHelpers.cpp, src-ui-wx/modelproperties/helpers/DmxComponentPropertyHelpers.cpp, src-ui-wx/modelproperties/adapters/SkullConfigDialog.cpp, src-ui-wx/modelproperties/adapters/ServoConfigDialog.cpp, src-core/models/DMX/*, src-ui-wx/layout/LayoutPanel.cpp, src-core/models/DMX/ServoMotion.cpp, src-core/models/DMX/Servo.cpp, src-core/diagnostics/SequenceChecker.cpp); originally from manual chapters/chapter-four-tabs/models/dmx-model.md -->
