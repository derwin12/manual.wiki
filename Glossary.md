# Glossary

[Home](Home) › **Glossary**

Terms you will meet in xLights and in the xLights community, in alphabetical order.

## ArtNet

**Art-Net** is a protocol for sending DMX512 data over an IP network, similar to [E1.31](#e131). xLights can send ArtNet to controllers that support it.

## Base Show Folder

A **base show folder** is a shared folder whose controllers, models, 3D objects and effect presets are merged into your show, so several show folders can share one set. Items that come from the base folder are marked with a link icon. It is turned on with **Enable Base Show Folder Settings** in Preferences.

See [Base Show Folder](Show-Directory#base-show-folder).

## Buffer

The **buffer**, or render buffer, is the 2D (or 3D) grid of a model or model group that effects are drawn onto before the result is mapped to the lights. How the grid is laid out is chosen by the **Render Style** on the Buffer tab of the Layer Settings window.

See [Layer Settings › Buffer](Layer-Settings#buffer).

## Bulk Edit

**Bulk editing** changes a setting on several effects at once instead of one at a time. Select the effects, then right-click the setting you want to change.

See [Bulk Edit](Changing-An-Effect#bulk-edit).

## Channel

A **channel** is the smallest element that xLights can control. Each channel has a level from 0 (off) to 255 (fully on). Some common examples:

* AC lights (incandescent or LED) use one channel per controller outlet: the whole string reacts together.
* "Dumb" RGB lights use one channel per color (red, green and blue) per string, three channels in all. The whole string reacts together.
* Smart RGB pixels use one channel per color per [node](#node), so three times the number of nodes (four for RGBW). Some pixel strings have several LEDs per chip that always react together; channels are counted per chip, not per LED.

## Controller

A **controller** is the hardware that receives data from xLights (or a show player such as [FPP](#fpp-falcon-player)) and drives the lights. Controllers are set up on the Controllers tab.

See [Controllers Tab](Controllers-Tab).

## DDP

**DDP** (Distributed Display Protocol) is a lightweight protocol for sending pixel data over a network. It has less overhead than ArtNet or E1.31 and no universes to set up. Most current pixel controllers and players support it, including FPP, Falcon, HinksPix, ESPixelStick, WLED and Genius, but not every Ethernet controller does.

## DMX

**DMX**, or **DMX512**, is a standard for controlling stage lighting and effects such as moving heads, color-changing fixtures and fog machines. It has also been adopted by many Christmas light controllers.

* DMX uses an RS-485 serial connection.
* Each DMX output carries 512 channels, called a [universe](#universe).
* Each DMX device is set to a start address (channel) or range of channels.
* DMX devices can be daisy-chained. The last device may need a terminator for the chain to work reliably.

In xLights a DMX fixture is set up as a **DMX model**. See [DMX Model](DMX-Model).

## E1.31

**ANSI E1.31**, also known as Streaming ACN or sACN, is a standard for carrying DMX512 data over IP networks. xLights and most Ethernet controllers support it.

## Effect

An **effect** decides which lights are on, at what color and brightness, on a model, submodel or group over a period of time. Combined with layers, render styles and other settings, the built-in effects can produce a huge range of looks.

See [Built-in Effects](Built-in-Effects).

## Effect Preset

A **preset** saves an effect, or a group of effects with their layers, so it can be reused in the same or other sequences, or shared with others.

See [Effect Presets](Effect-Presets).

## Effect Symbol

An **effect symbol** is a reusable effect: define it once, link any number of effects to it, and changing one linked effect changes them all.

See [Effect Symbols](Changing-An-Effect#effect-symbols).

## Face (Singing Face)

A **face** is a definition on a model of which nodes form the eyes and each mouth shape, so the model can appear to sing along with the song. The Faces effect uses a lyric [timing track](#timing-track) to pick the mouth shape for each moment.

See [Singing Faces](Singing-Faces).

## FPP (Falcon Player)

The **Falcon Player** (FPP) is a sequence player and controller software that runs on small single-board computers such as the Raspberry Pi and BeagleBone (hence the "P" in the name, from Pi). FPP plays your sequences and schedules your show, and can drive lights directly from its own outputs or send E1.31, ArtNet, DDP and other protocols to other controllers. xLights uploads sequences and controller settings to FPP with **FPP Connect**.

See [FPP Connect](FPP-Connect).

## FSEQ

An **FSEQ** file holds the rendered channel data of a sequence, frame by frame, ready for a player such as FPP to play. xLights writes it each time you save a sequence. FSEQ files come in versions: V1 files are not compressed; V2 files can be uncompressed or compressed with zstd or zlib. Not every player supports every version and compression type.

> [!WARNING]
> FSEQ files can become very large with high channel counts, long sequences, or effects such as video. This matters on small storage cards and slow network connections.

> [!CAUTION]
> xLights does not open FSEQ files for editing; it edits the [XSQ](#xsq) file. An FSEQ file can always be recreated from the XSQ file by saving the sequence again, but an XSQ file **cannot** be recreated from an FSEQ file.

## Group (Model Group)

A **group** is a combination of models and/or submodels. Effects placed on a group are drawn across all its members, so an effect can cover several props or the whole display. The order of the members, and the group's default layout, change how some render styles look.

See [Model Groups](Model-Groups).

## House Preview

The **House Preview** is the window that shows the whole display (the [layout](#layout)) playing as you sequence. The **Model Preview** shows just the selected model.

See [Windows](View-Windows#house-preview).

## IP

An **IP address** is the numerical label given to each device on a computer network, for example `192.168.1.50`. Ethernet controllers and FPP players each need one.

## Key Binding

A **key binding** links a key to a command or effect, for example **o** to drop an On effect. Key bindings can be changed under **File › Key bindings**.

See [Keyboard Shortcuts](Keyboard-Shortcuts).

## Layer

Each model row in the sequencer can have several **layers** of effects. Upper layers are drawn on top of lower layers, and the Layer Blending window controls how they mix.

See [Layers](Sequencer-Tab-Layers) and [Layer Blending](Layer-Blending).

## Layout

The **layout** is the arrangement of all your models (and other objects such as images and meshes) as they appear in your display. It is built on the Layout tab and saved in `xlights_rgbeffects.xml`. A layout can have several **previews** (for example front yard and back yard).

See [Layout Tab](Layout-Tab) and [Layout Previews](Layout-Preview).

## LOR (Light-O-Rama)

**Light-O-Rama** is a company that makes lighting hardware and its own sequencing software. xLights can work with LOR in several ways:

* importing LOR sequences, including S5 and S6 SuperStar and Pixel Editor sequences, and LOR singing faces,
* driving LOR controllers set to DMX mode (configured with the LOR Hardware Utility),
* driving LOR controllers in LOR protocol mode through a LOR USB adapter (DMX mode is recommended when available).

See [Coming from LOR](Coming-from-LOR).

## Matrix

A **matrix** is a grid of rows and columns. Most often it is a model made of LED panels (P5 and P10 are common) or of pixels laid out in a grid.

See [Matrix Model](Matrix-Model).

## Model

A **model** describes one physical element (prop) of your display in xLights: its shape, how many nodes it has, how it is wired, and where it sits in the layout.

See [Models](Layout-Tab-Models) and [Model Settings](Model-Settings).

## Model Set

A **model set** links several models in the layout so they move as one, for example the parts of a single physical prop. Hold **Alt** while dragging to move one member on its own.

See [Linking Models into Sets](Moving-Model-Objects#linking-models-into-sets).

## Moving Head

A **moving head** is a DMX light fixture that can pan and tilt its beam, and usually change color, brightness and shutter. In xLights it is set up as a DMX Moving Head (or **Moving Head Adv**) model and sequenced with the Moving Head effect.

See [DMX Model › Moving Head](DMX-Model#moving-head), [Moving Head Adv](DMX-Moving-Head-Advance) and [Moving Head effect](Effect-MovingHead).

## Multicast

**Multicast** is a one-to-many way of sending data on an IP network: one packet can be received by several devices. No reply is needed from the receivers, but more traffic reaches every device on the network.

## Node

A **node** is one individually controllable point on a string of lights: a set of red, green and blue channels (in any order), plus white on RGBW lights. A node is often, but not always, one LED; some pixels have several LEDs that always act together, and these count as a single node.

## Null Pixel

A **null pixel** passes data on to the pixels after it but does not light itself; it is used to boost the data signal over a long gap. The controller (or the model) must be told to skip it.

## Perspective

A **perspective** is a saved arrangement of the sequencer's windows, so you can switch quickly between, for example, a layout for sequencing and one for checking previews.

See [Perspectives](View-Perspectives).

## Phoneme

A **phoneme** is one of the ten mouth shapes (such as AI, E, O, MBP and rest) used by [singing faces](#face-singing-face). xLights breaks lyrics into phonemes using its dictionary.

See [Mouth Shapes (Phonemes)](Singing-Faces#mouth-shapes-phonemes).

## Pixel

A **smart pixel**, or **pixel**, is an individually addressable LED (or group of LEDs on one chip). In xLights a pixel is the same as a [node](#node).

## Port

A **port** is a numbered physical output on a controller that a string of lights connects to.

## Render

**Rendering** is how xLights turns the effects in the sequencer into channel data for every model. Rendering happens automatically as you add or change effects; after big changes, or with groups and many layers, **Render All** refreshes the whole sequence.

See [Rendering](Sequencer-Tab-Rendering).

## Sequence

A **sequence** is the set of effects, placed on models over time and usually set to music, that makes your show. Each sequence has an [XSQ](#xsq) file that xLights edits and an [FSEQ](#fseq) file that the show player plays.

See [Creating a New Sequence](Creating-a-New-Sequence).

## Show Directory (Show Folder)

The **show directory**, or show folder, is the folder where xLights keeps everything for one show: the layout and controller files, sequences, and usually the media they use.

See [Show Directory](Show-Directory).

## Song Structure Region

A **song structure region** is a named, colored section of the timeline, such as *Intro*, *Verse* or *Chorus*, that you can copy, recolor, fill or export as a whole.

See [Song Structure Regions](Song-Structure-Regions).

## State

A **state** is a named set of nodes (and optionally colors) defined on a model, for example the segments of a seven-segment display or the parts of a prop. The State effect turns states on, either directly or from a timing track.

See [State effect](Effect-State).

## Strand

A **strand** is one run of a string of lights that folds or zig-zags across a model. For example, a string that goes up, down, up and down again has four strands. The string's pixels are shared equally between its strands.

## String

A **string** in xLights is one physical connection (output) to a controller, **not** the number of light strings plugged together. One string of 250 pixels and five strings of 50 pixels joined end to end are both one string of 250 pixels to xLights.

## Submodel

A **submodel** is a part of a model, for example one arch of a set, the eyes of a face, or a ring of a star, that can be sequenced on its own.

See [SubModels](Layout-Tab-SubModels).

## Timing Track

A **timing track** is a row of timing marks at the top of the sequencer that divides the song into beats, bars, phrases, words or other intervals, giving you a grid to drop effects onto. Lyric timing tracks also drive singing faces.

See [Timing Tracks](Timing-Tracks).

## Unicast

**Unicast** is one-to-one transmission from one device on an IP network to another, each identified by its IP address.

## Universe

A **universe** is a block of up to 512 channels. In DMX a universe is one physical output. With E1.31 and ArtNet, universes group channels into blocks for sending over the network (often 510 channels each, so that whole pixels fit).

## Value Curve

A **value curve** makes an effect or layer setting change over the length of the effect: for example a **Ramp** curve on a line thickness setting makes the lines thicken as the effect plays. You can also draw your own curves.

See [Value Curves](Value-Curves).

## View

A **view** is a saved list of models (and timing tracks) to show in the sequencer, so you can work on part of the display without scrolling past everything else. The **Master View** shows every model.

See [Views](Sequencer-Tab-Views).

## XML

**XML** is a text file format that both people and programs can read. Most xLights data is stored as XML:

* `xlights_rgbeffects.xml`: the layout: models, groups, views, previews and other show settings.
* `xlights_networks.xml`: controllers.
* `xlights_keybindings.xml`: key bindings.

Effect presets are kept in `xlights_effectpresets.json`.

## XSQ

**XSQ** is the file extension for xLights sequence files, for example `My Song.xsq`. They are XML files holding the sequence's effects and timing tracks.

## XSQZ

An **XSQZ** file is a packaged sequence: a zip of the sequence together with its layout and media (audio, images, videos and so on), made with **Tools › Package Sequence** so it can be opened on another computer or shared.

See [Package Sequence](Menus-Tools#package-sequence).

## xSchedule

**xSchedule** is a show player and scheduler from the xLights project: it plays playlists of sequences on a schedule and has a built-in web interface for controlling the show from a phone or tablet. It used to be installed with xLights; since 2026 it is developed and released separately.

## Zig Zag

**Zig-zag** describes a string of lights that folds back and forth across a model. It can usually be set up in the controller or in xLights; setting it up in xLights is recommended where possible.

## Zoom Room

The **Zoom Room** is a free online meeting room where xLights users help each other: you can talk, and share your screen so others can see the problem. A microphone helps; you can also dial in by phone for audio only. Open it from **Help › Zoom Room Help**.

## See Also

- [Quick Start Guide](Quick-Start-Guide)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Menus](Menus)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-core/outputs/Output.h, include/globals.h, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-core/render/SequencePackage.cpp, build_scripts/msw/xLights_common.iss, README.txt); originally from manual appendicies/glossary.md -->
