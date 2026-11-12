# Star Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Star Model**

![A new Star model: 5 points, 50 nodes](images/layout/star-default.png)

The Star model draws a star outline with any number of points, optionally as several nested stars (layers). A new Star is one string of 50 nodes with 5 points, starting at **Bottom Ctr-CW**.

**# Strings** is normally 1 and **Nodes/String** is the number of nodes on the star. **Starting Location** says where node 1 is and which way the string runs. **Outer to Inner Ratio** sets how pointed the star is: the radius of the points divided by the radius of the inner corners.

## Layers

**Layers** sets the number of nested stars. With more than one layer, a node count appears for each: the innermost is labelled **Inside**, the outermost **Outside**, and the ones between **Layer 2**, **Layer 3**, and so on. When **# Strings** is 1, **Nodes/String** is updated to the total of the layer counts. **Inner Layer %** then sets the size of the innermost star as a percentage of the outermost one.

![Properties of a Star model](images/layout/model-properties-star.png)

## Settings

These are the Star-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. Normally 1. 1-640. |
| **Nodes/String** | Number of nodes on each string. 1-10000. Labelled **Lights/String** for single-colour (single node) string types. |
| **# Points** | Number of points on the star. 1-250. |
| **Starting Location** | Where node 1 is and which way the string runs: **Top Ctr-CCW**, **Top Ctr-CW**, **Top Ctr-CCW Inside**, **Top Ctr-CW Inside**, **Bottom Ctr-CW**, **Bottom Ctr-CCW**, **Bottom Ctr-CW Inside**, **Bottom Ctr-CCW Inside**, **Left Bottom-CW**, **Left Bottom-CCW**, **Right Bottom-CW**, **Right Bottom-CCW**. |
| **Layers** | Number of nested stars, 1-100. With more than one, each layer gets a node count (**Inside**, **Layer 2** ... **Outside**, 1-1000 each). |
| **Outer to Inner Ratio** | How pointed the star is: outer (point) radius divided by inner radius. Values below 1 are treated as 1. |
| **Inner Layer %** | Shown when there is more than one layer. Size of the innermost star as a percentage of the outermost. 0-100. |

> [!TIP]
> From 2026.20, **Symmetrize (Rotational)** (right-click in the SubModels tab) is available on Star models again. Define a submodel for one point and it generates the rotated copies.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/StarPropertyAdapter.cpp, src-core/models/StarModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/star-model.md -->
