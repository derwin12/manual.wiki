# Model Settings

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Model Settings**

## Model Settings

The model settings describe the physical prop. They decide how xLights renders sequence data, works out start channels and connects the model to a controller.

Select a model to see its settings in the properties pane. The sections are described below, in the order they appear.

![Properties of a Single Line model](images/layout/model-properties-single-line.png)

> [!NOTE]
> Models linked from the base show folder are shown greyed out and cannot be edited here.

## Name

The name of the model. Click it and type a new name. Groups that contain the model are updated.
Submodel names cannot be changed here.

## Model Type Settings

The first section is named after the model type (for example *Single Line*). Its settings depend on the type. Common ones are:

| Setting | Meaning |
|---|---|
| **# Strings** | Number of strings. This is typically the number of connections from the prop to your controller |
| **Nodes/String** | Number of nodes (pixels) per string. With 2 strings of 50 nodes the model has 100 nodes |
| **Lights/Node** | Number of physical lights per node (for example 3 for a strip with 3 LEDs per chip) |
| **Lights/String** | Shown instead of *Nodes/String* and *Lights/Node* when the whole string is one node, such as *3 Channel RGB* or *Single Color* string types |
| **Starting Location** | Where the first pixel is. *Green Square* means the green handle on the layout, *Blue Square* means the blue handle |

![](images/manual/image-1145.png)

See the page for each model type (listed on [Models](Layout-Tab-Models)) for its own settings.

## Controller

xLights has two ways to set a model's start channel.

| Controller value | Meaning |
|---|---|
| A controller name | The start channel is worked out from the **Port** and **Model Chain** settings. **This is the preferred method.** |
| *Use Start Channel* | You set the **Start Channel** yourself |
| *No Controller* | The model is not on any controller |

> [!NOTE]
> Only controllers with **Auto Layout Models** turned on appear in the list. See [Controller Settings](Controllers-Settings).

## Start Channel

The start channel is the first channel of the model's first node. xLights calculates the end channel from the model settings.

It can only be edited when **Controller** is *Use Start Channel*. Click the cell and then the **...** button to open the **Start Channel** dialog, which supports absolute, universe, start/end of another model, and controller based addressing.

See [Setting Start Channels](Setting-Start-Channels).

### Indiv Start Chans

For models with more than one string, tick **Indiv Start Chans** to set a separate start channel for each string. This is useful when the channels are not contiguous. It cannot be used when the model is assigned to a controller.

## Model Chain

Shown when the model has a controller, protocol and port. It sets which model this one follows on the same port: *Beginning* (first on the port), or after another model.

## Shadow Model For

A shadow model is a stand-in for another model, used for different render styles or controller setups. Overlap warnings are not shown for it, as the overlap is intended.

When you pick the target model, xLights links the target's start channel to the shadow model (`@ShadowModel:1`) and clears the target's controller, unless the target already uses a model or controller reference.

## Motion Parent

