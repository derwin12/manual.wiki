# Editing xlights_rgbeffects.xml

[Home](Home) › **Editing xlights_rgbeffects.xml**

> [!WARNING]
> Editing these files by hand is **very dangerous**. Proceed at your own risk, and only when you have been
> asked to or know exactly what you are changing.

Most of your show configuration is stored in XML files in your show folder:

| File | Contains |
|---|---|
| `xlights_rgbeffects.xml` | The layout: models (with their submodels, faces and states), model groups, 3D objects, previews, views, perspectives, colours, viewpoints and show settings |
| `xlights_networks.xml` | Controllers |

Effect presets are no longer in `xlights_rgbeffects.xml`; they are in `xlights_effectpresets.json`. Colour
palettes are separate `.xpalette` files.

Occasionally part of a file gets corrupted and you may be asked to edit it. This page describes the files
and how to edit them safely.

## Before You Start

> [!WARNING]
> **Close xLights first.** xLights keeps the layout in memory and writes the whole file back when it saves, so
> changes made while it is open are overwritten - or your edit overwrites changes xLights hasn't saved yet.

1. Save your work and close xLights.
2. **Back up** the show folder. In xLights, **File > Backup** (F10) copies these files into a dated folder
   under `Backup`; see [Backup and Recovery](Backup-and-Recovery). Or simply copy the files somewhere safe.
3. Edit the file, check that the XML is well formed, and save it.
4. Open xLights and check that the show loads correctly. If it doesn't, put the backup copy back.

> [!NOTE]
> If your show uses a base show folder, models, groups and controllers linked from it can be updated from the
> base show's files. Edit those in the base show folder, not in the copy.

## Using Notepad++

A good free editor on Windows is Notepad++. Install the latest version, then install and activate the
**XML Tools** plugin (**Plugins > Plugins Admin**). Any editor that understands XML will do.

![](https://lh4.googleusercontent.com/bUjDAveOwSlRuklQB6Eed_W8V8LLQNY1mcmoW93v8sGk6t5ZukmByzTS3BxIxvdFunmIFeIfICFdSgtnnJGluyZpcDEWFh5wBAztTMO6TegXqNuSN-zEtLQ4pEt6i9hxGXYiuCqS)

Go to your show folder (or wherever the file to be edited is) and open `xlights_rgbeffects.xml`.

Use the XML Tools **Pretty print** command to put each element on its own line and indent it, and click the
**+** / **-** signs in the margin to expand or collapse a section.

## The Structure of xlights_rgbeffects.xml

The file has one `xrgb` element containing a section for each kind of data. Collapsed, it looks like this
(attributes shortened):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xrgb>
  <models type="rgb_effects">
    <model name="P10Matrix" DisplayAs="Matrix" StartChannel="!FPPBB:1" Controller="FPPBB" ...>
      <ControllerConnection Port="1" Protocol="LED Panel Matrix - Hat/Cap/Cape"/>
    </model>
    ...
  </models>
  <modelGroups type="rgb_effects">
    <modelGroup name="All Arches" models="Arch1,Arch2,Arch3" ... />
  </modelGroups>
  <view_objects> ... </view_objects>
  <layoutGroups> ... </layoutGroups>
  <perspectives current="..."> ... </perspectives>
  <settings>
    <ShowGUID value="..."/>
    <xlightsVersion value="2026.20"/>
    <backupDir value="..."/>
    ...
  </settings>
  <modelSets> ... </modelSets>
  <views> ... </views>
  <colors version="1"> ... </colors>
  <Viewpoints> ... </Viewpoints>
</xrgb>
```

| Element | Contains |
|---|---|
| `models` | One `model` per model. Submodels (`subModel`), faces (`faceInfo`), states (`stateInfo`), aliases and the controller connection (`ControllerConnection`) are child elements of the model |
| `modelGroups` | One `modelGroup` per model group |
| `view_objects` | 3D objects (`view_object`) such as the ruler, meshes and images |
| `layoutGroups` | Extra layout previews (`layoutGroup`) and their background images |
| `perspectives` | Saved window layouts |
| `settings` | Show settings, one element each with a `value` attribute |
| `modelSets` | Model sets |
| `views` | Sequencer views (`view`) |
| `colors` | Custom colours for the user interface |
| `Viewpoints` | Saved 2D/3D camera positions |

Each element is either a pair of matching tags (`<model ...>` ... `</model>`) or a single self-closing tag
(`<view ... />`). When you click a tag, Notepad++ highlights its matching end tag, which may be on the same
line or several lines further down.

![](https://lh4.googleusercontent.com/x0Y1fTFHF3c1BV6gf17roGGpAzgB6aQzSu2LXjGfjfwrd5DHRRt7rVMbfL1mfj2Goyiz_m6WUqRu2W0h_oHXldumEXarE-lCfJ7xBv78ksTfMoXQO1QkMCT_q_JSL4wqKrybTDPp)

> [!NOTE]
> If you have been asked to delete a section, select everything from its start tag to its matching end tag
> (or the whole self-closing tag) and press Delete.

### The Show Id

Since **xLights 2026.15** each show folder carries a random id in `<settings>`:

```xml
<ShowGUID value="..."/>
```

It lets crash reports from one show be counted once rather than once per report. It identifies the show only -
no machine, user or location. xLights writes it once, the first time the show is opened (not in read-only,
render or check-sequence mode), and never changes it after that. It is left out of sequence packages you
create.

If you copy a show folder to start a *different* show, the copy has the same id. When a show folder uses a base
show folder with the same id, xLights gives the local show a new one automatically. You can also delete the
`ShowGUID` line from the copy and xLights creates a new id the next time it opens. Otherwise leave it alone.

### Automatic Backup on Upgrade

When xLights opens an `xlights_rgbeffects.xml` last saved by a version older than 2026.04, it first saves a copy
named `xlights_rgbeffects_<version>.xml` (or `xlights_rgbeffects_pre2026.04.xml`) in the show folder.

## The Structure of xlights_networks.xml

`xlights_networks.xml` has a `Networks` element with one `Controller` element per controller. Ethernet
controllers have a `network` child element for each universe or output.

```xml
<Networks computer="..." GlobalFPPProxy="" GlobalForceLocalIP="" ...>
  <Controller Name="FPPBB" ...>
    <network NetworkType="DDP" ... />
  </Controller>
</Networks>
```

## Checking and Saving

When you have finished, use the XML Tools **Check XML syntax now** command to make sure the XML is complete and
well formed.

![](https://lh3.googleusercontent.com/aps_lWiJXBsiGZXMoC3tXh-dJnfsypGUVuRxl8icXpBddE8yau-ldjLN9ZGBz82izKKdWb0Csd86tu-tFKbVzHm-EIw8LOEZA-uuUM-Eas1auqG4yvprK8epyc_EsGRm1JtOJBjQ)

Save the file, then open xLights and check your show.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/app-shell/TabSequence.cpp, src-core/XmlSerializer/XmlSerializer.h, src-core/XmlSerializer/XmlNodeKeys.h, src-core/utils/ShowGuid.h, src-core/render/SequencePackage.cpp, src-ui-wx/xLightsMain.cpp, src-core/outputs/OutputManager.cpp); originally from manual tutorials/xlights_rgb.xml.md -->
