# Circle Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Circle Model**

The Circle model draws one or more concentric rings of nodes. Use it for pixel rings, circular props and "bullseye" props with several rings. A new Circle model is created as one ring of 50 nodes.

![](images/manual/base64ce80058f227636b5.png)

<!-- SCREENSHOT: Circle model selected on Layout > Models, Model Properties grid with Layers expanded -->

## Layers

**Layers** sets the number of concentric rings. With more than one layer, a node count appears for each ring: the innermost is labelled **Inside**, the outermost **Outside**, and the ones between **Layer 2**, **Layer 3**, and so on. When **# Strings** is 1, **Nodes/String** is updated to the total of the layer counts.

![](images/manual/base6437c0669337ad8541.png)

**Center %** sets how much of the circle is left empty in the middle. Lower values pull the inner rings towards the centre; higher values push them out towards the outer ring.

## Settings

These are the Circle-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings in the model, typically the number of controller connections the prop uses. 1-100. |
| **Nodes/String** | Number of nodes (pixels) on each string. 1-2000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Center %** | Size of the empty centre as a percentage of the radius. 0-100. |
| **Layers** | Number of concentric rings, 1-100, with a node count per ring (**Inside**, **Layer 2** ... **Outside**, 1-1000 each) when there is more than one. |
| **Starting Location** | Where the wiring starts and which way it runs: **Top Outer-CCW**, **Top Outer-CW**, **Top Inner-CCW**, **Top Inner-CW**, **Bottom Outer-CCW**, **Bottom Outer-CW**, **Bottom Inner-CCW**, **Bottom Inner-CW**. *Outer* starts on the outside ring and works inwards; *Inner* starts on the inside ring and works outwards. The default is **Bottom Outer-CW**. |

> [!TIP]
> From 2026.20, **Symmetrize (Rotational)** (right-click in the SubModels tab) is available on Circle models again: define a submodel for one segment and it generates the rotated copies around the circle.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/CirclePropertyAdapter.cpp, src-core/models/CircleModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/circle-model.md -->
