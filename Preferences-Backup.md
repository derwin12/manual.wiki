# Backup

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Backup**

The **Backup** page controls automatic backups of the show folder, how long they are kept, and where backups (F10) and alternate backups (F11) are written. What a backup contains, and how to restore one, is described in [Backup and Recovery](Backup-and-Recovery).

| Setting | Meaning |
|---|---|
| **Backup On Save** | Take a backup each time you save a sequence (Save or Save As), as if you had pressed F10 |
| **Backup On Launch** | Take a backup when xLights opens a show folder, before anything in it is changed. These backup folders have `_OnStart` at the end of their name |
| **Backup Subfolders** | Also back up files in subfolders of the show folder (a subfolder named `Backup` is skipped) |
| **Purge Backups** | Delete old backup folders automatically: **Never** (the default), **Older than 360 days**, **Older than 90 days**, **Older than 30 days** or **Older than 7 days** |
| **Backup Directory** | Where F10, Backup On Save and Backup On Launch backups go (see below) |
| **Alternative Backup Directory** | Where F11 (**File › Alternate Backup**) backups go (see below) |

## Backup Directory

With **Use Show Folder** ticked (the default), backups go into a `Backup` folder inside the show folder. Untick it and choose another folder to keep backups somewhere else; a `Backup` folder is created there. If the chosen folder no longer exists when the show folder is opened (for example after moving to another computer or removing a drive), xLights switches back to the show folder.

> [!NOTE]
> The Backup Directory is saved with the show folder (in `xlights_rgbeffects.xml`), so each show folder can back up to a different place. The other settings on this page, including the Alternative Backup Directory, apply to every show folder.

## Alternative Backup Directory

The folder used by **File › Alternate Backup** (F11). It is meant as a second copy somewhere safe, such as an external drive or a NAS. It is empty by default, and F11 reports an error until you set it.

## Purging Old Backups

Purging runs when xLights starts and when you change the setting. It looks at the date in each backup folder's name (`YYYY-MM-DD-hhmmss`) and deletes folders older than the chosen age. Folders whose names don't start with a valid date are left alone. Only the main backup directory is purged, never the alternative backup directory.

> [!TIP]
> Backups are small: they contain only sequences and configuration files, not media. Purging every 90 or 360 days is usually plenty to keep the folder tidy.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/preferences/BackupSettingsPanel.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/TabSetup.cpp, src-ui-wx/app-shell/TabSequence.cpp); originally from manual chapters/chapter-five-menus/file/settings/backup.md -->
