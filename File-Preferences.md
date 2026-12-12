# Preferences

[Menus](Menus) › [File](Menus-File) › **Preferences**

The **Preferences** dialog holds the global xLights settings. Most are stored in your user settings, so they stay the same when you switch show folders. A few folder and view settings (**Backup Directory**, **FSEQ Directory**, **Render Cache Directory** and **Default View for New Sequences**) are saved with the show folder instead, in `xlights_rgbeffects.xml`. Open it with **File › Preferences...** (**Ctrl+,**). On macOS it is in the xLights application menu (**Cmd+,**).

On Windows and Linux the dialog lists its pages down the left side, each with an icon; click a page to show its settings on the right, then click **OK** to keep your changes or **Cancel** to discard them. On macOS it is a native settings window with the pages as icons along the top, and changes take effect straight away.

> [!NOTE]
> Your user settings are kept in `settings.json` in the xLights application data folder: `%APPDATA%\xLights` on Windows, `Library/Application Support/xLights` in your home folder on macOS, and `~/.config/xLights` on Linux. Settings from older versions are moved into it automatically the first time a newer version runs.

![Preferences dialog](images/menus/preferences-dialog.png)

> [!NOTE]
> Preferences can't be opened when xLights is running in read-only mode.

| Page | What it covers |
|---|---|
| [Backup](Preferences-Backup) | When backups are taken, how long they are kept and where they go |
| [View](Preferences-View) | Icon, handle and palette sizes, Effect Assist, House Preview behaviour, zooming |
| [Effects Grid](Effects-Grid) | Sequencer grid spacing, effect backgrounds, snapping, double-click and paste behaviour |
| [Sequences](Preferences-Sequences) | Render on save, render cache, autosave, FSEQ format and folders, media folders, default view |
| [Output](Preferences-Output) | Frame sync, network interface, duplicate frame suppression, API port, API edit approval and access, SFX (flame, spark, CO2) output |
| [Check Sequence](#check-sequence) | Turn individual Check Sequence warnings off |
| [Random Effects](#random-effects) | Which effects **Create Random Effects** may use |
| [Colors](Preferences-Colors) | The colours used in the sequencer and layout, and colour themes |
| [Other](Preferences-Other) | Video decoding and export, GPU and preview graphics, packaging, tips, key binding location and more |
| [Toolbars](#toolbars) | Which effects appear on the Effects toolbar, and their order |
| [Services](Preferences-Services) | AI services for palettes, images, mapping and lyrics |

## Check Sequence

Each box turns off one group of [Check Sequence](Menus-Tools) warnings. Hover over a box for an explanation of when it is safe to disable.

| Setting | Meaning |
|---|---|
| **Disable checks on duplicate use of universe/id across controllers.** | Safe if you use unicast and don't use `#universe:startchannel` addressing |
| **Disable checks for non-contiguous channels on controller ports.** | Safe if all your controllers support virtual strings |
| **Disable checks for groups containing models from different previews.** | Groups that mix previews can make models show up in other views unexpectedly |
| **Disable checks for duplicate nodes in model groups.** | Duplicate nodes can make pixels light at unexpected times during effects |
| **Disable transition time checking.** | Transitions that overlap, or run past the end of the effect, can cause unexpected dimming |
| **Disable custom model size checking.** | Large, mostly empty custom models slow rendering |
| **Disable sketch image file checking.** | Sketch effect background images aren't needed for rendering |

> [!CAUTION]
> Turning checks off reduces clutter in the Check Sequence results, but can also hide the cause of problems such as the wrong pixels lighting up or slow rendering. Make sure you understand what a check does before disabling it on someone's advice.

## Random Effects

**Select Effects for Generate Random** lists every effect, with its icon, and a tick box. Only ticked effects are used when you right-click in the sequencer grid and choose **Create Random Effects**.

## Toolbars

The **Effects Toolbar** section chooses which effects appear on the always-visible Effects toolbar, and in what order. This is useful when the full toolbar no longer fits on a smaller screen.

| Control | What it does |
|---|---|
| Effect list | Each effect, with its icon. Untick **Visible** to hide it from the toolbar |
| **Move Up** / **Move Down** | Change the selected effect's position on the toolbar |
| **Reset to Defaults** | Show every effect again, in the default order |

> [!TIP]
> Right-click the Effects toolbar to jump straight to this page. To hide or show whole toolbars, use **View › Toolbars** (see [View](Menus-View)).

## In This Section

- [Backup](Preferences-Backup)
- [View](Preferences-View)
- [Effects Grid](Effects-Grid)
- [Sequences](Preferences-Sequences)
- [Output](Preferences-Output)
- [Colors](Preferences-Colors)
- [Other](Preferences-Other)
- [Services](Preferences-Services)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-ui-wx/preferences/OutputSettingsPanel.cpp, src-ui-wx/settings/XLightsConfigAdapter.cpp, src-ui-wx/preferences/xLightsPreferences.cpp, src-ui-wx/preferences/CheckSequenceSettingsPanel.cpp, src-ui-wx/preferences/RandomEffectsSettingsPanel.cpp, src-ui-wx/preferences/ToolbarsSettingsPanel.cpp); originally from manual chapters/chapter-five-menus/file/settings/README.md -->
