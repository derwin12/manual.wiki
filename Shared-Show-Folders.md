# Shared Show Folders

[Controllers](Controllers-Tab) › **Shared Show Folders**

A show folder can be used by more than one person or computer at the same time: two people sequencing the same show, a desktop and a laptop, or a computer and an iPad. The folder can be on a network share or kept in step by a sync client such as Dropbox, iCloud Drive, OneDrive, Google Drive, Nextcloud or Syncthing.

xLights makes sure that one person's saved work is never silently replaced by another's. It does this for the show-wide files that everyone saves into, and for sequences:

| File | Contains | What xLights does when someone else changed it |
|---|---|---|
| `xlights_rgbeffects.xml` | The layout: models, groups, views, 3D objects and other show settings | Warns, merges, brings changes in while open |
| `xlights_networks.xml` | Controllers | Warns, merges, brings changes in while open |
| `xlights_effectpresets.json` | [Effect presets](Effect-Presets) | Warns, merges, brings changes in while open |
| Sequences (`.xsq`) | One sequence | Warns before overwriting; warns when someone else has it open |

> [!IMPORTANT]
> Everyone sharing the folder should use xLights 2026.21 or later. Older versions still overwrite each other's changes without asking.

> [!TIP]
> To edit **one sequence at the same time**, with each change showing up for the others as it is made, use a [live collaboration](Live-Collaboration) session instead (beta, **File › Collaborate**). A shared show folder is for working on the same files at different times, or on different sequences; xLights merges what each person saves. In a live session only the host saves, and the others' show folders are never written to.

## Before You Overwrite Someone Else's Work

xLights remembers what each file held when you opened (or last saved) it. When you save and the file on disk has changed since then, because someone else saved it or another program changed it, you are asked first.

For the layout, controllers and effect presets, the **File Changed by Someone Else** message offers:

| Button | What it does |
|---|---|
| **Merge** | Keeps their changes and yours (see [Merging on Save](#merging-on-save)). This is the default |
| **Save Mine as a Copy** | Writes your version to a new file beside the original, named `<file>_mine_<date>_<time>`, and leaves the original as the other person saved it. Your changes stay open and are still marked as unsaved |
| **Overwrite** | Replaces their changes with yours |
| **Cancel** | Saves nothing |

If the version you started from is no longer known, the changes cannot be merged and only **Overwrite**, **Save Mine as a Copy** and **Cancel** are offered.

For a sequence, **Sequence Changed by Someone Else** offers **Overwrite**, **Save As...** (save your version under another name) or **Cancel**. Sequences are not merged.

Batch render, command line and automation saves never overwrite someone else's changes: they save only when nobody else changed the files, or when the changes merge with nothing to decide.

## Merging on Save

When you choose **Merge**, xLights combines the two versions item by item (each model, group, 3D object, controller, view and preset), using the version you opened as the starting point:

- Changes that don't touch the same thing are merged without asking. If you moved one model and they changed another, both changes are kept. Separate settings of the same model merge too: you can change its brightness while they change its start channel.
- Renames are followed. If they renamed a model and you changed it, or put it in a group, your change lands on the renamed model. Group members, views, chained start channels and controller connections that name a renamed model or controller are updated.
- Controllers are merged first, so a model that uses a controller they renamed follows the new name.
- Formatting differences (attribute order, spacing, `6.0` against `6.000000`) are not treated as changes.

You are only asked where you both changed the same thing differently, for example you both changed the same setting of one model, you changed a model they deleted, or you both added a model with the same name. The **Merge Changes** window lists these:

<!-- SCREENSHOT: Merge Changes window with two conflicts listed, one a deleted model with effects, showing the Before / Yours / Theirs boxes and the Keep buttons -->

| Part | What it shows or does |
|---|---|
| List | **File**, **Item**, **What changed**, and your choice under **Keep** |
| **Before either change** / **Yours** / **Theirs (saved on disk)** | The value before either change, your value and theirs, for the selected line |
| **Keep Mine** / **Keep Theirs** | Choose which version to keep for the selected line |
| **Keep Both** | Only when you both added an item with the same name: keeps theirs and adds yours under a new name |
| **All Mine** / **All Theirs** | Choose the same side for every line |
| **Save** | Saves the merged files. Only enabled when every line has a choice; the status at the bottom says how many are still to choose |
| **Cancel** | Saves nothing |

### A Model the Open Sequence Uses Was Deleted

If the other person deleted a model or group that the open sequence has effects on, it is never removed silently. It is listed in **Merge Changes** with three choices:

| Button | What it does |
|---|---|
| **Keep Model** | Keeps the model in the layout, with its effects |
| **Delete Model & Effects** | Lets the deletion stand and removes the model's row and its effects from the open sequence |
| **Map Effects To...** | Lets the deletion stand and moves the row's effects to another model or group. You pick from the models and groups that don't already have a row in the open sequence |

Deleting or mapping changes the open sequence, and can be undone with **Undo** as one step.

### After the Save

The merged files are loaded straight away, without closing the open sequence. Rows of models that were renamed follow the new names.

If there is something you should know, a **Saved with Someone Else's Changes** report lists:

- **Brought in:** what came in from the other person's changes,
- **Renamed:** models, groups and controllers they renamed,
- **Please check:** references the merge left broken that your own version didn't have, such as a start channel chained to a model that no longer exists, a group member that is gone, a model naming a missing controller, or two models with the same name,
- **Model checks:** new problems found by the model checks, such as overlapping channels.

## Bringing In Others' Changes While You Work

You don't have to wait until you save. While a show is open, xLights watches the layout, controllers and effect presets files. When someone else saves one of them, their changes are brought into the open show right away and merged with any unsaved edits of yours. Your own unsaved edits stay unsaved; their changes don't mark anything as needing a save.

xLights waits while a sequence or effect is playing, while a dialog is open, during a mouse drag and while a save is running, and brings the changes in as soon as that ends.

A notice appears in the status bar, for example *Layout updated by Sam on Office-PC — 3 items changed*. It disappears by itself after a while; hover over it to see what changed.

Where you and they changed the same thing, nothing is brought in until you decide. The notice says how many items need your decision and has a **Review...** button, which opens **Merge Changes** with an **Apply** button instead of **Save**. Click **Dismiss** to hide the notice; until you review, saving asks the same questions.

<!-- SCREENSHOT: status bar with the "Layout updated by ... — 1 needs your decision" notice and the Review... and Dismiss buttons -->

## Who Else Is Working

Each copy of xLights that has the show folder open notes who it is, which sequence it has open and whether it has unsaved layout or controller changes. Others read this to warn you:

- **Opening a sequence someone else has open** shows **Sequence Open Elsewhere**, for example *Sam has this sequence open on Office-PC (last seen 2 min ago). Opening it too can lose one of your changes.* Choose **Open Anyway** or **Cancel**.
- **While someone else has unsaved layout or controller changes**, the status bar shows, for example, *Sam on Office-PC is editing the layout*. Saving changes to the same files at the same time can lose one of them, so it's best to agree who saves first.

This is advisory only: nothing is locked. Because sync clients can be slow, someone counts as present for 5 minutes after their copy of xLights last updated its note.

## Autosaves

[Autosaves](Backup-and-Recovery#autosave) of the layout and the effect presets are kept separately for each computer, in the `.xlights/autosave` folder inside the show folder, so two people no longer overwrite each other's crash recovery. Sequence autosaves (`.xbkp`) stay next to the sequence. Either way, an autosave is only offered back on the computer that wrote it.

If someone else saved the file after your autosave was written, restoring the autosave would replace their changes, so **Autosave and Someone Else's Changes** asks what to do:

| Button | What it does |
|---|---|
| **Merge** | Layout and effect presets only: keeps their changes and the autosaved ones, asking in **Merge Changes** where both changed the same thing |
| **Save Autosave as a Copy** | Writes the autosave to a new file beside the original and leaves the original as it is |
| **Restore Anyway** | Replaces the file with the autosave. Their version is kept as a copy named `<file>_before_restore_<date>_<time>` |
| **Ignore** | Doesn't restore it, and doesn't offer it again |

An autosave written by an older version of xLights can't tell which computer wrote it. It is offered as **Older Autosave Found** if it is newer than the file, and restoring it keeps the current file as a copy.

## Conflicted Copies from Sync Clients

When two people save the same file at nearly the same time, a sync client may keep both versions by saving one as a *conflicted copy*, for example:

| Sync client | Conflicted copy of `xlights_rgbeffects.xml` |
|---|---|
| Dropbox | `xlights_rgbeffects (Sam's conflicted copy 2026-11-18).xml` |
| iCloud Drive | `xlights_rgbeffects 2.xml` |
| OneDrive | `xlights_rgbeffects-LAPTOP.xml` |
| Google Drive | `xlights_rgbeffects(1).xml` |
| Nextcloud | `xlights_rgbeffects (conflicted copy 2026-11-18 104512).xml` |
| Syncthing | `xlights_rgbeffects.sync-conflict-20261118-104512-ABCDEFG.xml` |

When a show folder opens and it holds a conflicted copy of the layout, controllers or effect presets file, xLights shows **Conflicted Copy Found** and offers:

| Button | What it does |
|---|---|
| **Merge** | Merges the copy into the file. Where the copy and the current file both changed the same thing, **Merge Changes** asks which to keep (**Copy** or **Current**). Afterwards the copy is moved to `Backup/ConflictedCopies` in your backup folder, and the file as it was before the merge is kept there too |
| **Ignore** | Leaves the copy alone and doesn't ask about it again |
| **Not Now** | Asks again next time the show folder opens |

If no earlier version of the file can be found to compare them with, every difference is listed for you to decide.

## Renamed Models in Older Sequences

xLights keeps a record of models, groups and controllers renamed in the layout, here or by someone else sharing the folder. When you open a sequence that was saved before a rename, its rows are renamed to match and a **Renamed Models** message lists them (*old name → new name*), instead of asking about missing models. Save the sequence to keep the new names.

## Safe Saving

The layout, controllers, effect presets and sequences are written to a temporary file first and then swapped in for the old file in one step, so a crash, or a sync client copying the file at that moment, never sees a half-written file. The file keeps its tags, permissions, creation date and hard links. The temporary files are named so that common sync clients skip them.

## The .xlights Folder

xLights keeps the notes about who is working and the per-computer autosaves in a `.xlights` folder inside the show folder. Let your sync client sync it along with the rest of the show; backups and packaging skip it.

## On iPad

xLights for iPad does the same, with these differences:

- **Changed by Someone Else** offers **Merge**, **Overwrite**, **Save a Copy** and **Cancel**. The conflicts are listed in a **Merge Changes** sheet with a **Keep** choice for each one; for a deleted model the choices are *Keep the model and its effects*, *Delete it and its effects from the sequence*, or *Map its effects to* another model.
- **Sequence Open Elsewhere** offers **Open Anyway**, **Open Read-Only** or **Cancel**.
- Who else is editing the layout or controllers is shown in an orange banner at the top of the layout editor.
- Others' changes are brought in once playback or a drag ends. Where you both changed the same thing, a banner offers **Review**. To merge others' changes only when you save, turn off **Bring In Others' Show Changes** in the **Folders** settings (the folder button in the toolbar, or **Configure Folders…**).
- Autosaves are kept per iPad. Restoring one after someone else saved offers **Save Autosave as a Copy**, **Restore Anyway** or **Ignore**; it can't be merged.
- Conflicted copies are offered for merging in the same way.

## See Also

- [Live Collaboration](Live-Collaboration)
- [Show Directory](Show-Directory)
- [Backup and Recovery](Backup-and-Recovery)
- [Edit menu: what Undo covers](Menus-Edit#what-undo-covers)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/app-shell/Collaboration.cpp, src-core/utils/ShowFileGuard.h, ShowSaveMerge.h, ShowFileMerge.h, ShowPresence.cpp, ShowAutosave.h, ShowConflictedCopies.h, LayoutRenameHints.h, src-core/render/ShowFileLiveMerge.cpp, src-ui-wx/app-shell/ShowFileMergeDialog.cpp, ShowFileWatch.cpp, TabSequence.cpp, TabSetup.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-iPad/App/ShowFileConflictAlert.swift, FolderConfigView.swift, XLightsApp.swift); originally from manual new page -->