Makes the model follow a moving part of a DMX Servo, Servo 3D or Skull model in the House Preview, for example pixels on a waving arm. Lay the model out over the part at its rest position, pick the servo model in **Motion Parent** (only models with moving parts are listed), then the part in **Motion Part**. See [DMX Model › Motion Parent](DMX-Model#models-that-follow-a-moving-part-motion-parent).

## Description

Free text for your own notes.

## Preview

Which preview the model appears in.

| Value | Meaning |
|---|---|
| **Default** | The default preview |
| **All Previews** | Every preview (except *Unassigned*) |
| **Unassigned** | No preview. Useful when the same physical item is defined by more than one model for easier sequencing - set one of them to *Unassigned* |
| *Your previews* | Previews you created. See [Editing Layout Preview](Editing-Layout-Preview) |

> [!NOTE]
> A model shows up on a preview when any of these is true:
>
> 1. The model is assigned to the preview.
> 2. The model is assigned to *All Previews*.
> 3. The model is in a model group that is assigned to the preview.
> 4. The model is in a model group that is assigned to *All Previews*.

## Strand/Node Names

The label shows the node count, for example *Strand/Node Names (100 nodes)*. Click **--Click To Edit--** to name each strand and node. The dialog has **Strand Names** and **Node Names** lists and a **Generate Node Names** button.

Names are useful for single channel models that are grouped together (singing faces, tombstones, DMX props etc.). In the sequencer the strands and nodes are shown with these names.

![Strand/Node Names dialog](images/layout/strand-node-names.png)

## Faces, States and SubModels

The labels show how many are defined, for example *Faces (2)*, *States (1)*, *SubModels (4)*. Clicking any of them opens the **Model Definitions** dialog on that tab. Faces, States and SubModels are tabs in one dialog with a shared model preview.

- Faces: see [Singing Faces](Singing-Faces).
- States: see [State](Effect-State).
- SubModels: see [SubModels](Layout-Tab-SubModels).

The dialog asks before closing with **Cancel** if you have made changes.

## Dimming Curves

The dimming curve changes the brightness and gamma of this model's lights in the rendered output.

![Dimming Curves dialog](images/layout/dimming-curves.png)

| Choice | Meaning |
|---|---|
| **Single Brightness/Gamma** | One **Brightness** and **Gamma** for all colors |
| **RGB Brightness/Gamma** | Separate **Brightness** and **Gamma** for **Red**, **Green** and **Blue** |
| **Single Curve From File** | One curve loaded from a file |
| **RGB From File** | A curve per color loaded from files |

## Aliases

The label shows how many aliases the model has. Aliases are alternate names for this model which might match a model in a sequence you are importing from. They are used by the **Auto Map** button when importing.

## In Model Groups / In Model Set

Read-only rows. **In Model Groups** lists the groups that contain the model. **In Model Set** shows the [model set](Moving-Model-Objects#linking-models-into-sets) it belongs to.

## Controller Connection

These settings are used when uploading to a controller (see [Controllers](Controllers-Tab)). Not all controllers support every setting, and some only allow one value per port.

![Controller Connection section](images/layout/model-controller-connection.png)

| Setting | Meaning |
|---|---|
| **Port** | The controller output the model is on. For a serial protocol such as DMX this is the serial port; for a pixel protocol such as WS2811 it is the pixel output |
| **Protocol** | The pixel or serial protocol |
| **Use Smart Remote** / **Smart Remote Type** / **Smart Remote** | Smart remote (receiver) settings, on controllers that support them |
| **Max Cascade Remotes** | Number of smart remotes on a chain to use. If the start is B and this is 2, remotes B and C are used |
| **Cascade On Port** | When ticked the order is 1A 1B 1C...; when not ticked it is 1A 2A 3A 4A 1B... |
| **Set Start Null Pixels** / **Set End Null Pixels** | Override the number of null pixels at the start or end |
| **Set Brightness** / **Set Gamma** / **Set Color Order** / **Set Pixel Direction** / **Set Group Count** / **Set Zig Zag** / **Set Smart Ts** | Tick to override the controller's value for this model, then set the value |
| **Unit ID**, **Start Pixel**, **340 Pixels Per Port**, **String Unit IDs** | Light-O-Rama enhanced protocols only |
| **Speed**, **Channel** | Serial protocols |

## String Properties

### String Type

The String Type sets the kind of lights and their color order.

| Type | Use | Channels |
|---|---|---|
| RGB Nodes, RBG Nodes, GBR Nodes, GRB Nodes, BRG Nodes, BGR Nodes | Smart RGB pixels in that color order | 3 per node |
| Node Single Color | Single color pixels, each individually controlled. These are very uncommon | 1 per node |
| 3 Channel RGB | "Dumb" RGB strings or RGB flood lights | 3 per string |
| 4 Channel RGBW, 4 Channel WRGB | "Dumb" RGBW strings or RGBW flood lights | 4 per string |
| Strobes | Strobe lights | 1 per string |
| Single Color | One color string of lights. Responds to its color in the sequence | 1 per string |
| Single Color Intensity | One color string of lights. Responds to any color | 1 per string |
| Superstring | Several single color strings. Each responds to its own color | 1 per color |
| WRGB, WRBG, WGBR, WGRB, WBRG, WBGR Nodes and RGBW, RBGW, GBRW, GRBW, BRGW, BGRW Nodes | RGB + white pixels in that order | 4 per node |
| RGBWW Nodes | RGB, cool white and warm white pixels | 5 per node |

> [!TIP]
> If the controller can reorder colours itself, leave the String Type at **RGB Nodes** and use **Set Color Order** under **Controller Connection** instead. The sequence data then stays in standard RGB, and the controller does the reordering. xLights shows a reminder when you pick another colour order here on such a controller.

### Color

For the single color types, the color the string responds to. If it is set to White, it only lights when white is on in the sequence. If it is set to Red, it lights when red is on (255,0,0) or when white is on (because white is 255,255,255).

For **Superstring**, **Colours** sets how many colors there are, with a color for each.

### RGBW Color Handling

| Value | Meaning |
|---|---|
| **R=G=B -> W** | If the red, green and blue values are all equal, the white channel is used and RGB are off |
| **RGB Only** | Only the RGB channels are used; white is off |
| **White Only** | Only the white channel is used |
| **Advanced** | White is calculated from the color and the RGB channels are darkened to make up for it |
| **White On All** | If red, green and blue are equal, the white channel is used and RGB also output the color |

## Appearance

How the model is drawn in the Layout tab, House Preview and model windows.

![Appearance section](images/layout/model-appearance.png)

| Setting | Meaning |
|---|---|
| **Active** | If unticked the model is not shown in the layout |
| **Pixel Size** | Draws each pixel bigger, useful for floods or other small props |
| **Pixel Style** | How a pixel is drawn: Square, Smooth, Solid Circle or Blended Circle |
| **Transparency** | How see-through the model is |
| **Black Transparency** | How see-through the model's unlit (black) pixels are |
| **Tag Color** | A color mark shown next to the model's name in the model list |

## Dimensions

Shown only when the layout has a **Ruler** 3D object. **Width**, **Height** and (for models that can be scaled in depth) **Depth** show the model's real-world size in the ruler's units, and can be typed in. See [Objects](Layout-Tab-Objects#ruler).

## Size/Location

Where the model is in the layout and how big it is. The values change as you move, size and rotate the model, so you normally do not need to type them.

![Size/Location section of a matrix](images/layout/model-size-location.png)

| Setting | Meaning |
|---|---|
| **Locked** | A locked model cannot be moved. Locked models have red handles. You can also lock and unlock from the right-click menu |
| **X**, **Y**, **Z** | Position of the model's center |
| **ScaleX**, **ScaleY**, **ScaleZ** | Size |
| **RotateX**, **RotateY**, **RotateZ** | Rotation |

Two-point models (lines, arches, canes) show **WorldX/Y/Z** and the two end points **X1/Y1/Z1** and **X2/Y2/Z2** instead. Some also have **Height**, **Shear** and rotation settings.

> [!TIP]
> If a model has "disappeared", shrunk to nothing or is hidden behind another model, typing larger values here can help you find it again.

> [!TIP]
> Scripts and AI assistants can set any model property through [Automation](Automation), after you allow them, and can describe every setting of each model type.

## In This Section

- [Setting Start Channels](Setting-Start-Channels)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-core/models/Model.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, ScreenLocationPropertyHelper.cpp, PropertyGridHelpers.cpp, src-ui-wx/model/ModelDimmingCurveDialog.cpp, StrandNodeNamesDialog.cpp, ModelDefinitionsDialog.cpp); originally from manual chapters/chapter-four-tabs/models/model-attribute/README.md -->
