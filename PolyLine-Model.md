# PolyLine Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **PolyLine Model**

![](images/manual/base649c15adbfe91d234f.png)

The Poly Line model is one string of lights drawn as a chain of straight or curved segments, instead of several separate line models. Use it for roof lines, rafters, fences and outlines where the lights turn corners. With a **Drop Pattern** it can also act as icicles that follow a shaped roof line. A new Poly Line has 50 nodes.

## Drawing a poly line

Select the Poly Line button and drag on the layout to draw the first segment. Click once at the end of each segment to start the next one, and click again to finish. Press **Esc** to stop drawing. You can then drag any of the green or blue handles to reshape the model.

By default the nodes are spread evenly along the whole line. If you set the size of a segment yourself (see **Segments** below) the model stops spreading the lights automatically and uses your segment sizes; changing **# Nodes** turns automatic spreading back on.

![Properties of a Poly Line model](images/layout/model-properties-polyline.png)

## Settings

These are the Poly Line-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Nodes** | Total number of nodes in the whole model. 1-10000. Labelled **# Lights** for single-colour (single node) string types. |
| **Lights/Node** | Number of physical lights each node drives. 1-300. Not shown for single-node string types. |
| **Strings** | Number of strings, typically the number of controller connections (ports) the prop uses. 1-48. |
| **Start Nodes** | Shown when **Strings** is more than 1. One entry per string (**String1**, **String2**, ...) giving the node number where that string begins. |
| **Starting Location** | Which end the wiring starts at: **Green Square** or **Blue Square**. |
| **Drop Pattern** | Lets the poly line act as icicles: a comma-separated list of how many nodes hang on each drop, for example `3,4,5,4`, repeated along the line. `1` (the default) is a plain line. |
| **Alternate Drop Nodes** | Wires each drop down one side and back up the other (every other position on the way down, the rest on the way back) so no splice is needed at the bottom. |
| **Height** | Vertical spacing of the nodes in the drops. A negative value makes the drops go up instead of down. |
| **Segments** | One entry per segment (**Segment 1**, **Segment 2**, ...) with the number of nodes in it. Clicking an entry highlights that segment on the layout. Setting a segment to 0 hides an unwanted in-between line. |
| **Corner Settings** | One entry per point (**Corner 1** ... ) saying which segment gets the light at that corner: **Leading Segment** (the segment arriving at the corner), **Trailing Segment** (the segment leaving it) or **Neither** (no light on the corner; the lights either side are spaced evenly from it). |

## Right-click options

Right-click a poly line on the layout for these options:

* **Enter Segment Size**: right-click a segment (it turns red) to type its number of nodes.
* **Add Point**: on a straight segment, choose **Add Point** to split it in two. The number of segments goes up by one, and you can then set the new segment's size in **Segments**.
* **Delete Point**: right-click a point to remove it.
* **Define Curve** / **Remove Curve**: turn the selected segment into a curve, or back into a straight line.
* **Swap Start/End**: reverse the whole model so it runs the other way without redrawing it.

![](images/manual/base64a95e00358de6da6f.png)

### Curved segments

Right-click a segment so it turns red, then choose **Define Curve**. Grab one end of the segment and drag in the direction you want the line to bend, then do the same at the other end. Pink dots mark the end of the curve you are working on.

![](images/manual/base64cabb591cf7fac6c4.png)![](images/manual/base641365dd0fa3d7ef9f.png)![](images/manual/base64788744baf977a3ce.png)![](images/manual/base64f6c2eae759c90478.png)![](images/manual/base646442f5e135df919f.png)

Click the curved line to show two straight red control bars, one from each end. Drag the end of a bar to stretch or move the curve.

![](images/manual/base64b6e434f60c9acaa8.png)![](images/manual/base64872efc1279912f11.png)![](images/manual/base64f697d72a1a59db56.png)

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/PolyLinePropertyAdapter.cpp, src-core/models/PolyLineModel.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/polyline-model.md -->
