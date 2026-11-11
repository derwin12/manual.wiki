# Coming from LOR

[Home](Home) › **Coming from LOR**

xLights can drive Light-O-Rama (LOR) controllers and import LOR sequences. This page covers:

- running LOR controllers from xLights, in LOR mode or in DMX mode,
- driving LOR Pixie controllers from FPP with the **LOR Enhanced** protocol,
- importing LOR sequences (S4 `.lms`/`.las`, Pixel Editor `.lpe` and S5/S6 `.loredit`) and LOR S5 previews.

## Running LOR Controllers from xLights

There are three ways to connect LOR controllers:

| Way | Set up in xLights as | Notes |
|---|---|---|
| **LOR mode**, on the LOR network | A serial controller (**Add > Add DMX/LOR/DLight/Renard**) with protocol **LOR** or **LOR Optimised** on the LOR dongle's COM port | No change to the controllers. Limited by the dongle's speed: up to 96 channels at 115200 baud with **LOR**. **LOR Optimised** sends fewer bytes using LOR's own commands |
| **DMX mode** | A DMX serial controller, or an E1.31/ArtNet/DDP controller that bridges to DMX | The controllers must support DMX. xLights then treats them like any other DMX device |
| **LOR Enhanced**, from FPP | A serial port of an FPP hat or cape | For LOR pixel controllers (Pixies) - see [LOR Enhanced on FPP](#lor-enhanced-on-fpp) |

See [USB / Serial Controller](USB-Controller) for the serial protocols and the LOR Optimised device
settings (Unit ID, Device Type...).

## Running LOR Controllers in DMX Mode

### LOR to DMX Channel Conversion

The following table converts a LOR unit ID to a DMX address. For example, a controller with unit ID 03
uses DMX channels 33 to 48 when run in DMX mode. LOR unit IDs are hexadecimal; each unit takes 16 channels.

| LOR Unit ID | DMX Address | LOR Unit ID | DMX Address |
| ----------- | ----------- | ----------- | ----------- |
| 01          | 1           | 11          | 257         |
| 02          | 17          | 12          | 273         |
| 03          | 33          | 13          | 289         |
| 04          | 49          | 14          | 305         |
| 05          | 65          | 15          | 321         |
| 06          | 81          | 16          | 337         |
| 07          | 97          | 17          | 353         |
| 08          | 113         | 18          | 369         |
| 09          | 129         | 19          | 385         |
| 0A          | 145         | 1A          | 401         |
| 0B          | 161         | 1B          | 417         |
| 0C          | 177         | 1C          | 433         |
| 0D          | 193         | 1D          | 449         |
| 0E          | 209         | 1E          | 465         |
| 0F          | 225         | 1F          | 481         |
| 10          | 241         | 20          | 497         |

### Wiring LOR Controllers in DMX Mode

The following diagrams show how LOR controllers can be connected in DMX mode. Refer to the table above
for the unit ID to DMX channel conversion.

![](https://lh6.googleusercontent.com/ZnAkRO230t1gqoo_oKnf70rwFxwfDi66PQRTNIqSFZwPKM-QejOmY4uKxCuHnxdRMZa8KacviV7vF68Kw3oEX_IDgj_0ns0WHrzGnW-WPillGrK4ZFDGeYSx9iL278KRv2gHiAL2)

![](https://lh5.googleusercontent.com/YneUk4XYocaquvQJ45Lz95Mn-t1cQsWSX4-f1Sf0PRVZrQ8nsh7YbZ3POWv1pro3QaPHINc94556KPVyrRJ2DZII9VwVuZLCIPOnRxvbbgRxyAv4VDdHjh0GtngpwDvzl4QbO0nI)

If the controller doesn't have on-board channel selection, use the LOR Hardware Utility to set its DMX
start address. The next diagram shows how LOR controller addresses are set in a DMX universe. The
controllers do not need to be physically connected in the order of their start addresses.

![](https://lh5.googleusercontent.com/bwNbH862Xcn265vgIp9p5u2jNRvmQGWUFP6a7__1QU8-5YH60MmcrVzXf64VzbQxDRVa0bOyH-kis5lxri-L6s-uzDj7RRE5BF2BJ9SRNj9Cl8DGEVNQlX049zEfjGIPSeIUeIi-)

## LOR Enhanced on FPP

Since **xLights 2026.19**, LOR pixel controllers (Pixies) can be driven from a serial port of an FPP Pi hat
or BeagleBone string cape - or a USB serial adapter plugged into it - with the **LOR Enhanced** protocol.

1. Add the FPP as an [Ethernet controller](Ethernet-Controller) with **Vendor** *FPP* and its hat or cape as
   **Model/Category**.
2. In the [Controller Visualizer](Controller-Visualizer), drop the models on a serial port (add a USB adapter
   with **Add Serial Adapter Port...**).
3. In each model's **Controller Connection** properties set **Protocol** to **LOR Enhanced**. Instead of a
   channel you then set:

| Property | Meaning |
|---|---|
| **Unit ID** | The LOR unit ID the model starts on (1-240). A string longer than the rest of the unit carries on into the next unit ID, and each further string of the model starts on the next port's unit ID |
| **Start Pixel** | The pixel on that unit where the model starts (1-170) |
| **340 Pixels Per Port** | Tick if the controller's ports are set for 340 pixels: each port then answers to two unit IDs, and each string starts two unit IDs after the one before |
| **String Unit IDs** | *(Read-only, multi-string models)* The unit ID each string lands on. A string that carries on into another unit shows it after a `+` |
| **Speed** | The serial speed of the LOR network (default 1000000) |

4. **Upload Output** configures FPP's LOR Enhanced output. **Check Sequence** warns if two models use the
   same pixels of a unit.

Each LOR unit ID takes 170 pixels (510 channels) of the serial port's channels.

![A model on an FPP Pi Hat's Serial Port 1 with Protocol LOR Enhanced, showing Unit ID, Start Pixel, 340 Pixels Per Port and Speed](images/reference/lor-enhanced-model-properties.png)

## Converting a LOR Sequence and Importing it into xLights

_This section is based on a video created by Clyde Lindsey._

### Setting Up the Channels in LOR

First make sure that, in LOR, all the channels for the controller are defined and in sequence.
**Tools > Channel Configuration** displays something like the following image (LOR software).

![LOR\_CL1.png](https://lh6.googleusercontent.com/ueA25UCiy5Kg3nYFYwDUT4lAwo-okjG5NVRj8HIhSEqUCwDlQ7nCQFPBnH_nw9sRRRbK8HSMN-NbNGhCKycEmQCQWTga0LpHJQku0L6m-sSzUAXINUGy-znWKjVlHEko9t9dx_ED)

If any channels are missing, use **Add Channels** to add the missing (unused) channels.

In the image the unit ID is 03 and the channels (circuits) run from 1 to 16. In the conversion table, unit 03
corresponds to channel 33. If units before unit 03 are not defined, define them to use up the missing
channels: use **Insert Device > Insert Device Above** the current device (unit 03) to add a LOR 16 channel
device with unit ID 01. Repeat to add unit ID 02.

![LOR\_CL3.png](https://lh6.googleusercontent.com/TMsj0Wj7j_OYfu91NxH1jrX2Cqp71n9fRkOlYdDnfLYolOvE6s87Gzxn7g9VSxzIolpSEHp2qfvBp6tQsyCsSQqQxCOatDg9uX-c8bkPGEpHBk_SS14OTDWyRLkvQWz8puzxbtPa)

Channels 1-32 (units 01 and 02) are now defined - even if not needed in LOR - and channels 33-48 belong to
unit 03, the ones we are interested in.

![LOR\_CL4.png](https://lh3.googleusercontent.com/nylhTMxJt0jpgb4f4vJmQZ5Ej-PqowQGcC6JVeM6LRf166NhBzEn8vfkzCVWAM4YF0Wn-0T0eLm6Wt1PEZBrArelabYrKf6sNLh5wuV8FiF6k11tGIFcfCW4g0kbNJlopYhu04zY)

### Setting Up the Controller in xLights

The same channels must be defined on the **Controllers** page of the **Layout** tab.

You can add a serial controller (**Add > Add DMX/LOR/DLight/Renard**) with protocol **LOR**, choose the COM
port (from Windows Device Manager or the LOR software) and pick the speed the LOR network runs at.

![A LOR serial controller on COM3 at 115200 with 512 channels](images/reference/lor-serial-controller.png)

There can be some lag with this option. If possible it is better to use an E1.31 to DMX bridge controller,
run the LOR controllers in DMX mode, and define the channels as E1.31.

![An E1.31 controller at 192.168.5.1, universe 1, 64 channels](images/reference/lor-e131-controller.png)

Only 48 channels are needed for the three devices defined in LOR, but to leave room for the future, define
64 channels (an extra 16 for one more LOR device) in universe 1.

### Model Definition

Next create models that match the LOR channels of unit 03.

![LOR\_CL7.png](https://lh4.googleusercontent.com/kXBZix47UelIC-eQuCywyajeQ78xlkDuiR_okYsJF3Yjf8azVXX0F7zEd_A3dhpzOx3hJvtAj2wvF_0PTR_Y-HacEKGpbzsHFHc132Mg6atkjmAu2iZhMpvME1Vnd9IqN1tV4yHf)

Say these were 16 single-channel trees. Create a model *Small Tree 1* with 1 channel. Its start channel must
be 33 (not 1), the first channel of unit 03. Copy the model, rename it *Small Tree 2* and set its start channel
to 34, and so on for all 16 channels, until the last one is 48. A [Channel Block](Channel-Block-Model) model
is another way to cover a run of single channels in one model.

> [!TIP]
> You don't need models for unused channels. If channels 10-14 of unit 03 are unused, create trees 1-9 and
> then trees for 15-16. This is different from the controller setup, where you must cover the whole channel
> range from 1.

Arrange the models on the layout as required.

### Importing the Sequence

Create a new musical sequence, add timing tracks, and make sure your models are in the sequencer.

Choose **Import > Import Effects** and select the LOR file. The file type list includes:

| File type | Extension |
|---|---|
| LOR Music Sequences | `.lms` |
| LOR Pixel Editor Sequences | `.lpe` |
| LOR Animation Sequences | `.las` |
| LOR S5 | `.loredit` (S5 and S6 sequences) |

![The Choose file to import dialog with Sample-LOR.lms selected](images/reference/lor-choose-file.png)

The **Map Channels** window opens with your models on the left and the LOR channels (or, for S5/S6, the LOR
props and their motion rows) as sources on the right. It works as described in
[Import Effects](Menus-Import#step-2---map-the-models):

![Map Channels window](images/menus/import-map-channels.png)

- Leave **Map CCR/Strand** unticked for single-channel props like these.
- Drag a LOR channel onto the **Map To** column of a model, or highlight the Map To cell and double-click the
  source. **Auto Map** maps sources whose names match your models.
- For a model with several channels (for example a singing face built from separate channels), expand the
  model and map each channel to its node row.
- Click **Save Map** before **Ok** so you can reuse the mapping, and **Load Map** to load it next time.

![Map Channels for an .lms file, with the LOR channels Arch 1-4 mapped to the models of the same name](images/reference/lor-lms-map-channels.png)

Click **Ok** to import. If you didn't click **Save Map**, xLights asks whether to leave without saving the mapping;
**Yes** carries on with the import. The effects land on the rows you mapped. For a model you mapped channel by
channel, expand the model, then its strand, to see the effects on the nodes.

![LOR channels imported onto Arch 1-4 and Cane 1-2, one channel each, staggered one second apart](images/reference/lor-imported-effects.png)

Click **Render All** on the main toolbar and play the sequence.

![The Render All button on the main toolbar](images/reference/lor-render-all.png)

> [!TIP]
> [Tools > Convert](Tools-Convert) can convert a LOR `.lms`/`.las` sequence with **Show Verbose Channel Map**
> ticked, which lists how the LOR channels map to xLights channels. Use it to check the mapping before you
> import.

Instead of importing the LOR file as editable effects, you can import its channel data as a
[data layer](Sequence-Settings#data-layers). This is quicker, but the imported data can't be edited.

### Importing S5 and S6 Sequences

LOR S5/S6 `.loredit` sequences are imported with **Import > Import Effects** in the same way. xLights warns that
S5 import is experimental and asks for feedback on effects that don't convert well. Since **xLights 2026.19**:

- Effects on LOR motion-row regions (strands, tiers, columns) land on the matching part of the model, later
  LOR rows draw on top, and the imported effects use as few layers as possible.
- Custom motion rows (bows, outlines, arms, stripes...) are listed as their own sources, so you can map them to
  submodels or groups instead of covering the whole model.
- Single Block imports as Morph; embedded pictures and GIFs are carried into the sequence; starfield, moving
  shapes, spin fade and simple shape effects are no longer dropped.
- Sketch effects (singing faces, drawings) import as SVG pictures.
- Singing faces get lip-sync timing tracks built from their mouth shapes (one per voice). Tick them in the
  timing track list and map the face onto a model to get a Faces effect driven by that track. See
  [Singing Faces](Singing-Faces#importing-singing-faces-from-lor-s5-or-s6).

> [!TIP]
> To apply the same LOR sequence to many songs, the `importS5Sequence` automation command imports a `.loredit`
> with a mapping file and/or Auto Map, without the mapping dialog. See [Lua Scripting](Lua-Scripting).

### Importing LOR S5 Previews

To bring your LOR props into the layout, right-click the layout preview and choose
**Import LOR S5 Models/Groups**, then pick `LORPreviews.xml` or a `.lorprev` file.
See [Download/Import Models](Download-Import-Models#import-from-another-layout).

## Common Scenarios

### Scenario 1

A user is still using 8 LOR controllers this year. How should they be set up? Should they run in DMX mode
if the controllers support it?

As a rule, xLights can run about 96 channels of LOR with the controllers in LOR mode on one dongle. Put the
LOR controllers in DMX mode and xLights can do it all. The user can import all the LOR sequences, schedule
them, play them, edit them and so on.

### Scenario 2

A user has an E682 and an E6804 running pixels, and 2 CMB16 and 1 CMB24 controllers. How should they be
configured and connected? Is a crossover cable required?

Plug in the LOR USB dongle - the same COM port LOR would use. No crossover cable is needed when running on a
LOR network. On the Controllers page add a serial controller (**Add DMX/LOR/DLight/Renard**) with protocol
**LOR**, enough channels to cover all three controllers' unit IDs (16 channels per unit ID), and set the
COM port. Then add Ethernet controllers with
universes of 510 channels for the E68x controllers.

### Scenario 3

A user is using COM4 and the USB to Ethernet dongle. How should it be configured?

Protocol **LOR**, Port **COM4**, Speed **57600**, Channels as needed (for example 160).

> [!NOTE]
> A speed of 250000 is for DMX only.

### Scenario 4

A user's setup mixes LOR and DMX channels, i.e. LOR-DMX-LOR-DMX:

LOR Controller 1, LOR Controller 2, LOR Controller 3, DMX Universe 1 ch. 1-126,
LOR Controller 4, LOR Controller 5, DMX Universe 1 ch. 127-183.

How should this be configured?

#### Option 1

Use universe 1 for all the LOR and DMX channels. The DMX is already set (channels 1-183), so put the LOR
controllers (in DMX mode) in universe 1 starting at 184, up to the last channel of controller 5
(16 x 5 = 80 channels, so up to channel 263). You can reserve more channels for later, up to 510/512.

#### Option 2

Keep it simple: DMX in universe 1, LOR in universe 2, and start the RGB controllers at universe 3.

> [!TIP]
> When converting, all the LOR channels must be mapped exactly, including the blank ones in between. Set up
> your AC LOR channels first in xLights, then your props in the same order as in your LOR sequences.
> Otherwise the conversion reports unmapped channels.

> [!TIP]
> Importing LMS with Import Effects maps by model, so channel numbers don't matter. Importing LMS as a data
> layer does need the channel numbers of the LMS and xLights setups to match.

> [!TIP]
> To import timing grids, xLights looks in the LMS file for a `<timingGrids>` section containing `<timingGrid>`
> entries with `type="freeform"`. If a LOR timing grid won't import, open the LMS file in an editor that shows
> XML nicely, such as Notepad++, and search for those names to see why.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/import_export/ImportEffects.cpp, src-ui-wx/import_export/xLightsImportChannelMapDialog.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, src-core/models/Pixels.h, src-core/controllers/FPP.cpp, resources/controllers/fpp.xcontroller, src-ui-wx/layout/LayoutPanel.cpp, src-core/render/SequenceFile.cpp); originally from manual tutorials/coming-from-lor.md -->
