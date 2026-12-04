# File

[Menus](Menus) › **File**

The **File** menu creates, opens, saves and closes sequences, opens the Preferences, Sequence Settings and Key bindings dialogs, exports a video of the House Preview, changes the show folder, and backs up or restores the show folder. When live collaboration is turned on, it also hosts and joins [live collaboration](Live-Collaboration) sessions. New Sequence, Open Sequence, Save, Save As and Select Show Folder also have buttons on the main toolbar.

![File menu](images/menus/file-menu.png)

| Item | Shortcut | What it does |
|---|---|---|
| **New Sequence** | Ctrl+N | Starts the new sequence wizard. See [New Sequence](New-Sequence) |
| **Open Sequence** | Ctrl+O | Opens an existing sequence |
| **Open Recent Sequence** | | Lists recently opened sequences |
| **Save** | Ctrl+S | Saves the open sequence (rendering first if **Render on Save** is on) |
| **Save Sequence As** | | Saves the open sequence under a new name |
| **Close Sequence** | | Closes the open sequence, offering to save changes |
| **Collaborate** | | *Only when **Live collaboration (beta)** is on.* Host or join a live session where several people edit one sequence at once. See [below](#collaborate) |
| **Preferences...** | Ctrl+, | Global xLights settings. See [Preferences](File-Preferences) |
| **Sequence Settings** | | Settings for the open sequence. See [Sequence Settings](Sequence-Settings) |
| **Key bindings** | | Edit keyboard shortcuts |
| **Export House Preview Video** | | Plays the sequence and records the House Preview to an MP4 file |
| **Select Show Folder** | | Picks a different show folder |
| **Recent Show Folders** | | Switches to a show folder used recently |
| **Favorite Show Folders** | | Switches to a show folder you have pinned as a favorite |
| **Backup** | F10 | Backs up the show folder now |
| **Restore Backup** | | Restores files from an earlier backup |
| **Alternate Backup** | F11 | Backs up the show folder to the alternate backup location |
| **Quit** | Alt+F4 | Closes xLights |

> [!NOTE]
> On macOS, **Preferences...** (**Cmd+,**) and **Quit** (**Cmd+Q**) are in the xLights application menu rather than the File menu, and the File menu has two extra items: **Revert To...** and **Open New xLights Instance** (see [below](#macos-only-items)).

## New Sequence

Starts the new sequence wizard, where you choose a musical, animation or effect sequence, its frame rate and the view to start from. See [New Sequence](New-Sequence).

## Open Sequence

Opens the **Choose sequence file to open** window at the folder you last opened a sequence from. The file types offered are:

| File type | Notes |
|---|---|
| **xLights Sequence files (\*.xsq;\*.xml)** | Normal sequences. Old sequences saved as `.xml` still open |
| **FSEQ files (\*.fseq)** | Opens the `.xsq` that the `.fseq` refers to |
| **Sequence Backups (\*.xbkp)** | Opens an autosave file. When you save it, it is saved as the `.xsq`, overwriting the existing sequence |

If the sequence has an autosave (`.xbkp`) file that is newer than the `.xsq`, xLights asks whether to open the autosave instead. See [Backup and Recovery](Backup-and-Recovery#autosave).

> [!NOTE]
> `xlights_rgbeffects.xml`, `xlights_networks.xml` and `xlights_keybindings.xml` are show configuration files, not sequences, and xLights refuses to open them as one.

### Models Missing From Your Layout

When a sequence has effects on a model that is not in your layout, xLights opens **Sequence Element Mismatch** for each one ("Model '...' does not exist in your list of models"):

| Choice | What happens |
|---|---|
| **Delete this element from the sequence** | The model and its effects are dropped from this sequence |
| **Map effects to other elements** | Once all the questions are answered, the import mapping window opens so you can map these models' effects onto your own, as in [Import Effects](Menus-Import) |
| **Rename this element to:** | Pick one of your models; the effects move to it. Tick **Also add alias to model (auto-remap future sequences)** to give your model an `oldname:` alias, so later sequences that use the old name are renamed automatically without asking |

If one of your models has an alias matching the missing name, **Rename** is preselected with that model. If it is an `oldname:` alias, the rename happens without the dialog. See [Aliases](Model-Settings#aliases).

A missing **submodel**, a model still missing after mapping, or a model group that has node or strand effects gets a shorter **Warning** prompt: **Rename the model in the sequence**, **Delete the model in the sequence**, **Map the effects to different models** or **Ignore (Handle Later) - Effects will not render**, with an **Also add alias to selected item** tick when renaming.

If more than 7 models are missing, xLights first suggests importing the sequence instead (**File › Import Effects** into a new sequence). **Yes** goes through the models one by one, and **No** skips the questions and sends them all to the mapping window.

> [!CAUTION]
> **Cancel** in Sequence Element Mismatch deletes that model and every remaining missing model from the sequence without asking. Don't save if that wasn't what you wanted.

## Open Recent Sequence

Lists the sequences you opened most recently; pick one to open it.

## Save and Save Sequence As

**Save** saves the open sequence. If it has never been saved you are asked for a name first. **Save Sequence As** always asks for a new name.

When **Render on Save** is ticked in [Preferences › Sequences](Preferences-Sequences) (it is off by default), xLights renders all effects before saving and writes the `.fseq` file as well as the `.xsq`; the toolbar buttons are then labelled **Render All and Save** and **Render All and Save As**. Progress shows in the status bar at the bottom of the window. Click the progress bar to open a window listing the render progress of each model and group.

When the save finishes, the status bar shows the name of the file and how long the save took.

If **Backup On Save** is ticked in [Preferences › Backup](Preferences-Backup), a backup of the show folder is taken each time you save.

## Close Sequence

Closes the open sequence. If there are unsaved changes, a dialog offers **Save Changes**, **Discard Changes** or Cancel (which returns you to the sequence).

## Collaborate

Only shown when **Live collaboration (beta)** is ticked in [Preferences › Other](Preferences-Other#live-collaboration-beta) (off by default), or while a session is running. See [Live Collaboration](Live-Collaboration).

| Item | What it does |
|---|---|
| **Host Session...** | Lets others on this network edit the open sequence with you, using a pairing code |
| **Host via SharePlay - Start in FaceTime Call** / **Host via SharePlay - Invite with Messages...** | *macOS only.* Edits the open sequence with the people in a FaceTime call or Messages conversation |
| **Join Session...** | Joins a sequence someone on this network (or, on a Mac, in your SharePlay call) is hosting. On Windows and Linux you can also join by address |
| **Session Window...** | Shows the session's pairing code, participants and roles |
| **End Session** / **Leave Session** | The host ends the session for everyone; others leave it |

While you are in a session, closing the sequence ends the session (host) or leaves it, and on a computer that joined, **Save** works as **Save As**.

## Preferences

Global settings that apply to every show folder. See [Preferences](File-Preferences).

## Sequence Settings

Settings stored in the open sequence: media, duration, frame timing, metadata, timing tracks, embedded media, sequence faces, data layers and audio tracks. See [Sequence Settings](Sequence-Settings).

## Key bindings

Opens the **Edit Keybindings** dialog, where you can change the key for any action, and add keys that drop a particular effect (**Add Effect**), apply a preset (**Add Preset**) or apply a setting (**Add Apply Setting**). The **Scope:** filter narrows the list to the shortcuts that apply on a particular tab. Click **Save** to keep your changes.

Key bindings are stored both in the show folder and in your user settings folder and kept in step; **Use keybindings from** in [Preferences › Other](Preferences-Other) chooses which copy wins. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the default keys.

## Export House Preview Video

Plays the open sequence and records the House Preview window to an MP4 file. You first choose the **Resolution:**:

| Option | Size |
|---|---|
| **Current House Preview Size** | The size of the House Preview pane right now |
| **1280 x 720 (HD)** | |
| **1920 x 1080 (Full HD)** | |
| **2560 x 1440 (QHD)** | |
| **3840 x 2160 (4K UHD)** | |
| **Custom** | Enter a **Width:** and **Height:** |

xLights resizes the preview to the chosen size while it records, so you no longer need to make the House Preview window as large as possible first. You then choose where to save the `.mp4` file. The video codec and bitrate are set under **Video Export Settings** in [Preferences › Other](Preferences-Other#video-export-settings).

## Select Show Folder

Opens a folder picker to change the show folder. The show folder holds `xlights_rgbeffects.xml` (layout and models), `xlights_networks.xml` (controllers), `xlights_keybindings.xml` and your sequences.

You can also click the **Show:** label at the bottom of the Layout tab to open the **Directories** dialog, which has more options, including changing the show folder only temporarily and a base show folder. See [Show Directory](Show-Directory).

> [!NOTE]
> The first time you run xLights with no show folder set, it offers to create and use a default show folder in your Documents folder (`Documents/xLights`) so you can get started straight away. Choose No to pick a different folder.

## Recent Show Folders

Lists show folders you have used before. Pick one to switch to it.

## Favorite Show Folders

Lists the show folders you have pinned as favorites, by name. Pick one to switch to it. The submenu is greyed out until you have at least one favorite.

Favorites are managed in the **Directories** dialog (click the **Show:** label at the bottom of the Layout tab): **Add Current** pins the current show folder and asks for a name, **Rename** changes the name shown in this menu, and **Remove** unpins it. See [Show Directory](Show-Directory).

## Backup

Copies the show folder's configuration files and sequences into a new time-stamped folder under `Backup` (in the show folder, or the backup folder set in [Preferences › Backup](Preferences-Backup)). You are told where the backup will go and asked to confirm. Press **F10** at any time to do the same.

See [Backup and Recovery](Backup-and-Recovery).

> [!TIP]
> Press F10 at least once each sequencing session. A backup copies the files as they are on disk, so save first if you want your latest changes included.

## Restore Backup

Opens the **Restore Dialog**, where you pick a backup folder and tick the controller, layout, key binding, preset and sequence files to copy back into the show folder. Close the open sequence first. See [Backup and Recovery](Backup-and-Recovery#restore-backup).

## Alternate Backup

Backs up to the **Alternative Backup Directory** set in [Preferences › Backup](Preferences-Backup), for example an external drive or NAS. Press **F11** at any time to do the same. If no alternate location is set, or it doesn't exist, xLights shows an error; set the folder in Preferences first.

> [!NOTE]
> Like F10, Alternate Backup copies the files as they were last saved; it does not save the open sequence first.

## Quit

Closes xLights. If there are unsaved changes to the sequence, layout, controllers or presets, you are asked whether to save each of them first.

## macOS-Only Items

| Item | What it does |
|---|---|
| **Revert To...** | A submenu with **Last Saved** and any earlier saved versions of the open sequence that macOS has kept. Pick one to close the sequence and reopen it at that version |
| **Open New xLights Instance** | Starts a second copy of xLights, for example to work in another show folder. Also on the Dock icon's right-click menu as **Open New Instance** |

## In This Section

- [New Sequence](New-Sequence)
- [Preferences](File-Preferences)
- [Sequence Settings](Sequence-Settings)
- [Backup and Recovery](Backup-and-Recovery)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/app-shell/Collaboration.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/import_export/SeqFileUtilities.cpp, src-ui-wx/app-shell/TabSetup.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/app-shell/KeyBindingEditDialog.cpp, src-ui-wx/app-shell/SaveChangesDialog.cpp, src-ui-wx/setup/ShowDirectoriesDialog.cpp, src-ui-wx/layout/HousePreviewExportOptionsDialog.cpp); originally from manual chapters/chapter-five-menus/file/README.md -->
