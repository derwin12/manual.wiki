# Candy Cane Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Candy Cane Model**

The Candy Cane model draws one or more candy canes (a straight stick with a curved crook) in a row. It suits pixel or traditional-light canes along a path or driveway. A new Candy Cane model is created as 3 canes of 18 nodes each.

It is a three-point model: the green handle marks the start, the blue handle the end, and the top handle rotates the canes. You can also set the angle with **Cane Rotation**.

![](images/manual/base6431c3e69dc8418eeb.png)

In this example the model has three canes of 18 nodes each. With RGB pixels that is 54 nodes, or 162 channels.

<!-- SCREENSHOT: Candy Cane model selected on Layout > Models, Model Properties grid -->

## Settings

These are the Candy Cane-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Canes** | Number of canes in the model. 1-20. |
| **Nodes Per Cane** | Number of nodes in each cane. 1-250. Labelled **Lights Per Cane** when the String Type is a single-colour (single node) type. |
| **Lights Per Node** | Number of physical lights each node drives. 1-250. Hidden for single-node string types. |
| **Height** | Height multiplier for the canes (default 1.0). Decimal value, steps of 0.1. |
| **Cane Rotation** | Rotates the canes. -180 to 180. Also set by dragging the top handle. |
| **Reverse** | Turns the crook to face the other way. Greyed out when **Sticks** is ticked. |
| **Sticks** | Draws each cane as a straight stick with no crook. |
| **Alternate Nodes** | For canes where the wiring runs up one side and back down: every other hole is used on the way up and the rest on the way down, so no splice is needed at the top. Greyed out for single-node string types. |
| **Starting Location** | Which end the wiring starts at: **Green Square** or **Blue Square**. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/CandyCanePropertyAdapter.cpp, src-core/models/CandyCaneModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/candy-cane-model.md -->
