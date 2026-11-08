# Help

[Menus](Menus) › **Help**

## Help

| Item | What it does |
|---|---|
| **Tip of the Day** | Shows a tip, including tips about recently added features |
| **User Manual** | Opens the xLights manual in your web browser |
| **Zoom Room Help** | Joins the free xLights Zoom room for live help |
| **Key Bindings** | Lists the current keyboard shortcuts |
| **Content** (F1) | A short description of the tab you are on |
| **Forum** | Opens the xLights board on the Falcon Christmas forum |
| **Video Tutorials** | Opens the xLights video tutorials site |
| **Download** | Opens xlights.org to download the newest release |
| **Release Notes** | Shows the release notes (the changes in each version) |
| **Issue Tracker** | Opens the xLights issue tracker on GitHub |
| **Facebook** | Opens the official xLights support group on Facebook |
| **Donate** | Opens the xLights donation page |
| **Check for Updates** | Windows and Linux: checks for a newer version |
| **About** | Shows the version and license information |

<!-- SCREENSHOT: images/menus/help-menu.png — the Help menu opened from the menu bar on Windows, showing all items including Check for Updates -->

### Tip of the Day

Shows a tip about using xLights. Tips also appear when xLights starts; the **Tip Of The Day** setting on **Preferences › Other** chooses which level of tips is shown, or turns them **Off**. New tips are added for features in recent releases.

### User Manual

Opens the xLights manual ([manual.xlights.org](https://manual.xlights.org/)) in your web browser.

### Zoom Room Help

Opens your web browser with a link to the xLights Zoom meeting room. This is an online meeting room with audio and video where users meet for technical support, and where you can share your screen so others can help you. A microphone helps others talk you through the problem; you can also call in by phone for audio only. The room is open all the time, and there are regular scheduled sessions.

Room details and schedule: [xlightszoom.com](https://xlightszoom.com)

> [!NOTE]
> If you share your screen, set **Audio › Very Quiet**: your computer's volume control doesn't change the volume of the audio that is shared. See [Audio](Menus-Audio).

### Key Bindings

Lists the current keyboard shortcuts in a resizable, scrollable window, so the full list can be read on any screen size. To change them, use **File › Key bindings**. See [Keyboard Shortcuts](Keyboard-Shortcuts).

### Content

Shows a short description of the tab you are on (Layout or Sequencer). Press **F1** to open it.

### Forum

Opens the [xLights board on the Falcon Christmas forum](https://falconchristmas.com/forum/index.php?board=26.0). (The old nutcracker123.com forum is no longer used.)

### Video Tutorials

Opens [videos.xlights.org](https://videos.xlights.org), which has many how-to videos.

### Download

Opens [xlights.org](https://xlights.org) to download the newest release.

### Release Notes

Shows the xLights release notes. On Windows and Linux the notes that came with your copy open in your text editor; on macOS the notes for your version open in your web browser.

### Issue Tracker

Opens the [xLights issue tracker](https://github.com/xLightsSequencer/xLights/issues) on GitHub, where you can report bugs and request features.

### Facebook

Opens the official [xLights support group](https://www.facebook.com/groups/628061113896314/) on Facebook.

### Donate

Opens the xLights PayPal donation page.

### Check for Updates

**Windows and Linux.** Checks whether a newer version of xLights is available; xLights also checks automatically when it starts. When there is a newer release, xLights can download the installer from GitHub and run it for you, instead of just opening the download page.

If xLights was installed from the Microsoft Store or App Installer, Windows keeps it up to date and this item just tells you so. The item isn't on the macOS Help menu.

### About

Shows the xLights version, the wxWidgets and compiler versions it was built with, the copyright and license, and (for App Store copies) a link to the End User License Agreement.

## Command Palette

The Command Palette is a searchable launcher for almost every menu command and effect. Press **Ctrl+Shift+K** (**Cmd+Shift+K** on macOS) and start typing; the list narrows as you type, and Enter runs the selected command or drops the selected effect. See [Command Palette](Command-Palette).

## Crash Reports

When xLights crashes, a crash report can be sent to the xLights team. Reports include the log, your configuration, a backtrace taken at the moment of the crash (on macOS every thread's backtrace), the exception type and message, a trace of the last few hundred actions and playback events, and a `machine_config.txt` describing the computer (CPU model and core counts, displays and scaling, graphics adapters and the OpenGL/Vulkan device). This means a report shows what xLights was doing without debug logging being turned on.

Each show folder has a random id, stored in `xlights_rgbeffects.xml` the first time the show is opened, so that a show which sends many crash reports is counted once. It identifies only the show - not the computer, the user or the location. If you have entered an email address (asked for when xLights first starts), it is included so the developers can contact you about the crash.

To send the same information for a problem that isn't a crash, use [Tools › Package Log Files](Menus-Tools#package-log-files).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/AboutDialog.cpp, src-ui-wx/app-shell/EmailDialog.cpp, src-ui-wx/CommandPaletteDialog.cpp); originally from manual chapters/chapter-five-menus/help.md -->
