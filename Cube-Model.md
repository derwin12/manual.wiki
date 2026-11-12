# Cube Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Cube Model**

![](images/manual/image-611.png)

The Cube model is a 3D grid of nodes: width x height x depth. Use it for pixel cubes, rows of pixel or "peace" stakes, boxes, and 3D grids, or switch its **Shape** to **Cylinder** for a round tube of rings. Although the model is 3D, effects are rendered onto it as a 2D buffer. A new Cube is created as 5 x 5 x 5 with **Horizontal Left/Right** wiring.

![Properties of a Cube model](images/layout/model-properties-cube.png)

## Settings

These are the Cube-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

With a single-node string type (for example a dumb RGB string, where the whole cube is one set of channels) the preview still draws a light at every position of the cube, all in the same colour.

| Setting | Meaning |
| --- | --- |
| **Shape** | **Cube** lays the nodes out as a rectangular box. **Cylinder** wraps each layer into a ring and stacks the rings into a round tube. See [Shape](#shape). |
| **Starting Location** | The corner where the wiring starts: **Front Bottom Left**, **Front Bottom Right**, **Front Top Left**, **Front Top Right**, **Back Bottom Left**, **Back Bottom Right**, **Back Top Left**, **Back Top Right**. |
| **Direction** | How the wiring runs through the nodes, seen from the front: **Vertical Front/Back**, **Vertical Left/Right**, **Horizontal Front/Back**, **Horizontal Left/Right**, **Stacked Front/Back**, **Stacked Left/Right**. Vertical runs go up and down, horizontal runs go across, and Stacked wires a whole layer before moving to the next. See the examples below. |
| **Strand Style** | **Zig Zag**: the wiring winds back and forth. **No Zig Zag**: each run starts back at the same side. **Aternate Pixel** (spelled this way in the grid): the wiring skips every other node on the way out and fills the skipped nodes on the way back. |
| **Layers All Start in Same Place** | When ticked, every layer's wiring starts from the same corner. |
| **Width** | Nodes across. 1-100. Labelled **Circumference** (nodes around each ring) when **Shape** is Cylinder. |
| **Height** | Nodes high. 1-100. |
| **Depth** | Nodes deep. 1-100. Labelled **Layers** (number of rings) when **Shape** is Cylinder. |
| **Hollow %** | Cylinder only. Inner radius as a percentage of the outer radius: 0 is solid, 99 a thin shell. 0-99. |
| **Row Offset** | Cube only. **None** keeps the layers aligned; **Positive** or **Negative** shifts every other layer half a node to one side, for staggered (brick-pattern) layouts. |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. 1-1000. |

## Shape

* **Cube**: the layers are stacked as a rectangular box using **Width**, **Height** and **Depth**. **Row Offset** can stagger alternate layers.
* **Cylinder**: each layer is bent into a ring. **Width** becomes **Circumference**, **Depth** becomes **Layers**, and **Hollow %** replaces **Row Offset**.

## Strand Style

#### Zig Zag
![](images/manual/image-17.png)

#### No Zig Zag
![](images/manual/image-25.png)

#### Aternate Pixel
![](images/manual/image-14.png)

## Layers All Start in Same Place

![](images/manual/image-62.png)

Each layer's wiring starts in the same corner, bottom left in this example.

## Example configurations

#### 3W x 3H x 3D, Front Bottom Left, Horizontal Left/Right, Zig Zag

![](images/manual/2022-08-01-23h15-41.png)

#### 3W x 3H x 3D, Front Bottom Left, Vertical Left/Right, Zig Zag

![](images/manual/2022-08-01-23h14-26.png)

#### 3W x 3H x 3D, Front Bottom Left, Horizontal Front/Back, Zig Zag

![](images/manual/image-54.png)

#### 3W x 3H x 3D, Front Bottom Left, Stacked Left/Right, Zig Zag

![](images/manual/image-51.png)

## Wiring View

Right-click a Cube on the layout and choose **Wiring View** to see the node order. For Cube models the **3D (drag to rotate)** box is ticked by default, which places each node at its real depth; drag to turn the cube. The **Text Size** slider changes the size of the node numbers.

![Wiring View of a 5x5x5 Cube in 3D mode](images/layout/cube-wiring-view-3d.png)

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/CubePropertyAdapter.cpp, src-core/models/CubeModel.cpp, src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/models/cube-model.md -->
