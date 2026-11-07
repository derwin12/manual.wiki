# Spinner Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Spinner Model**

The Spinner model is a set of arms (spokes) radiating from a centre, as on pixel spinner props. It can be a full circle or a fan of any angle. A new Spinner is 1 string with 5 arms of 10 lights.

![](images/manual/base648152e4bf0a45d7bc.png)

**Starting Location** sets where node 1 is and also describes how the arms are wired:

* **Center** options: wired from the centre. Node 1 is at the centre (red box above) and the lights run outwards on every arm.
* **End** options: wired from the outside. Node 1 is at the tip of an arm (green box above) and the lights run inwards on every arm.
* **Center Alternate** options: each arm is wired out and back, using every other light on the way out and the rest on the way back.

Each option comes in a clockwise and a counter-clockwise version, which sets the order the arms are visited in.

Tick **Zig-Zag Start** if the wiring changes direction from arm to arm: in on one arm, out on the next, and so on.

<!-- SCREENSHOT: Spinner model selected on Layout > Models, Model Properties grid -->

## Settings

These are the Spinner-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. Normally 1. 1-640. |
| **Arms/String** | Number of arms (spokes) on each string. 1-250. |
| **Lights/Arm** | Number of nodes on each arm. 0-200. |
| **Hollow %** | Size of the empty centre, as a percentage of the arm length. 0-80. |
| **Start Angle** | Angle of the first arm, in degrees. -360 to 360. |
| **Arc** | Angle the arms are spread over: 360 for a full circle, 180 for a half circle, or anything in between. 1-360. |
| **Starting Location** | **Center Counter Clockwise**, **Center Clockwise**, **End Counter Clockwise**, **End Clockwise**, **Center Alternate Counter Clockwise**, **Center Alternate Clockwise**. |
| **Zig-Zag Start** | Wiring changes direction from arm to arm. Greyed out for the **Center Alternate** options. |

> [!TIP]
> From 2026.20, **Symmetrize (Rotational)** (right-click in the SubModels tab) is available again on full-circle Spinners (**Arc** 360). Define a submodel for one arm and it generates the rotated copies. It is not offered when the arc is less than 360.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/SpinnerPropertyAdapter.cpp, src-core/models/SpinnerModel.cpp, src-core/models/SubModelSymmetrize.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/spinner-model.md -->
