# Arches Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Arches Model**

The Arches model draws one or more arches (half circles or shallower arcs) side by side. Use it for pixel or traditional-light arches, including a run of identical arches driven as one model, and for multi-layer (concentric) arches such as "rainbow" arches.

A new Arches model is created as one arch of 50 nodes. It is a three-point model: the green and blue handles mark the ends, and the third handle sets the arch height.

![](images/manual/image-597.png)

The example above is two arches of 25 nodes each (50 nodes in total), built as one model with **# Arches** set to 2.

![Properties of an Arches model](images/layout/model-properties-arches.png)

## Layered arches

Tick **Layered Arches** to build a multi-layer arch made of concentric rows of nodes. The grid then swaps **# Arches** / **Nodes Per Arch** / **Gap Between Arches** for **Nodes**, **Layers**, **Hollow %** and **Zig-Zag Layers**, and **Starting Location** gains inside/outside choices.

![](images/manual/image-286.png)

When **Layers** is more than 1, a node count appears for each layer: the first is labelled **Inside**, the last **Outside**, and the ones between **Layer 2**, **Layer 3**, and so on. **Nodes** is updated to the total of the layer counts.

![Layered Arches ticked, Layers expanded to show a node count per layer](images/layout/arches-layered-properties.png)

![A four-layer arch with Hollow % set to 70](images/layout/arches-layered-preview.png)

## Settings

These are the Arches-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Layered Arches** | Switches between a row of single arches (off) and one multi-layer arch (on). Turning it on sets the model to a single arch with one layer. |
| **# Arches** | Number of separate arches in the model. 1-100. Single-arch mode only. |
| **Nodes Per Arch** | Number of nodes in each arch. 1-1000. Single-arch mode only. |
| **Nodes** | Total number of nodes in the layered arch. 1-10000. Layered mode only; follows the sum of the layer counts. |
| **Layers** | Number of concentric layers, 1-100. With more than one layer, each layer gets its own node count (**Inside**, **Layer 2** ... **Outside**, 1-1000 each). Layered mode only. |
| **Hollow %** | How much of the arch's height is left empty under the innermost layer. 0-95. Layered mode only. |
| **Zig-Zag Layers** | Layered mode only. When ticked, the wiring reverses direction on each layer instead of every layer starting at the same end. |
| **Lights Per Node** | Number of physical lights each node drives (for example 3 for a 3-LED pixel). 1-250. |
| **Arc Degrees** | How much of a circle each arch spans. 180 is a half circle, 90 a quarter circle. 1-180. |
| **Arch Tilt** | Tilts the arches left or right, useful for arches on a slope. -180 to 180. |
| **Gap Between Arches** | Space left between neighbouring arches. 0-500. Single-arch mode only. |
| **Starting Location** | Where the wiring starts. Single-arch mode: **Green Square** or **Blue Square**. Layered mode: **Green Square Inside**, **Green Square Outside**, **Blue Square Inside**, **Blue Square Outside**. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/ArchesPropertyAdapter.cpp, src-core/models/ArchesModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/arches-model.md -->
