# Show Directory

[Controllers](Controllers-Tab) › **Show Directory**

The **show directory** (show folder) holds everything a show needs: the layout and controller files
(`xlights_rgbeffects.xml`, `xlights_networks.xml`), sequences (`.xsq`), rendered sequence files
(`.fseq`), and the pictures, videos and other media they use. xLights also looks here first whenever
it asks for a file.

When xLights is run for the first time without a show folder, it offers to create one at
`Documents/xLights` or lets you pick one.

## Changing the Show Directory

The current show folder is shown at the bottom of the **Layout** tab:

![Show folder footer on the Layout tab](images/controllers/layout-show-folder-footer.png)

- Click the **folder button** or the **Show:** label to open the **Directories** dialog.
- **Shift+click** the label to open the folder in your file manager.
- A **temporary** show folder is shown in **yellow, bold** text.
- The **File** menu also has **Select Show Folder** (a plain folder picker, without favourites or a temporary
  switch), **Recent Show Folders** and **Favorite Show Folders**; **Tools › Search for Show Folders** lists the show
  folders xLights has used before (read from its log files), with **Change Temporary**, **Change Permanently** and
  **Open in Explorer** buttons.

![Directories dialog](images/controllers/directories-dialog.png)

| Button | What it does |
|---|---|
| **Change Permanently** | Choose your main show folder. It is remembered when xLights restarts |
| **Change Temporarily** | Switch to another folder until xLights is closed (or you click **Restore to Permanent**). Useful for importing a sequence or looking at someone else's show. Once a temporary folder is in use, **Change Temporarily Again** switches to a different one |
| **Favorite Show Folders** | A list of folders you switch between often. **Add Current**, **Rename**, **Remove**, then **Switch Permanently** or **Switch Temporarily** to the selected one |

Double-click the show directory path to open it in your file manager. The dialog closes by itself
after a successful change.

### Base Show Folder

When **Enable Base Show Folder Settings** is turned on in Preferences, the dialog also has a
**Base Show Directory**: a shared folder whose controllers, models and 3D objects are merged into
this show. It has **Change**, **Open**, **Clear**, **Auto Update On Load** and **Update** buttons.
Items from the base folder are marked with a link icon, and **Promote to Base Show Folder** /
**Unlink from Base Show Folder** on the right-click menus move items between the two.

With **Auto Update On Load** ticked, the base folder's controllers, models and objects are merged in each time the show opens, but only if the base folder has changed since the last saved sync, so opening the show doesn't mark it as needing a save for no reason. **Update** merges straight away whether or not anything changed.

If a controller, model or group in this show has the same name as one in the base folder but isn't linked to it, xLights asks whether to take the base folder's version. **Yes to All** / **No to All** answer every remaining clash in that merge, across controllers, models and objects.

## Organising Show Folders

> [!TIP]
> Keep a separate show folder for each event, for example one for Halloween, one for Christmas or one per year.
> Start a new year by copying sequences from the previous year's show folder.

> [!TIP]
> Keep the name of the folder that holds `xlights_rgbeffects.xml` the same from year to year, and
> make the new folders one level up, so xLights can adjust file paths automatically. For example use
> "2018/Christmas" then "2019/Christmas" (same last folder name) rather than "Christmas/2018" and "Christmas/2019".

> [!CAUTION]
> Pictures and faces are stored with their full path. If you don't follow the structure above, they
> won't be found after you change the show folder.

If you move a show folder, for example from `c:\show` to `e:\xxx\yyy\show`, it keeps working as long as
every file the sequences need is inside the show folder or one of its subfolders. Files elsewhere are
still used if they are still there.

> [!WARNING]
> Moving the folder to a USB drive or Dropbox this way works. Renaming the last folder (for example to
> `c:\show_old`) and setting that as the show folder does not: the files won't be found.

## Sharing a Show Folder

Several people, computers or iPads can use one show folder at the same time, on a network share or through a sync client such as Dropbox, iCloud Drive, OneDrive, Google Drive or Syncthing. xLights warns before you overwrite changes someone else saved, merges their layout, controller and effect preset changes with yours, keeps autosaves separate for each computer, and tells you when someone else has your sequence open. When you open a sequence saved before models were renamed in the layout, its rows are renamed to match. See [Shared Show Folders](Shared-Show-Folders).

## Files Outside the Show Folder

- Sequences must be saved inside the show folder. Opening one stored elsewhere shows a warning first.
- When you pick a picture, video or other media file outside the show and media folders, xLights offers
  to copy it into the show, including **Copy to sequence's imported media folder** (`ImportedMedia/<sequence name>/`).

<!-- maintained-in-wiki: updated for xLights 2026.21 from source (src-ui-wx/setup/ShowDirectoriesDialog.cpp, layout/LayoutPanel.cpp, app-shell/TabSequence.cpp, sequencer/tabSequencer.cpp) and screenshots; originally from manual chapters/chapter-four-set-up/directories.md -->
