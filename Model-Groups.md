# Model Groups

[Layout Tab](Layout-Tab) › **Model Groups**

## Model Groups

A Model Group is a collection of models. Groups are optional but very useful: many effects can be sequenced on a group, and xLights then renders the effect across all the models in it.

A model can belong to more than one group. For example a model *Arch1* can belong to an *All Models* group as well as an *Arches* group.

You can also have models that are not in any group - for example a matrix that you want to sequence separately, so that dropping an effect on the *All Models* group does not affect the matrix.

Groups are listed on the **Groups** page of the Layout tab's left panel. It has its own filter box (see [Layout › Filter the Model List](Layout-Tab-Layout#filter-the-model-list)).

![The Groups page](images/layout/groups-list.png)

![Group Settings with the Add to Group and Models in Group lists](images/layout/group-models-lists.png)

### Add Group

- Right-click in the Groups or Models list and choose **Add Empty Group**. Enter a name and click OK.
- Or select several models (in the list or in the preview), right-click and choose **Create Group from Selections** (in the list) or **Create Group** (in the preview).

### Group Settings

Select a group on the Groups page to edit it in the pane below. Changes are saved to the group as you make them. The **Name**, **Tag Color** and **Aliases** controls share the top row.

**Default Layout Mode**, **Default Camera**, **Max Grid Size**, **Preview** and **Center Offset** are in a collapsible **More Settings** section. Click **More Settings** to hide or show them; xLights remembers whether it was open the next time. The **Show ...** checkboxes for the **Add to Group** list stay visible either way.

![Model Group Properties with More Settings open](images/layout/group-more-settings-expanded.png)

| Setting | Meaning |
|---|---|
| **Name** | The group's name. Type a new name and press Enter (or click away) to rename the group, just like **Rename Group** on the right-click menu. If another model or group already has that name, the old name is put back |
| **Default Layout Mode** | In **More Settings**. How the group's render buffer is laid out (see below) |
| **Default Camera** | *2D*, or a saved 3D viewpoint, used for the group's buffer |
| **Max Grid Size** | The largest size of the group's buffer (10 to 4000, default 400) |
| **Preview** | Which preview the group is in: *Default*, *All Previews*, *Unassigned* or one of your previews. Models in a group also show on the group's preview |
| **Center Offset X / Y** | Moves the center of the buffer. Only available with *Minimal Grid*. In 2D you can also right-click the preview and choose **Set Center Offset Here** |
| **Tag Color** | The color button next to the name: a color mark shown next to the group's name |
| **Aliases** | Alternate names, used when mapping imported sequences |
| **Show SubModels to Add** / **Show Inactive Models to Add** / **Show Model Groups to Add** / **Show Only Models In Current View** | Choose what the **Add to Group** list offers. Always shown, below **More Settings** |

#### Default Layout Mode

In xLights, groups are sequenced on an internal grid (the render buffer). The Default Layout Mode sets how that grid is built when an effect runs on the group with the *Default* render style.

| Mode | Meaning |
|---|---|
| **Grid as per preview** | The buffer matches how the models appear in the preview, so it can be large |
| **Minimal Grid** | The buffer covers only the area around the group's models |
| **Horizontal Stack**, **Vertical Stack** and their **- Scaled** versions | Models are placed side by side or one above the other |
| **Horizontal Per Model**, **Vertical Per Model**, **Horizontal Per Model/Strand**, **Vertical Per Model/Strand** | Each model (or strand) gets its own row or column |
| **Single Line**, **Single Line Model As A Pixel**, **Default Model As A Pixel** | All nodes, or each model as one pixel, in a line |
| **Overlay - Centered**, **Overlay - Scaled** | Models are laid on top of each other |
| **Per Model Default** | An effect with the *Default* render style is rendered on each model separately instead of across one combined buffer |

