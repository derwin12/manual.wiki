# Tools

[Menus](Menus) › **Tools**

## Tools

The Tools menu holds the utilities that work on your hardware, your show folder or the open sequence as a whole: testing lights, checking and packaging sequences, uploading to controllers, exporting reports, and a set of generators.

![Tools menu](images/menus/tools-menu.png)

| Item | What it does |
|---|---|
| **Test** | Sends test patterns to your lights. See [Test](Tools-Test) |
| **Check Sequence** | Checks the setup, layout and open sequence for problems and shows a report |
| **Cleanup File Locations** | Moves the files the layout and sequence use into the show folder |
| **Package Sequence** | Zips the open sequence with everything needed to open it on another computer |
| **Download Sequences/Lyrics** | Browses sequence vendors and their songs |
| **Batch Render** | Renders many sequences in one go |
| **FPP Connect** | Uploads sequences, media and configuration to Falcon Player. See [FPP Connect](FPP-Connect) |
| **Bulk Controller Upload** | Uploads the configuration to several controllers at once |
| **HinksPix Export** | Writes sequences and schedules for HinksPix controllers |
| **Run Scripts** | Runs Lua automation scripts. See [Lua Scripting](Lua-Scripting) and [Automation](Automation) |
| **Export Models** | Writes a spreadsheet of your models |
| **Export Effects** | Writes a CSV of the effects in the open sequence |
| **Export Controller Connections** | Writes a spreadsheet of what is plugged into each controller port |
| **View Log** | Opens the xLights log file |
| **Package Log Files** | Zips the logs and configuration for a problem report |
| **Purge Download Cache** | Clears the cached vendor and sequence lists |
| **Purge Render Cache** | Clears the render cache |
| **Generate 2D Path** | Draws X/Y value curve paths |
| **Generate Custom Model** | Builds a custom model from a video, a camera scan or a webcam. See [Generate Custom Model](Generate-Custom-Model) |
| **Remap Custom Model** | Copies faces, states and submodels onto a rewired copy of a custom model |
| **Generate AI Image** | Creates an image with an AI service |
| **Generate Lyrics From Data** | Builds a lyric (phoneme) timing track from singing-face channel data |
| **Generate Moving Head Effects** | Adds moving head effects driven by bars and sections timing tracks |
| **Convert** | Converts sequence data between formats. See [Convert](Tools-Convert) |
| **Prepare Audio** | Builds an audio file from a Reaper or xAudio edit list |
| **User Lyric Dictionary** | Adds your own words to the lyric phoneme dictionary |
| **Search for Show Folders** | Finds show folders you have used before |
| **End Automation Edit Sessions** | Stops the scripts and AI assistants you allowed to edit the open sequence or layout. Greyed out while none is allowed. See [Automation](Automation#edit-sessions) |

The most used tools are also on the **Tools Toolbar** (**Test**, **Check Sequence**, **Package Sequence**, **Batch Render**, **FPP Connect**, **Bulk Controller Upload** and **View Log**), which you can show or hide from [View › Toolbars](Menus-View#toolbars).

> [!NOTE]
> The companion programs xSchedule, xCapture and xScanner are no longer launched from this menu. Since 2026.05 they live in their own repositories and are installed separately. On macOS, a second copy of xLights (for example for mapping between two sequences) is opened with **File › Open New xLights Instance**; see [File](Menus-File).

### Test

Sends test patterns (chases, alternates, twinkles, color cycles, port cycles) to a single channel, a model, a group, a controller port or everything. See [Test](Tools-Test).

### Check Sequence

Check Sequence runs a series of checks against the current setup, layout and open sequence: controller and network settings, channel overlaps, model problems, missing files (images, videos, shaders, face images), effect settings that will render badly, and system issues such as file locations and performance. It writes the results as an HTML report and opens it in your web browser.

The report is grouped into sections - **Network Configuration**, **Preference Settings**, **Controller Checks**, **Model Checks**, **Sequence Issues** and **System Checks** - with a table of contents showing the number of errors and warnings in each. You can:

- jump straight to a section from the table of contents;
- step through the problems with the **Previous issue** / **Next issue** buttons (or press **N** and **Shift+N**);
- show or hide each section, or use **Expand All** / **Collapse All**.

> [!WARNING]
> **Errors** mean something is wrong with your setup, layout or sequence and the show will not run correctly. Fix them before running the sequence from your controllers.
>
> **Warnings** mean something is unusual but the show will still run. Check that each warning is intended, or fix its cause, before running the show.

A few of the checks that are easy to miss:

| Check | Reported as |
|---|---|
| A single line, arch or other two-point model drawn "backwards", with the green start handle to the right of (or above) the blue end handle | Warning: effects render best with the green square on the left, or on the bottom |
| A DMX model with a shutter channel whose **Shutter On Value** is 0, so the shutter is never held open and Auto Shutter can't work | Warning |
| A DMX Fountain, Cold Spark, Flame, CO2 Jet or Smoke Machine whose rendered output breaks one of its hardware limits (see below) | Warning |
| A DMX Servo or Servo 3D whose rendered output sends a pneumatic cylinder back mid-stroke, asks a servo to move faster than its **Travel Time (ms)**, moves more cylinders at once than an air supply's **Air Max**, or leaves a cylinder extended at the end. Render the sequence first. See [Check Sequence servo warnings](DMX-Model#check-sequence-servo-warnings) | Warning, in **Sequence Issues** |
| A double-acting (**Pneumatic Double**) servo with no **Retract Channel**, or one past the model's last channel | Error, in **Model Checks** |
| Two models on the same pixel of one LOR unit ID, or a model running past the last unit ID, on an FPP serial port using **LOR Enhanced** (see [LOR Enhanced on FPP](Coming-from-LOR#lor-enhanced-on-fpp)) | Error |

#### Fountain, Cold Spark, Flame, CO2 and Smoke hardware limits

Check Sequence reads the rendered output of every [DMX Fountain, Cold Spark, Flame, CO2 Jet and Smoke Machine](DMX-Effect-Models) model (experimental) and checks it against limits set on each model, in **Sequence Issues**. Each warning names the model and heads, the number of times and the first time it happens. Render the sequence first: without rendered output these checks are skipped and the report says so.

| Model | Warns when | Limit setting on the model |
|---|---|---|
| Fountain | A valve is switched too fast, or (with no valve channel) a pump is restarted too soon after it stopped | **Min Valve Cycle (ms)** / **Min Pump Restart (s)** |
| Cold Spark | Sparks are fired while the arm channel is outside its window (disarmed), or before the machine has warmed up after arming; a trigger too short for the machine to respond to; firing too long without a break; or a head firing again too soon after its last shot | **Arm Window Min/Max**, **Warm-Up Time (s)**, **Min Trigger (ms)**, **Max Fire (s)**, **Min Time Between Shots (s)** |
| Flame | Fire while the safety channel is outside its window, fire from a model with no safety channel, a single burn too long, burning too much of any minute, or every head burning at once for too long | **Safety Window Min/Max**, **Require Safety**, **Max Burn (s)**, **Max Duty (%)**, **Max Burn, All Heads (s)** |
| CO2 Jet | A valve opens again too soon, or a single blast is too long | **Min Valve Cycle (ms)**, **Max Blast (s)** |
| Smoke Machine | A machine runs too long without a break | **Max Run (s)** |

Setting a limit to 0 turns that check off. See [Check Sequence limits](DMX-Effect-Models#check-sequence-limits).

Check Sequence also warns about every Flame, Cold Spark or CO2 Jet model that has **Allow Pixel Effects To Fire** on (any lit pixel from an effect on the model or a group it is in fires it), and about an arm or safety channel set to **Follows Fire** on a model that pixel effects can't fire. See [Fire machines and pixel effects](DMX-Effect-Models#fire-machines-and-pixel-effects).

Some checks can be turned off on the **Check Sequence** page of [Preferences](File-Preferences) (for example duplicate universes across controllers, non-contiguous channels on a port, custom model size, transition times). Only turn a check off if you understand what it reports.

To check many sequences at once, run the **BatchCheckSequence** script from **Tools › Run Scripts**; it opens a report for each sequence you pick. See [Lua Scripting](Lua-Scripting).

![Check Sequence report in a browser](images/menus/check-sequence-report.png)

### Cleanup File Locations

Moves all the files used by the layout and the open sequence (audio, videos, pictures, shaders, DMX gobo images and so on) into the show folder and updates the references to point at them. This is useful before backing up or packaging, so nothing is left behind elsewhere on your computer.

A sequence must be open. You hear a bell when it finishes.

### Package Sequence

Packages the open sequence into a `.xsqz` file (a zip) with the layout and everything needed to open and re-render it on another computer: audio, images, videos, shaders, fonts used by Text and Shape effects, meshes, Glediator files, and face and state images. Files inside the show folder keep their relative paths; files from elsewhere are placed in typed folders (`Images/`, `Videos/`, `Shaders/`, `Glediators/`, `Meshes/`, `Faces/`) in the package. If you plan to share a sequence, this is the best way to make sure the other person gets everything.

- If the sequence has unsaved changes you are warned that they won't be packaged (save first).
- If the sequence uses [Effect Symbols](Changing-An-Effect#effect-symbols) you are asked whether to convert them to regular effects in the packaged copy, for people on older versions. Your own sequence is not changed.
- **Exclude Videos** and **Exclude Audio** in the **Packaging Sequences** section of **Preferences › Other** leave those files out of the package.

### Download Sequences/Lyrics

Opens a browser of sequence vendors and their songs. Pick a vendor or song to see its website, Facebook page, music link and video, use **Search** to find a song, and click **Download** to fetch it into the `Downloads` folder of your show folder. The vendor and music lists come from GitHub and are cached; use **Purge Download Cache** to refresh them.

### Batch Render

Batch Render re-renders many sequences in one go. Use it after a layout change so all your `.fseq` files are brought up to date.

| Setting | Meaning |
|---|---|
| **Filter** | **Recursive Search** looks in the show folder and its subfolders (backup folders are skipped); **Only Show Directory** looks only in the show folder itself |
| **Folder** | With Recursive Search, limits the search to one subfolder |
| Sequence list | Tick the sequences to render. Columns show the **Sequence** and its **Last Render Date**; click a heading to sort |
| **Force High Definition** | Renders at full definition even if low-definition rendering is turned on |
| **Check for Missing/Relocated Files** | On by default, and remembered. Checks each sequence for missing or relocated referenced files as it renders and lists them in the **Issues** column of the progress window. Untick it to skip the check, which can be slow on a show folder on a network drive or cloud storage |

Right-click the list for **Select All**, **Select None**, **Select Highlighted**, **Deselect Highlighted**, **Select All In "*folder*"** (ticks every sequence in the same folder as the one you right-clicked; **Select All In Root Folder** for the show folder itself) and **Select From FPP Playlist**, which asks for an FPP device and one of its playlists and ticks the sequences in that playlist.

Click **Ok** to start. A **Batch Render** window lists each sequence with its status (**Waiting**, **Rendering...**, **Rendered** with the time taken, or **Failed** with the reason), the overall progress, elapsed time and time left. The **Issues** column lists problems found as each sequence is opened: a file it uses that can't be found (**Missing:** *file*) or a file found somewhere other than where the sequence says (**Relocated:** *old path* -> *new path*). Rows with issues are shown in the warning colour while they render. **Stop** abandons the sequence being rendered (its fseq isn't saved) and skips the rest; **Copy Results** copies the list, including the issues, to the clipboard. The main window stays usable during the batch; choosing Batch Render again brings the window back.

> [!TIP]
> Tick **Bell on render completion or error** in **Preferences › Effects Grid** to hear a bell when the batch finishes or a render fails. The log also records how long the batch took and whether it finished or was cancelled.

![Batch Render with the list right-click menu open](images/sequencer/batch-render-dialog.png)

![Batch Render progress window](images/menus/batch-render-progress.png)

<!-- SCREENSHOT: Batch Render progress window with the Issues column filled in for a sequence with a missing file -->

### FPP Connect

Uploads sequences (with their audio), models and controller configuration to one or more Falcon Player (FPP) instances. See [FPP Connect](FPP-Connect).

### Bulk Controller Upload

Uploads the input (universe) and output (string port) configuration to several controllers at once. Tick the controllers and click **Upload**; progress is written to the log pane at the bottom.

- The **Select All** box selects or clears every controller shown, and **Filter** narrows the list by name, IP address or description.
- Right-click the list for **Check Selected** / **Uncheck Selected** (for highlighted rows), **Select All**, **Select None**, **Invert Selection**, **Select Active**, **Select Auto Config**, **Deselect Inactive** and **Select with Proxy** (the controllers behind a given proxy).

### HinksPix Export

Writes the files a HinksPix controller needs to play in standalone mode. Choose the controllers (**Master** or **Remote**), the sequences for each **PlayList**, and the **Schedule** (playlist, start and end times), then **Export to SD Card** (use **Refresh USB Drives** to find the card) or **Upload to Controller**. Untick **Enabled** on a schedule line to leave it out. If no schedule line with a playlist is ticked, xLights reports an error, because the controller would have nothing to play.

### Run Scripts

Opens the script runner, which lists the Lua scripts in your show folder's `scripts` folder and those that come with xLights. See [Lua Scripting](Lua-Scripting).

### Export Models

Writes a spreadsheet (`.xlsx`) with a row for each model and its key settings (type, start channel, controller and port, node and channel counts and so on). Further sheets (**Groups**, **Controllers** and **Totals**) list the groups, the controllers and the overall channel and pixel counts. Open it in Microsoft Excel, [LibreOffice](https://www.libreoffice.org/) or similar.

### Export Effects

Writes a CSV file with a row for each effect in the open sequence and its main attributes, followed by summary rows showing how many times each effect type is used and its total duration.

### Export Controller Connections

Writes a spreadsheet (`.xlsx`) of the models connected to each port of each controller - a prop "hookup" list to take outside while wiring.

After you choose the file, you pick the **Fields to Include** (**Port Start Channel**, **Port Universe Start Channel**, **Port Channel Count**, **Port Pixel Count**, **Port Current**, **Model Description**, **Model Start Channel**, **Model Universe Start Channel**, **Model Channel Count**, **Model Pixel Count**, **Model Current** and **Model NULL Pixels**). With **Model NULL Pixels** ticked, a model's start and end null pixels get their own cells ("NULL Pixels:*n*") before and after the model, and the column headings read **Connection 1**, **Connection 2**... instead of **Model 1**, **Model 2**...; serial ports never show null pixels.

### View Log

Opens the xLights log in your default text editor. Scroll to the bottom for the newest messages. The log is useful when troubleshooting and when asking for help.

### Package Log Files

Collects your configuration (`xlights_networks.xml`, `xlights_rgbeffects.xml`), the open sequence if there is one, and the log files into a zip (by default `xLightsProblem.zip` in the show folder) that you can send to the xLights team. Open the sequence that has the problem first. You can change the file name and location before saving.

The contents are similar to what is sent automatically when xLights crashes. Crash reports also include a trace of the last few hundred actions, a backtrace taken at the moment of the fault, and a `machine_config.txt` describing the CPU, displays and graphics adapters, so problems can be reproduced without debug logging turned on.

### Purge Download Cache

To speed things up, xLights caches downloaded lists (the vendor model list, the sequence/music list) for a few days. **Purge Download Cache** deletes them so the newest versions are downloaded next time. Use it when you know a list has been updated but xLights still shows the old one.

### Purge Render Cache

The render cache stores rendered effect data to make re-rendering faster. **Purge Render Cache** deletes it, so every effect is rendered from scratch next time.

### Generate 2D Path

The **2D Path Generator** draws a path and saves it as a pair of X and Y value curve files, which you can then load into effect settings (for example a Shape or Pictures effect's position).

Drag the end points to move them and double-click to add a segment. **Flip X**, **Flip Y** and **Rotate** change the whole path. You can load an image to trace over, **Load** a path you saved earlier, and **Generate** saves the two value curve files.

![Value curve files](images/manual/image-1100.png)

### Generate Custom Model

Builds a custom model from a video of the prop running a test pattern, from an automatic camera scan, or with a webcam. See [Generate Custom Model](Generate-Custom-Model).

### Remap Custom Model

Takes a custom model that has useful faces, states and submodels and copies them onto a model with a different wiring order. Choose the xmodel file with the faces/states/submodels and the xmodel file with the correct wiring, then **Generate xModel**. The two models must be the same size with pixels in the same positions.

### Generate AI Image

Creates an image from a text prompt using an AI service that supports images (set up on **Preferences › Services**; if more than one is enabled you choose which to use). Enter the prompt, set the service's options, click **Generate**, then **Crop** or **Resize** the result and **Save Image**. See [Preferences › Services](Preferences-Services).

### Generate Lyrics From Data

Builds a lyric phoneme timing track from channel data, typically an old LOR sequence with 7 or 8 channel singing faces that you have imported as a data layer. Enter the **First Channel (absolute)**, the node offsets for each mouth (**Mouth - AI**, **Mouth - E**, **Mouth - etc**, **Mouth - FV**, **Mouth - L**, **Mouth - MBP**, **Mouth - O**, **Mouth - U**, **Mouth - WQ**, **Mouth - rest**) and a **Timing Name**. **Save Mapping** and **Load Mapping** keep the setup for next time. If several phonemes light the same nodes only the first is used.

> [!WARNING]
> The sequence must be rendered for this tool to work correctly.

<https://www.youtube.com/watch?v=iYFGEfJiCB4>

### Generate Moving Head Effects

Adds sparse white [Moving Head](Effect-MovingHead) effects to your moving head models, driven by two timing tracks: sweeps when a section changes, ping-pong flashes on the chorus beats, flash bursts in peak sections, an outro, and dark moves into position before each beam. Existing effects on the selected heads are removed. A sequence must be open and the heads must be in the sequence (Master View). The whole change is one Undo step.

| Setting | Meaning |
|---|---|
| **Bars timing track** | One mark per bar, for example from the QM Bar and Beat Tracker (Bars output). Beats are assumed to be 4 per bar |
| **Sections timing track** | Optional section boundaries with labels, for example from the QM Segmenter. Without it every bar is treated as a verse bar |
| **Move-into-position time (ms)** | Dark time before each beam for the head to reach its position (0-5000, default 1000). If the gap is shorter, the end of the previous beam is trimmed, never below 40% of its length |
| **Size the move time from each head's tilt slew limit** | Uses the model's tilt motor degrees-per-second instead; heads with no limit use the time above |
| **Chorus flash pattern** | **Alternate odd / even heads** or **Left half, then right half** |
| **Peak burst every N bars** | In Peak sections, the all-heads burst plays on the bar after the section starts and then every N bars |
| **Chorus flash rhythm** | **Every beat (busy)**, **Every 2 beats** or **Every bar (sparse)** |
| Section labels | One row per label in the sections track: tick **Chorus** for the chorus sections and **Peak** for the ones that get a flash burst. Labels containing "chorus" or "hook" are ticked as Chorus for you |
| Moving head models | The heads to use, listed left to right by layout position |

> [!TIP]
> Create the timing tracks first with the audio analysis (Vamp) plugins. The QM Segmenter only groups similar-sounding sections (1, 2, 3...), so listen to the song and tick Chorus on the label that repeats as the chorus. Lowering its number of segment types (for example 4-5) gives fewer labels to choose from. If the bars track is very short per bar you are warned that it may be a beats track.

![Generate Moving Head Effects dialog](images/menus/generate-moving-head-effects.png)

### Convert

Converts channel data between sequencer formats, or to the `.fseq` format used by Falcon Player. See [Convert](Tools-Convert).

> [!WARNING]
> This is not for bringing sequences into xLights as effects. Use [Import › Import Effects](Menus-Import), or add the file as a data layer in Sequence Settings.

### Prepare Audio

Loads an audio "cut list" and builds a new audio file from it, to remove sections of a song or join several songs. Reaper project files (`.rpp`) and xAudio files (`.xaudio`) are supported.

### User Lyric Dictionary

Opens **Edit User Lyric Dictionary**, where you add your own words and their phoneme breakdowns to the user dictionary in the show folder. It is used together with the standard and extended dictionaries when lyrics are broken into phonemes. Use **Add Word**, **Edit Word** and **Delete Row**; **Copy From** fills in the phonemes of a similar existing word to start from. See [Adding Word to User Dictionary](Adding-Word-to-User-Dictionary).

### Search for Show Folders

Reads the xLights log files to find the show folders you have opened before and how many times each was opened. Select one and click **Change Temporary** (for this session) or **Change Permanently**, or **Open in Explorer** to look at it. Useful if you have lost track of where your show is.

> [!NOTE]
> **Crash xLights** and **Log Render State** appear at the bottom of the diagnostic group only when the `EnableCrash` special option is set. They are for developers.

## In This Section

- [Test](Tools-Test)
- [Convert](Tools-Convert)
- [Generate Custom Model](Generate-Custom-Model)
- [FPP Connect](FPP-Connect)
- [Lua Scripting](Lua-Scripting)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/models/DMX/DmxEmitter.cpp, src-ui-wx/modelproperties/adapters/DmxColdSparkPropertyAdapter.cpp, src-ui-wx/modelproperties/adapters/DmxFlamePropertyAdapter.cpp, src-ui-wx/wxsmith/BatchRenderDialog.wxs, src-core/models/DMX/DmxFountain.cpp, src-core/models/DMX/DmxColdSpark.cpp, src-core/models/DMX/DmxFlame.cpp, src-core/models/DMX/DmxCO2.cpp, src-core/models/DMX/DmxSmoke.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/BatchRenderDialog.cpp, src-ui-wx/sequencer/BatchRenderProgressDialog.cpp, src-ui-wx/sequencer/MovingHeadSongDialog.cpp, src-core/diagnostics/CheckSequenceReport.cpp, src-ui-wx/setup/MultiControllerUploadDialog.cpp, src-ui-wx/diagnostics/ShowFolderSearchDialog.cpp, src-ui-wx/import_export/VendorMusicDialog.cpp, src-ui-wx/preferences/CheckSequenceSettingsPanel.cpp, src-core/diagnostics/SequenceChecker.cpp, src-core/models/DMX/DmxModel.cpp, src-core/controllers/ControllerUploadData.cpp, src-ui-wx/import_export/ExportSettings.cpp, src-core/models/DMX/ServoMotion.cpp, src-core/models/DMX/DmxServo.cpp); originally from manual chapters/chapter-five-menus/tools/README.md -->
