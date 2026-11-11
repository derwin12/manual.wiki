# DMX Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **DMX Model**

DMX models represent fixtures that are controlled channel by channel rather than as strings of pixels: generic DMX devices, floodlights, moving heads, servos and animatronic skulls. Each DMX model has a number of channels, and its settings say which of those channels does what (red, pan, shutter and so on), so effects such as the Moving Head and Servo effects can drive the fixture and the layout can draw it.

## Adding a DMX model

Click the **DMX** button in the model bar and pick the kind of fixture:

| Menu item | Use it for |
| --- | --- |
| **General** | Any generic DMX fixture, for example a 3/4-channel RGB(W) light, or a fog or smoke machine. |
| **Floodlight** | A multi-channel flood or wash light, drawn as a single light. |
| **Area Flood** | A floodlight variant with a different layout drawing. Same settings as Floodlight. |
| **Moving Head Adv** | A moving head drawn with 3D meshes, with detailed pan/tilt motor setup and Position Zones. See [DMX Moving Head Advance](DMX-Moving-Head-Advance). |
| **Moving Head** | A moving head drawn with a simple 2D or 3D style. |
| **Servo** | One or more hobby servos (8 or 16 bit), drawn with images. |
| **Servo 3D** | Servos that move 3D meshes. Only offered when the layout is in 3D mode. |
| **Skull** | An animatronic skull with jaw, pan, tilt, nod and eye servos, including Skulltronix skulls. |

![DMX button menu](images/layout/dmx-menu.png)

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

### Shutter, Dimmer and Beam properties

Floodlights and moving heads have these groups.

| Setting | Meaning |
| --- | --- |
| **Shutter Channel** | The shutter channel. 0-512. |
| **Shutter Open Threshold** | -255 to 255. A positive value: the shutter is open (the beam is drawn) when the channel is at or above this value. A negative value: open when the channel is at or below the value without its sign. |
| **Shutter On Value** | The value sent to open the shutter (used, for example, by the Moving Head effect's **Enable Shutter** option). 0-255. Check Sequence warns if a shutter channel has an On Value of 0. |
| **Dimmer Channel** | Moving heads: the dimmer channel. 0-512. |
| **Beam Display Length** | How long the beam is drawn on the layout. 0-100. |
| **Beam Display Width** | How wide the beam is drawn. 0.01-150. |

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

## Servo settings

Each servo group (on Servo, Servo 3D and Skull models) has:

| Setting | Meaning |
| --- | --- |
| **Channel** | The servo's channel. 0-512. |
| **Min Limit** / **Max Limit** | The lowest and highest value sent to the servo. 0-255, or 0-65535 for 16-bit servos. |
| **Range of Motion** | How far the servo moves over its range, used to draw it. |
| **Servo Style** | What the servo moves: **Translate X**, **Translate Y**, **Translate Z**, **Rotate X**, **Rotate Y**, **Rotate Z**. |
| **Pivot Offset X** / **Y** / **Z** | Rotate styles only: where the pivot point is (Z only on 3D models). |
| **Contoller Min Limit**, **Controller Max Limit**, **Controller Reverse**, **Controller Zero Behavior** (**Hold**, **Min**, **Max**, **Center**, **Stop PWM**), **Controller DataType** (**Scaled**, **Absolute**, **1/2 Absolute**, **2x Absolute**) | Shown only when the model is on a PWM port of a controller that supports PWM; these are sent to the controller to set up the servo output. |

![A Moving Head (DmxMovingHeadAdv) model selected on Layout › Models, with Color Properties expanded: Color Type ColorWheel, the wheel channel and each wheel colour with its DMX value](images/layout/dmx-moving-head-color-properties.png)

## In this section

- [DMX Moving Head Advance](DMX-Moving-Head-Advance)

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/Dmx*PropertyAdapter.cpp, src-ui-wx/modelproperties/helpers/DmxAbilityPropertyHelpers.cpp, src-ui-wx/modelproperties/helpers/DmxComponentPropertyHelpers.cpp, src-ui-wx/modelproperties/adapters/SkullConfigDialog.cpp, src-ui-wx/modelproperties/adapters/ServoConfigDialog.cpp, src-core/models/DMX/*, src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/models/dmx-model.md -->
