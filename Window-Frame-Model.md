# Window Frame Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Window Frame Model**

![](images/manual/base648543fa503852717f.png)

The Window Frame model is a rectangle of lights around a window, or three sides of one around a door. A new Window Frame has 16 lights across the top, 50 down each side and 16 across the bottom.

**# Lights Top** is the number of lights across the top. **# Lights Left/Right** is the number down each side; both sides are assumed to be the same length. **# Lights Bottom** is the number across the bottom, and can be 0 for a door frame. **Starting Location** is the corner where node 1 is, and **Direction** is the way the string runs around the frame.

> [!WARNING]
> Check the Node Layout and Wiring View to make sure the model matches your frame. Depending on the number of lights per side and the Direction and Starting Location, the wiring can change.

![Properties of a Window Frame model](images/layout/model-properties-window-frame.png)

## Settings

These are the Window Frame-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Lights Top** | Lights across the top of the frame. 0-1000. |
| **# Lights Left/Right** | Lights down each side; used for both sides. 0-1000. |
| **# Lights Bottom** | Lights across the bottom. 0 for a door frame. 0-1000. |
| **Starting Location** | Corner where node 1 is: **Top Left**, **Top Right**, **Bottom Left**, **Bottom Right**. |
| **Direction** | **Clockwise** or **Counter Clockwise**. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/WindowFramePropertyAdapter.cpp, src-core/models/WindowFrameModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/window-frame-model.md -->