> [!NOTE]
> A DMX Fountain, Cold Spark, Flame, CO2 Jet or Smoke Machine model (experimental) in a group always takes part as one pixel per head, the same as its own **Per Head** render style, whatever the group's layout mode or render style: a pixel's brightness sets the head's height, its colour the lights, and a lit pixel opens the valve. With the *Per Preview* render styles each head sits where its nozzle is in the preview. See [Per Head render style](DMX-Effect-Models#per-head-render-style).

> [!IMPORTANT]
> Flame, Cold Spark and CO2 Jet models are not fired by the group's effects unless the model's **Allow Pixel Effects To Fire** is on (it is off by default), so an effect on an "All Models" group can't set them off. Their arm or safety channel is held on for the whole sequence by default. Use the [DMX effect](Effect-DMX) to fire them, or see [Fire machines and pixel effects](DMX-Effect-Models#fire-machines-and-pixel-effects).

> [!NOTE]
> A DMX Servo or Servo 3D model in a group takes one slot per servo in the same way, whatever the group's layout mode or render style, so pixel effects such as Bars, Wave or chases move servo props: a pixel's brightness sets the servo's position between its limits, and half brightness or more extends a pneumatic cylinder. With the *Per Preview* render styles a model's servos are spread across its place in the preview. See [Moving servos with pixel effects](DMX-Model#moving-servos-with-pixel-effects-per-servo).

### Modify Group

The models not in the group are in the **Add to Group** list (left), with a **Filter** box. The models in the group are in **Models in Group** (right).

- Use the arrow buttons, or drag and drop, to add or remove models.
- Use the up and down buttons to change the order.

> [!NOTE]
> The order of the models in **Models in Group** is the render order for the group render styles. *Per Model* render styles are rendered in model order, top to bottom.

Right-click the **Models in Group** list for:

| Item | What it does |
|---|---|
| **Copy From...** | Adds the models of another group |
| **Sort By Name** | Sorts the models alphabetically |
| **Sort By Location** | Sorts the models from left to right by their position in the layout |
| **Clear** | Removes all models from the group (asks first) |

Sorting is a quick way to set a sensible render order for *Per Model* render styles.

## Groups Right-Click Menu

Right-click a group in the Groups list.

| Item | What it does |
|---|---|
| **Add Empty Group** | Creates a new, empty group |
| **Add Selections to Existing Groups** | Adds the selected items to groups you pick |
| **Create Group from Selections** | Creates a new group containing the selected items |
| **Delete Group** / **Delete Groups** | Deletes the group(s). The models in them are not changed or removed, but effects placed on the group in sequences are lost |
| **Rename Group** | Renames the group. Not available for groups from the base show folder |
| **Clone Group** | Creates a copy of the group with the same models |
| **Unlink Group from Base Show Folder** / **Promote Group to Base Show Folder** | See [Layout › Base Show Folder](Layout-Tab-Layout#base-show-folder) |
| **Delete Empty Groups** | Deletes every group that contains no models or groups |
| **Delete All Aliases** | Removes aliases from all models, groups and submodels |
| **Bulk Edit Tag Color** / **Bulk Edit Preview** | With several groups selected, set the tag color or preview of all of them |

Expanding a group in the list shows its models. Right-click one of them for **Remove Model From Group**, or for a submodel, **Add/Edit SubModel Alias**.

> [!TIP]
> It is useful to have a group (say "All Models") that contains all the models in your show.

## Using Groups Elsewhere

- **Replace Model(s) With This Model...** has a **Model Groups** option that decides what happens to the replaced models' groups. See [Layout › Replace Model](Layout-Tab-Layout#replace-model).
- [FPP Connect](FPP-Connect) model upload also sends model groups and submodels, so FPP 10 and later can run overlay effects on them.

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/models/DMX/DmxEmitter.cpp, src-ui-wx/layout/ModelGroupPanel.cpp, src-ui-wx/wxsmith/ModelGroupPanel.wxs, src-ui-wx/layout/LayoutPanel.cpp, src-core/models/DMX/ServoMotion.cpp); originally from manual chapters/chapter-four-tabs/model-groups.md -->
