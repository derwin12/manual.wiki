# Tree Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Tree Model**

![](images/manual/base64fa663a572ecc165b.png)

The Tree model is a matrix of strings bent into a cone, as on a mega tree or pixel tree. It can also be a flat tree against a wall, a ribbon tree or a spiral tree. A new Tree is 16 strings of 50 nodes with vertical strands.

The string settings (**# Strings**, **Nodes/String**, **Strands/String**, **Starting Location**) work as on the [Matrix Model](Matrix-Model). The Tree adds the shape settings below.

## Type

* **Round**: the classic tree with a round base.

  ![](images/manual/image-8.png)

* **Flat**: a flat base, for a tree against a wall.

  ![](images/manual/image-13.png)

* **Ribbon**: like Flat, but tapering to a single point at the top.

  ![](images/manual/image-56.png)

Flat and Ribbon trees are always 180 degrees. **Degrees**, **Rotation**, **Spiral Wraps**, **Bottom/Top Ratio** and **Perspective** can only be changed on Round trees.

## Example

A 360-degree mega tree with 15 strings of 50 pixels and **Strands/String** set to 2: each string goes up to the top of the tree and back down, so the tree is 30 strands around and each strand is 25 pixels long. Only half as many physical strings (controller ports) are needed as strands.

![Properties of a Tree model](images/layout/model-properties-tree.png)

## Settings

These are the Tree-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Type** | **Round**, **Flat** or **Ribbon**. |
| **Degrees** | How far around the tree the strands go: 360 for a full tree, 270 for three-quarters, 180 for half, or any other value. 1-360. Round trees only. |
| **Rotation** | Turns the strands around the tree by this many degrees, so the back strands do not line up exactly with the front ones on the layout. -360 to 360. Round trees only. |
| **Spiral Wraps** | How many times each strand wraps around the tree from bottom to top: 1.0 is one full wrap, 2.5 is two and a half. Negative values wrap the other way. With **# Strings** set to 1 this gives a spiral tree. -200 to 200. Round trees only. |
| **Bottom/Top Ratio** | Shape of the cone: 6 makes the bottom 6 times wider than the top, 1 gives a straight cylinder. A negative value makes the top the wider end. -50 to 50. Round trees only. |
| **Perspective** | How much the 2D layout tilts the tree to show its depth. 0-10. Round trees only. |
| **Alternate Nodes** | Uses every other node on the way up and fills the gaps on the way down, so a string starts and ends at the bottom. Greyed out when **Don't Zig Zag** is ticked. |
| **Don't Zig Zag** | Every strand starts at the same end (bottom, or left) instead of folding back. Greyed out when **Alternate Nodes** is ticked. |
| **Strand Direction** | **Vertical** (usual for trees) or **Horizontal** (for example for a tunnel). |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. 1-10000. |
| **Nodes/String** | Number of nodes on each string. A tree of 8 strings with 100 nodes per string has 800 nodes. 1-10000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Strands/String** | How many strands each string makes: 1 if it goes up once and ends, 2 if it goes up and comes back down. 1-2500. Must divide evenly into **Nodes/String**. |
| **Starting Location** | Where node 1 is: **Top Left**, **Top Right**, **Bottom Left**, **Bottom Right**. Usually **Bottom Left** for a tree wired left to right, **Bottom Right** for right to left. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/TreePropertyAdapter.cpp, src-ui-wx/modelproperties/adapters/MatrixPropertyAdapter.cpp, src-core/models/TreeModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/tree-model.md -->
