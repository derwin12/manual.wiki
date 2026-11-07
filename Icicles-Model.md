# Icicles Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Icicles Model**

The Icicles model is a string of lights hung in drops of varying length, like icicle lights along a gutter. A new Icicles model is one string of 80 nodes with the drop pattern `3,4,5,4`.

![](images/manual/base64e285e6e00a774fb3.png)

It is a three-point model. Drag the green and top blue handles to set the ends of the run (for example to follow a sloped roof line), and drag the lower blue handle to shear the drops so they still hang straight down.

## Drop Pattern

**Drop Pattern** says how many nodes are on each drop, from the start of the string. With 80 nodes and a pattern of `3,4,5,4`, the first drop has 3 nodes, the next 4, then 5, then 4, and the pattern repeats until all 80 nodes are used.

With **Alternate Nodes** ticked, each drop is wired down one side and back up the other: every other position is used on the way down and the rest on the way back, so no splice is needed at the bottom.

![](images/manual/image-323.png)

![Properties of an Icicles model](images/layout/model-properties-icicles.png)

## Settings

These are the Icicles-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. Normally 1. 1-100. |
| **Nodes/String** | Number of nodes (pixels) on each string. 1-2000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Alternate Nodes** | Wires each drop down and back up, as described above. |
| **Drop Pattern** | Comma-separated list of the number of nodes on each drop, for example `3,4,5,4`. Repeats along the string. |
| **Starting Location** | Which end the wiring starts at: **Green Square** or **Blue Square**. |

## Export and import

Right-click an Icicles model on the layout and choose **Export xLights Model** to save it as an `.xmodel` file. Bring it into another layout with the **Import Custom** button in the model bar.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/IciclesPropertyAdapter.cpp, src-core/models/IciclesModel.cpp, src-core/models/ModelManager.cpp, src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/models/icicles-model.md -->
