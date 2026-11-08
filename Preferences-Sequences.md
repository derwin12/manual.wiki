# Sequences

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Sequences**

The **Sequences** page controls rendering and saving, the render cache, autosave, the FSEQ file format and folder, where xLights looks for media, and the default view for new sequences.

| Setting | Meaning |
|---|---|
| **Render on Save** | Render all effects before saving (see below). On by default |
| **Low Definition Render** | Let models such as matrices and trees render at a lower resolution while you sequence, to speed up rendering |
| **Save FSEQ File On Save** | Write the rendered data to the `.fseq` file when you save. On by default |
| **Default Model Blending for New Sequences** | **Enabled** or **Disabled**: the starting value of **Allow Blending Between Models** in new sequences |
| **Render Cache** | **Enabled**, **Locked Effects Only** or **Disabled** (see below) |
| **Maximum Render Cache Size:** | **Unlimited**, or from **100 MB** to **200 GB** |
| **Render Cache Directory** | Where the render cache is stored (see below) |
| **Auto Save Interval** | **Disabled**, **3 Minutes** (default), **5 Minutes**, **10 Minutes**, **15 Minutes** or **30 Minutes** (see below) |
| **FSEQ Version** | The `.fseq` file format (see below) |
| **FSEQ Directory** | Where `.fseq` files are written (see below) |
| **Media/Resource Directories** | Extra folders searched for audio, images and videos (see below) |
| **Default View for New Sequences** | The view preselected in the new sequence wizard, which decides which models populate the Master View |

## Render on Save

When ticked, **Save** and **Save As** render every effect on every model and group, then save the sequence and the `.fseq` file. The toolbar buttons then read **Render All and Save** and **Render All and Save As**.

When unticked, saving only writes the `.xsq` file, which is very quick, but the `.fseq` file isn't brought up to date. Use **Render All** before saving when you need a current `.fseq`, for example before uploading to FPP.

## Save FSEQ File On Save

Writes the current rendered data to the `.fseq` file when you save. If this is off, the `.fseq` isn't written and you have to **Render All** after opening a sequence to see it play. Leave it ticked unless you have a reason not to.

## Render Cache

The render cache stores the rendered frames of each effect in memory and on disk, so unchanged effects don't need to be rendered again. This can speed up rendering a lot.

| Choice | Meaning |
|---|---|
| **Enabled** | Cache every effect |
| **Locked Effects Only** | Cache only effects you have locked |
| **Disabled** | Don't cache; render everything each time |

**Maximum Render Cache Size:** limits how much disk space the cache may use.

### Render Cache Directory

With **Use Show Folder** ticked, the cache is stored in the show folder. Untick it and choose a folder to keep the cache elsewhere, such as a fast local drive. If the folder no longer exists (for example after moving computers or removing a drive), xLights goes back to the show folder. This setting is saved with the show folder.

> [!NOTE]
> **Tools › Purge Render Cache** deletes the cache for the open sequence.

## Auto Save Interval

Every few minutes xLights saves a backup copy of the open sequence if it has changed since the last save or autosave. The copy is `<sequence name>.xbkp` next to the sequence (or `__.xbkp` in the show folder for a sequence that has never been saved). No rendering is done. Unsaved layout and effect preset changes are autosaved at the same time, to `xlights_rgbeffects.xbkp` and `xlights_effectpresets.jbkp`.

If xLights finds an autosave that is newer than the file it is opening, it asks whether to use the autosave instead. See [Backup and Recovery](Backup-and-Recovery#autosave).

## FSEQ Version

| Choice | Meaning |
|---|---|
| **V1** | The original format, with every channel of every frame. Large files, but supported by almost everything |
| **V2 ZSTD** | Version 2, compressed with ZSTD |
| **V2 Uncompressed** | Version 2 without compression |
| **V2 ZLIB** | Version 2, compressed with ZLIB, for players that don't support ZSTD |
| **V2 ZSTD/sparse (Default)** | Version 2, ZSTD compressed, leaving out channel ranges that are never used. The recommended choice |

Version 2 adds compression and can skip unused channels, making files much smaller. Current FPP versions support every format; change it only if a player or controller needs a particular one.

## FSEQ Directory

With **Use Show Folder** ticked, `.fseq` files are saved next to the sequences in the show folder. Untick it and choose a folder to save them elsewhere. If the folder no longer exists, xLights goes back to the show folder. This setting is saved with the show folder.

## Media/Resource Directories

Extra folders where xLights looks for audio, image, video and other files that sequences use. Use **Add** and **Remove** to manage the list. You only need these if those files are **not** in the show folder or a folder inside it. The first folder in the list is where the new sequence wizard starts when you choose an audio file.

> [!NOTE]
> On macOS, adding a folder here also gives xLights permission to read the files in it.

## Default View for New Sequences

Choose one of your saved views to have its models start in the Master View of each new sequence; leave it blank to use the wizard's normal default of **All Models**. The new sequence wizard preselects this view in its **Select a View:** step, where you can still pick another. This setting is saved with the show folder.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/preferences/SequenceFileSettingsPanel.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/TabSequence.cpp); originally from manual chapters/chapter-five-menus/file/settings/sequences.md -->
