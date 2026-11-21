# Backup and Recovery

[Menus](Menus) › [File](Menus-File) › **Backup and Recovery**

Backing up your show regularly is good practice. xLights helps in three ways: **backups** (copies of the show folder's sequences and configuration files in a time-stamped folder), **autosave** (a running copy of your unsaved work), and **Restore Backup** to bring files back.

## What to Back Up

Anything you need to run your show, in particular:

* your sequences (`.xsq`),
* the show folder's configuration files:

| File | Contains |
|---|---|
| `xlights_rgbeffects.xml` | The layout: models, groups, views, previews and other show settings |
| `xlights_networks.xml` | Controllers |
| `xlights_keybindings.xml` | Keyboard shortcuts |
| `xlights_effectpresets.json` | Effect presets |

* your media: audio, images and videos.

> [!TIP]
> xLights backups don't include media files, or the files you imported into sequences (LOR, LSP or Papagayo files, audio you edited in Audacity, GIFs and JPEGs and so on). Back those up separately. FSEQ files can be recreated by saving the sequence again.

Copying the whole show folder (and any media folders outside it) to another drive or a cloud service is the simplest way to be sure you have everything.

## Backups

A backup copies these files from the show folder into a new folder named with the date and time, for example `Backup/2026-11-08-193012`:

* `*.xsq` sequences and `*.xml` files (including the configuration files above),
* `*.json` files (including effect presets),
* `*.xmap` mapping files and `*.xschedule` files,
* autosave files in the show folder (`*.xbkp`, `*.jbkp`); the per-computer layout and preset autosaves in the `.xlights` folder are not included,
* your key bindings (from whichever copy is in use; see below).

Files larger than 30 MB are normally skipped (the backup taken before an autosave is used includes them). With **Backup Subfolders** ticked in [Preferences › Backup](Preferences-Backup), subfolders of the show folder are copied too.

Backups are taken:

| When | How |
|---|---|
| **On demand** | **File › Backup** or **F10**. You are shown where the backup will go and asked to confirm |
| **When a show folder is opened** | If **Backup On Launch** is ticked (the default). The folder name ends in `_OnStart` |
| **Each time you save** | If **Backup On Save** is ticked |
| **Before an autosave replaces a file** | When you accept an autosave on opening (see [Autosave](#autosave)), the current files are backed up first |
| **To a second location** | **File › Alternate Backup** or **F11** writes the same kind of backup to the **Alternative Backup Directory** |

Backups go into a `Backup` folder in the show folder, unless you choose another **Backup Directory** in [Preferences › Backup](Preferences-Backup). The same page can purge old backups automatically.

> [!TIP]
> Press **F10** at any time to take a backup, and do it at least once per sequencing session. A backup copies the files as they are on disk, so save first if you want your latest changes included.

> [!NOTE]
> F11 (Alternate Backup) doesn't save the open sequence first; it backs up the sequence as it was when last saved.

xLights for iPad writes backups in the same format, so a backup made on either can be restored on the other.

## Autosave

While you work, xLights saves backup copies of unsaved changes every few minutes (3 by default; change it with **Auto Save Interval** in [Preferences › Sequences](Preferences-Sequences)):

| What | Autosaved to |
|---|---|
| The open sequence | `<sequence name>.xbkp` next to the sequence, or `__.xbkp` in the show folder for a sequence that has never been saved |
| The layout (`xlights_rgbeffects.xml`) | `xlights_rgbeffects.xbkp` in a folder of its own for each computer, under `.xlights/autosave` in the show folder |
| Effect presets (`xlights_effectpresets.json`) | `xlights_effectpresets.jbkp`, in the same per-computer folder |

Each is only written if it has changed since the last save or autosave, and nothing is rendered. Each autosave also records which computer wrote it and which version of the file it was based on, so it is only offered back on the computer that wrote it, and xLights can tell whether someone else saved the file since.

### Recovering from an Autosave

If xLights closes unexpectedly, you usually don't need to do anything special:

* When you open a sequence, or when a show folder opens, and this computer's autosave of the sequence, the layout or the effect presets holds changes that were never saved, xLights shows **Unsaved Changes Found** with the times of the current file and the autosave, and asks **Would you like to use the autosave instead?** Choose **Yes** to replace the file with the autosave. For a sequence or the layout, a backup of the current files is taken first.
* If someone else saved the file after the autosave was written (in a [shared show folder](Shared-Show-Folders#autosaves)), **Autosave and Someone Else's Changes** asks instead. For the layout and effect presets, **Merge** keeps their changes and the autosaved ones. **Save Autosave as a Copy** writes the autosave to a new file and leaves the current one alone. **Restore Anyway** replaces their version, keeping it as a copy named `<file>_before_restore_<date>_<time>`.
* An autosave written by an older version of xLights is offered as **Older Autosave Found** when it is newer than the file. Because it may be someone else's, the current file is kept as a copy if you use it.

If you choose **No** (or **Ignore**), the autosave is kept but not offered again until a newer autosave replaces it.

You can also open an autosave directly: in **File › Open Sequence** choose **Sequence Backups (\*.xbkp)**. When you save it, it is saved as the `.xsq`, overwriting the existing sequence.

## Restore Backup

To bring back files from a backup, close any open sequence and choose **File › Restore Backup**.

![Restore Dialog](images/menus/restore-backup.png)

The **Restore Dialog** shows the backup folder location at the top and the list of **Backups:** on the left, newest first. Select one to see what it contains:

| Tab | What it shows |
|---|---|
| **Controllers/Layout** | The configuration files in the backup (`xlights_networks.xml`, `xlights_rgbeffects.xml`, `xlights_keybindings.xml`, `xlights_effectpresets.json`), all ticked, beside a summary of the controllers (IP/COM port, type, protocol) and models (type, start channel, preview) they contain |
| **Sequences** | The sequences in the backup, for you to tick the ones to restore |

Tick the files you want, untick the ones you don't, and click **Restore Files**. The ticked files are copied back into the show folder, replacing the current ones, and the show folder is reloaded.

> [!TIP]
> Restoring replaces your current files. If you aren't sure which backup you want, press F10 first so you can get back to where you are now.

Key bindings are restored to both the show folder and your user settings folder, so both copies stay in step.

## Key Bindings and Backups

xLights keeps your key bindings in both the show folder and your user settings folder, and keeps them in step on every save, backup and restore. **Use keybindings from** in [Preferences › Other](Preferences-Other) chooses which copy is used; a backup takes that copy.

<!-- maintained-in-wiki: updated for xLights 2026.21 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/RestoreBackupDialog.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-core/utils/ShowAutosave.h, src-ui-wx/app-shell/TabSetup.cpp, src-ui-wx/import_export/SeqFileUtilities.cpp, include/globals.h); originally from manual chapters/chapter-five-menus/file/backup-and-recovery.md -->
