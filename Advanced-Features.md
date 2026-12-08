# Advanced Features

[Home](Home) › **Advanced Features**

This page gathers the power-user tools in xLights that sit outside the everyday sequencing workflow. Each has its own page; the two covered here in brief are **Backup and Restore** and the **Search Effects** window.

## Backup and Restore

xLights can copy your show folder's sequences and configuration files into a time-stamped backup folder, keep a running autosave of unsaved work, and restore files from an earlier backup.

| Item | Where | Shortcut |
|---|---|---|
| **Backup** | File menu | F10 |
| **Alternate Backup** (to a second location) | File menu | F11 |
| **Restore Backup** | File menu | |
| When backups are taken, where they go, purging old ones | **File › Preferences › Backup** | |

> [!TIP]
> Backups cover sequences and configuration files but not your audio, images and videos. Back those up separately.

For the full details see:

- [Backup and Recovery](Backup-and-Recovery): what a backup contains, when backups are taken, autosave and recovering from it, and the Restore dialog.
- [Preferences › Backup](Preferences-Backup): **Backup On Save**, **Backup On Launch**, **Backup Subfolders**, the backup and alternative backup directories, and purging old backups.

## Search Effects

The **Search Effects** window finds effects anywhere in the open sequence by the text of their settings or colors: for example every effect that uses a particular image file, a particular color value, or a particular setting value. It saves scrolling through every row and layer by hand.

Open it with **View › Windows › Search Effects**. It is a tick item, so choosing it again hides the window. The window (titled **Search Panel**) docks on the left of the sequencer by default.

![Search Effects window](images/advanced-features-search-effects.png)

| Control | What it does |
|---|---|
| **Model:** | Limits the search to one model, or `<<ALL>>` to search every model |
| **Search:** | The text to look for |
| **Regex** | Off: a case-insensitive "contains" match. On: the search text is a regular expression |
| **Find** | Runs the search |
| **Select All** | Selects every effect in the results |

How the search works:

- Each effect setting is checked as `name=value` text, for example `E_TEXTCTRL_Bars_Cycles=1.0`, so you can search for a setting name, a value, or both. The effect's colors (palette) are checked the same way.
- Effects on the model's submodels and strands are searched too. Timing tracks are not.
- Effect names, model names and timing mark labels are not searched.

Each result shows the matching `name=value`, the effect's start and end times, the effect name, and (when searching all models) the model name. The count of matches (**N Effects Found**) is shown below the list. Click a result to select that effect on the grid and show its settings; select several results, or click **Select All**, to select them all, ready for a bulk edit. If only one effect is found it is selected straight away.

> [!NOTE]
> The **Select Effect** window (**View › Windows › Select Effect**, **Ctrl+F11**) is a different tool: it picks effects by effect type, render style, model, color and time. See [Windows](View-Windows#select-effect).

## More Advanced Tools

| Page | What it covers |
|---|---|
| [Command Palette](Command-Palette) | **Ctrl+Shift+K** (**Cmd+Shift+K** on macOS): search for and run any menu command or add any effect by typing |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Every default key, and how to change them |
| [Lua Scripting](Lua-Scripting) | **Tools › Run Scripts**: automate xLights with Lua scripts |
| [Automation](Automation) | Drive xLights from other programs and AI assistants (xlDo, REST, MCP), and approve their edits |
| [Effect Symbols](Changing-An-Effect#effect-symbols) | Define an effect once and link many effects to it, so editing one changes them all |
| [Effect Presets](Effect-Presets) | Save effects (with their settings and layers) to reuse and share |
| [Value Curves](Value-Curves) | Make an effect setting change over the length of the effect |
| [Song Structure Regions](Song-Structure-Regions) | Split the song into named sections and copy, recolor or fill them as a whole |
| [Perspectives](View-Perspectives) | Save and switch between window layouts |
| [Batch Render](Menus-Tools#batch-render) | Render and save many sequences in one go |
| [Package Sequence](Menus-Tools#package-sequence) | Zip a sequence with its media and layout to share it |
| [Generate Moving Head Effects](Menus-Tools#generate-moving-head-effects) | Add moving head effects driven by bars and sections timing tracks |
| [Check Sequence](Menus-Tools#check-sequence) | Look for problems in the layout, controllers and sequence |

## See Also

- [Menus](Menus)
- [Sequencer Tab](Sequencer-Tab)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/diagnostics/SearchPanel.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/sequencer/MainSequencer.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally a wiki page -->
