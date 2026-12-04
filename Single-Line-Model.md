# Single Line Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Single Line Model**

![](images/manual/base64cbf708843089b5ce.png)

The Single Line model is a straight run of lights between two points: a roof edge, a fence rail, a pole, a strip along a path. A new Single Line is one string of 50 nodes. For a line that turns corners, use a [PolyLine Model](PolyLine-Model).

Click the **Single Line** button and drag on the layout to draw it; press **Esc** to leave the drawing tool without drawing. Drag the green handle (the start) and the blue handle (the end) to place it. On the layout a perfectly horizontal or vertical line is highlighted, so you can line it up exactly.

**Starting Location** says which end is node 1. Set it to match the end that is connected to the controller (or to the end of the previous model on the same port). Many controllers can also reverse a port's direction.

To reverse a line quickly, right-click it on the layout and choose **Swap Start/End**. This swaps the two end points so the string runs the other way without redrawing it.

> [!NOTE]
> Check Sequence warns when a horizontal line has its green square to the right of the blue square, or a vertical line has its green square above the blue square, as drawing them the other way gives better render results. Use **Starting Location** to choose which end is node 1, rather than drawing the line backwards.

![Properties of a Single Line model](images/layout/model-properties-single-line.png)

## Settings

These are the Single Line-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings in the line, typically the number of controller connections. Usually 1. 1-100. |
| **Nodes/String** | Number of nodes (pixels) on each string. 1-10000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Lights/Node** | Number of physical lights each node drives. 1-300. Not shown for single-node string types. |
| **Starting Location** | Which end the wiring starts at: **Green Square** or **Blue Square**. |

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/modelproperties/adapters/SingleLinePropertyAdapter.cpp, src-core/models/SingleLineModel.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/single-line-model.md -->
