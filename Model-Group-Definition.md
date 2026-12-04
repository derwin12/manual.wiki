# Model Group Definition

[Quick Start Guide](Quick-Start-Guide) › **Model Group Definition**

A **model group** is a collection of models. Dropping an effect on a group plays it across all the models in it, which saves a lot of time. Groups are optional and you can add them at any time, but it is good practice to put every model in at least one group.

A model can be in more than one group. In this example *Arch1* goes into two groups: *All Models Group* (every model in the show) and *Arches Group* (just the arches).

## Create a Group

1. On the **Layout** tab, click the **Groups** page in the left panel.
2. Right-click in the list and choose **Add Empty Group**.
3. Type the name `All Models Group` and click **OK**. The new group appears in the list; click it (if it is not already selected) to show its settings below the list.
4. In the **Add to Group** list (left), select *Arch1* and click the right arrow button to move it to **Models in Group** (right). Double-clicking a model, or dragging it across, does the same.

![Group Settings with the Add to Group and Models in Group lists](images/layout/group-models-lists.png)

## Add a Second Group

1. Right-click the Groups list again, choose **Add Empty Group** and name it `Arches Group`.
2. Add *Arch1* to it in the same way.
3. Click **Save** at the bottom of the Layout tab. This saves the groups along with every other change to the layout, models and controllers since the last save.

You now have one model, *Arch1*, that belongs to both *All Models Group* and *Arches Group*.

> [!TIP]
> A quicker way: select several models in the Models list (or in the preview), right-click and choose **Create Group from Selections**.

To rename, clone or delete a group later, right-click it in the Groups list and choose **Rename Group**, **Clone Group** or **Delete Group**. You can also rename the selected group by typing a new name in the **Name** box at the top of its settings and pressing Enter.

![The Groups page](images/layout/groups-list.png)

See [Model Groups](Model-Groups) for all the group settings, including how the group's render buffer is laid out.

Next: [Creating a New Sequence](Creating-a-New-Sequence)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/layout/ModelGroupPanel.cpp) and the Model-Groups and Layout-Tab pages; originally from manual chapters/chapter-two-quick-start-guide/model-group-definition.md -->
