# DMX Moving Head Advance

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › [DMX Model](DMX-Model) › **DMX Moving Head Advance**

The Moving Head Adv model is a moving head drawn from 3D meshes (base, yoke and head), with detailed pan and tilt motor settings so the layout matches what the real fixture does. Add one with **DMX > Moving Head Adv** in the model bar. Older shows with "Moving Head 3D" models are converted to Moving Head Adv when they load.

![Properties of a Moving Head Adv model](images/layout/model-properties-dmx-moving-head.png)

## Setting up a head

* Fill in the channels the same way as for other moving heads (see [DMX Model](DMX-Model)).
* Use the **Orient to Zero (deg)** settings to turn the head on the layout so it looks the way the real head does when pan and tilt are sent 0, which is usually its power-up position. This is the *Zero* position.
* xLights also uses a common *Home* position: the head pointing up and facing forward. Moving Head effect positions are relative to Home.
* To check Home, create a blank sequence, drop a Moving Head effect on the head and click the centre of the position grid, which sends Pan = 0, Tilt = 0. If the head on the layout does not point up and forward, adjust **Orient Forward (deg)** (pan) and **Orient Up (deg)** (tilt), then click the effect again to see the change. An effect that sets raw channel values points the head at Zero; the Moving Head effect applies the Home offset.

## Settings

Name, start channel, controller connection and the other settings shared by all models are described in [Model Settings](Model-Settings). **# Channels**, **Number of Fixed Channels**, colour, dimmer and shutter settings (including **Shutter Ranges**), and the **Zoom, Iris, Focus & Frost**, **Gobo Wheels** and **Prism** groups, are the same as on other moving heads and are described on [DMX Model](DMX-Model#moving-head).

| Setting | Meaning |
| --- | --- |
| **Fixture** | **MH1**-**MH8**: where this head sits in a row of heads, so effects that spread (fan) several heads know how to space them. More than one head can share a position. |
| **PanMotor**, **TiltMotor** | Motor settings, below. |
| **Color Type** | **RGBW**, **ColorWheel**, **CMYW** or **Unused**. |
| **Beam Display Length**, **Beam Display Width** | Size of the beam drawn on the layout. |
| **Beam Orientation** | Turns the drawn beam around the pan axis relative to the head mesh, 0-360, for meshes that do not face the same way as the default. |
| **Beam Y Offset** | Moves the point the beam is drawn from up the head, 0-500. |
| **BaseMesh**, **YokeMesh**, **HeadMesh** | The 3D objects used to draw the fixture: **ObjFile** (a Wavefront .obj file), **Mesh Only** (draw as a wireframe), **Brightness** (0-100), **Offset X/Y/Z**, **ScaleX/Y/Z** and **RotateX/Y/Z** (-180 to 180). |
| **Zones** | Under **Position Zones**: click to open the Position Zones editor, below. |

## Motor settings

**PanMotor** and **TiltMotor** each have:

| Setting | Meaning |
| --- | --- |
| **Channel (Coarse)** | The main pan (or tilt) channel. Required. 0-512. |
| **Channel (Fine)** | The fine channel of a 16-bit head. Optional; 0 disables it. |
| **Min Limit (deg)** | Pan: how far the head may turn left from facing forward. Tilt: how far it may tilt back from pointing up. -180 to 0. |
| **Max Limit (deg)** | Pan: how far the head may turn right from facing forward. Tilt: how far it may tilt forward from pointing up. 0 to 180. |
| **Range of Motion (deg)** | Total number of degrees the motor turns over its full DMX range (0-255, or 0-65535 with a fine channel). |
| **Orient to Zero (deg)** | Degrees to turn the head on the layout so it matches the real head at value 0. 0-360. |
| **Orient Forward (deg)** (pan) / **Orient Up (deg)** (tilt) | Degrees from the Zero position to Home (facing forward / pointing up). 0-360. |
| **Slew Limit (deg/sec)** | How fast the real motor can turn, so the layout moves at the same speed. 0-500. |
| **Speed Channel** | Optional channel that scales the Slew Limit: 0-255 gives 0-100% of the Slew Limit. Leave at 0 to always move at the full Slew Limit. |
| **Reverse Rotation** | Tick if the head turns the other way (counter-clockwise) as the value goes up. |
| **Upside Down** | Tick if the head is mounted upside down. |

## Position Zones

A Position Zone is a box of pan and tilt values. While the head's coarse pan and tilt values are both inside a zone, xLights sends a value you choose to a channel you choose. A typical use is to close the shutter or turn the dimmer down whenever the head would point somewhere it should not, such as a neighbour's window.

Click **Zones** to open the **Position Zones** editor. **Add Zone** and **Delete Zone** manage the list. Each zone has:

| Field | Meaning |
| --- | --- |
| **Label** | A name for the zone. |
| **Pan Min**, **Pan Max** | The pan range of the zone, in DMX values (0-255). |
| **Tilt Min**, **Tilt Max** | The tilt range of the zone, in DMX values (0-255). |
| **Channel** | The fixture channel to override while the head is in the zone. |
| **Value** | The value (0-255) to send on that channel. |

**Export Zones...** copies selected zones to other Moving Head Adv props, and **Import Zones...** copies the zones from another prop.

Zones are applied when the sequence is rendered. They can be switched off with **Enable Position Zones** under **Moving Head Adv - Position Zones** in [Preferences > Other](Preferences-Other), which also has **Show Zone Indicator in Preview**.

![The Position Zones editor with two zones](images/layout/position-zones-editor.png)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-ui-wx/modelproperties/adapters/DmxMovingHeadAdvPropertyAdapter.cpp, src-ui-wx/modelproperties/helpers/DmxAbilityPropertyHelpers.cpp, src-ui-wx/modelproperties/helpers/DmxComponentPropertyHelpers.cpp, src-ui-wx/modelproperties/adapters/PositionZoneDialog.cpp, src-core/models/DMX/DmxMovingHeadAdv.cpp, src-core/render/RenderEngine.cpp, src-ui-wx/preferences/OtherSettingsPanel.cpp); originally from manual chapters/chapter-four-tabs/models/dmx-model/dmx-moving-head-advance.md -->
