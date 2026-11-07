# Wreath Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Wreath Model**

> [!WARNING]
> Deprecated: use the [Circle Model](Circle-Model) instead. There is no Wreath button in the model bar, but Wreath models in existing layouts still load and can be edited.

The Wreath model is a single ring of lights. **# Strings** is the number of strings connected to the controller, and **Nodes/String** is the number of nodes (pixels) on each string.

![Properties of a Wreath model](images/layout/model-properties-wreath.png)

## Settings

These are the Wreath-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. 1-640. |
| **Nodes/String** | Number of nodes on each string. 1-640. Labelled **Lights/String** for single-colour (single node) string types. |
| **Starting Location** | Where node 1 is and which way the string runs: **Top Ctr-CCW**, **Top Ctr-CW**, **Bottom Ctr-CW**, **Bottom Ctr-CCW**. |

> [!TIP]
> From 2026.20, **Symmetrize (Rotational)** (right-click in the SubModels tab) is available on Wreath models again. Define a submodel for one segment and it generates the rotated copies.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/WreathPropertyAdapter.cpp, src-core/models/WreathModel.cpp, src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/models/wreath-model.md -->
