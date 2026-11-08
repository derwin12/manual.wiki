# Backup and Exit

[Quick Start Guide](Quick-Start-Guide) › **Backup and Exit**

Get into the habit of taking a backup at the end of every session.

![File menu](images/menus/file-menu.png)

## Take a Backup

1. Save your sequence first (**Ctrl+S**). A backup copies the files as they are on disk.
2. Choose **File › Backup**, or press **F10**.
3. xLights tells you where the backup will go (a time-stamped folder under `Backup` in your show folder) and asks you to confirm. Click **Yes**.

The backup holds your sequences and the show's configuration files: layout and models, controllers, key bindings and effect presets.

> [!NOTE]
> Backups don't include your audio, pictures or videos. Back those up separately, for example by copying the whole show folder to another drive or a cloud service.

> [!TIP]
> **File › Alternate Backup** (**F11**) writes the same backup to a second location, such as an external drive, set in [Preferences › Backup](Preferences-Backup). If something goes wrong, **File › Restore Backup** copies files back from a backup. See [Backup and Recovery](Backup-and-Recovery).

## Close and Quit

1. Choose **File › Close Sequence**.
2. Choose **File › Quit** (on macOS, **xLights › Quit xLights**, or **Cmd+Q**).

If there are unsaved changes, xLights asks first. For the sequence, click **Save Changes** to keep them, **Discard Changes** to throw them away, or **Cancel** to go back. Unsaved changes to the layout, controllers or presets are offered for saving too.

Next: [Testing](Quick-Start-Guide-Testing)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/SaveChangesDialog.cpp, src-ui-wx/app-shell/KeyBindings.cpp) and the Menus-File and Backup-and-Recovery pages; originally from manual chapters/chapter-two-quick-start-guide/backup-and-exit.md -->
