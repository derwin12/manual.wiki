# Upgrade

[Installation](Installation) › **Upgrade**

Installing a new version of xLights doesn't touch your show: sequences, layout, controllers and media live in your show and media folders, not in the program folder, and your preferences are kept. Still, take a backup before every upgrade.

## Before You Upgrade

1. Save the sequence you are working on and close it. Changes that haven't been saved are not in a backup.
2. Press **F10** (**File › Backup**) to back up the show folder. **F11** (**File › Alternate Backup**) writes a second copy to the **Alternative Backup Directory**.
3. Back up your media (audio, video, images) separately; xLights backups don't include media files.

> [!TIP]
> With **Backup On Launch** ticked in [Preferences › Backup](Preferences-Backup) (the default), xLights also backs up the show folder every time it opens it, so the first start of a new version always leaves a backup of the files as they were.

See [Backup and Recovery](Backup-and-Recovery) for what a backup contains and how to restore one.

## Installing the New Version

| Platform | How to upgrade |
|---|---|
| **Windows** | **Help › Check for Updates** finds a newer release and can download and run the installer for you. Or download the installer yourself and run it, keeping the same destination folder, or run `winget upgrade --id xLightsSequencer.xLights`. See [Windows](Installation-Windows) |
| **macOS** | The Mac App Store updates xLights like any other app. See [MacOS](Installation-MacOS) |
| **Linux** | **Help › Check for Updates**, or download the new AppImage and make it executable; you can delete the old one once the new one runs. See [Linux](Installation-Linux) |

xLights also checks for a newer release when it starts (Windows and Linux). See [Check for Updates](Menus-Help#check-for-updates).

> [!NOTE]
> Sequences saved in a newer version of xLights may not open correctly in an older one. If you need to go back to an earlier release, use the backup you took before upgrading.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, .github/workflows/Ubuntu_Window_Release.yml) and the Backup-and-Recovery and Menus-Help pages; originally from manual chapters/chapter-three-installation/backup.md -->
