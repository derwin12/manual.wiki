# Sphere Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Sphere Model**

![](images/manual/image-521.png)

The Sphere model wraps a matrix of strings around a ball. Each string runs from the bottom of the sphere to the top, and the strings are spaced around it like lines of longitude. Use it for pixel spheres and part-spheres such as domes. A new Sphere is 10 strings of 10 nodes.

Most settings work the same as on the [Matrix Model](Matrix-Model). The Sphere replaces **Direction** with the shape settings below.

![Properties of a Sphere model](images/layout/model-properties-sphere.png)

## Settings

These are the Sphere-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Degrees** | How far around the sphere the strings go: 360 is a full sphere, 180 half of one. 45-360. |
| **Southern Latitude** | Latitude of the lowest node, which sets how far above the bottom pole the strings start. -89 to -1. |
| **Northern Latitude** | Latitude of the highest node, which sets how far below the top pole the strings end. 1 to 89. |
| **Alternate Nodes** | Uses every other node on the way out and fills the gaps on the way back, so a string starts and ends at the same end. Greyed out when **Don't Zig Zag** is ticked. |
| **Don't Zig Zag** | Every strand runs the same way instead of folding back. Greyed out when **Alternate Nodes** is ticked. |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. 1-10000. |
| **Nodes/String** | Number of nodes on each string. 1-10000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Strands/String** | Number of folds per string: 1 has no fold, 2 folds each string once. 1-2500. Must divide evenly into **Nodes/String**. |
| **Starting Location** | Where node 1 is: **Top Left**, **Top Right**, **Bottom Left**, **Bottom Right**. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/SpherePropertyAdapter.cpp, src-ui-wx/modelproperties/adapters/MatrixPropertyAdapter.cpp, src-core/models/SphereModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/sphere-model.md -->
