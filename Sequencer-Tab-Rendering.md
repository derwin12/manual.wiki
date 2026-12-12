# Rendering

[Sequencer Tab](Sequencer-Tab) › **Rendering**

Rendering turns the effects in a sequence into the colour of every light for every frame. The result is what you see in the previews and what is saved to the `.fseq` file that is played to your controllers.

### Render Buffer

Effects are drawn onto a render buffer. For each model, group or submodel xLights creates a rectangular grid to draw on. Its size depends on the model type and settings: a 16 strand by 40 pixel Mega Tree has a 16x40 render buffer.

![](images/manual/image-6.png)

The effect is drawn onto the buffer, and the buffer is then mapped onto the model's individual pixels or lights.

![](images/manual/render1.gif)
*Matrix render buffer*

![](images/manual/render.gif)
*Custom model render buffer*

How the buffer is laid out for an effect is chosen with **Render Style** in [Layer Settings](Layer-Settings#render-style).

DMX models normally have one buffer pixel per channel. The (experimental) [DMX Fountain, Cold Spark, Flame, CO2 Jet and Smoke Machine](DMX-Effect-Models) models also offer a **Per Head** render style: one pixel per head, so pixel effects such as Bars, Shimmer or Single Strand can drive the heads. A pixel's brightness sets the head's height (between the model's **Start Value** and **Max Value**, so pumps that differ can be evened out), its colour sets the lights, and any lit pixel opens the valve or arms the machine. See [Per Head render style](DMX-Effect-Models#per-head-render-style).

### Group Render Buffer

When an effect is placed on a model group, the group's **Default Layout Mode** decides how the models are arranged on one buffer. *Minimal Grid* draws a 2D grid over the models in the group and tries to give each pixel its own cell, up to the group's **Max Grid Size** (400 by default). *Per Model Default* renders a Default-style effect on each model separately instead. See [Model Groups](Model-Groups#default-layout-mode). In a group, the heads of a DMX Fountain, Cold Spark, Flame, CO2 Jet or Smoke Machine model always work the **Per Head** way, whatever the group's render style.

![](https://lh7-rt.googleusercontent.com/slidesz/AGV_vUczyTTS52yvM3s0r22roSTXII8KMXFtsIisgK6_JOQvKRAhHiX905wvuGvDP8yBO5Lum-UbjLGl9rzaET-bOR1fW4sGRMmO_x0cFR49xjeBamL-GypUP5QjdRH3qVWEzC578qELX3UeRoeT9cf04FIf8Hrtsg=s2048?key=1gBjmeJmolgwdkZH-qLraA)

### Model Rendering

<div data-full-width="true">

![](images/manual/xlights-renderingpptx.png)
*Credit: Keith Westley*

</div>

### When Rendering Happens

- **While you edit.** Changing an effect re-renders just the affected models and time range in the background, so the grid and previews update. Edits jump ahead of a running Render All.
- **Render All.** The toolbar button re-renders the whole sequence. See [Render All](Render-All).
- **Render Selected Region.** Select a range on the waveform, right-click and choose **Render Selected Region**.
- **Batch Render.** **Tools › Batch Render** renders many sequences in one go (see below).

Rendering can be cancelled with the **CANCEL_RENDER** key binding (Escape by default), and background rendering can be switched off and on with **TOGGLE_RENDER** (unbound by default). See [Keyboard Shortcuts](Keyboard-Shortcuts).

### Skipping Work

- Right-click an effect and choose **Disable Render** to leave it out of the render (**Enable Render** puts it back).
- Right-click a row heading and choose **Model › Disable Render** to leave a whole model or group out. **Enable Render On All Models** turns them all back on. Sequences with large models or groups set to render disabled render faster.
- The render cache (**Preferences › Sequences › Render Cache**: *Enabled*, *Locked Effects Only* (default) or *Disabled*) reuses earlier results for effects that have not changed. **Tools › Purge Render Cache** empties it.

### Speed and the GPU

The render engine spreads work across all CPU cores, renders several frames of a row at once where the effects allow it, and prepares renders off the user interface thread, so starting a render on a big sequence does not freeze the window.

Many effects, blurs, Roto-Zoom, transitions and layer blending can also run on the GPU: Metal on macOS, Vulkan on Windows and Linux. This is on by default and can be turned off with **Preferences › Other › GPU Rendering** (the option is hidden if no usable GPU is found). GPU output can differ from the CPU by tiny rounding amounts.

When memory use gets close to the limit at which the operating system would close xLights, the render engine renders fewer frames at once instead of running out of memory.

> [!NOTE]
> Some effects have been reworked to render faster and look better, and new effects now default to the new method: Fire, Pinwheel and Twinkle have a **New Render Method** / **Old Render Method** choice. Existing sequences are switched to the old method when opened, so they look the same. The Liquid effect is now frame-rate independent, and Sparkles are placed the same way however a frame is re-rendered (the pattern differs slightly from older versions at the same density). The Faces effect's automatic eye blink is now worked out frame by frame, so blink timing can differ slightly from renders made with older versions.

> [!NOTE]
> Text and Shape effects now draw text with DirectWrite on Windows and FreeType on Linux. If a Text effect uses a font that is not installed on the machine, the substitute font picked may differ from older versions. Install the font to get the same look everywhere.

> [!TIP]
> Video-heavy sequences render best when their media is in a format every platform decodes well. Use **Check Media...** in the Media Manager to find audio and video files that will not render in upcoming xLights versions, and re-wrap AVI videos as MOV or MP4. On Windows hardware video decoding is on by default.

### Batch Render

**Tools › Batch Render** opens a list of the sequences in the show folder.

| Control | What it does |
|---|---|
| **Filter** | *Recursive Search* (include subfolders) or *Only Show Directory* |
| **Folder** | Limit the list to one subfolder |
| **Force High Definition** | On by default. Renders at full definition even when xLights is set to the low-definition render |
| **Check for Missing/Relocated Files** | On by default, and remembered. Checks each sequence for missing or relocated referenced files as it renders and lists them in the progress window's **Issues** column. Untick it to skip the check, which can be slow on a show folder on a network drive or cloud storage |
| Right-click the list | **Select All**, **Select None**, **Select Highlighted**, **Deselect Highlighted**, **Select All In "*folder*"** (every sequence in the right-clicked sequence's folder), **Select From FPP Playlist** |

![Batch Render with the list right-click menu open](images/sequencer/batch-render-dialog.png)

Click **Ok** to start. A **Batch Render** window lists each sequence with its status (*Waiting*, *Rendering...*, *Rendered*, *Failed*) and time, the overall progress and an estimate of the time left. Its **Issues** column flags each sequence, as it renders, that uses a file that can't be found (*Missing: file*) or media found in a different place (*Relocated: old path -> new path*), so you can fix those sequences afterwards. **Stop** abandons the sequence being rendered (its `.fseq` is not saved), **Copy Results** copies the list (with the issues) to the clipboard, and **Close** closes the window when done. The total time is also written to the log.

![Batch Render progress window](images/menus/batch-render-progress.png)

<!-- SCREENSHOT: Batch Render progress window with the Issues column showing a Missing: entry for one sequence -->

**Bell on render completion or error** in **Preferences › Effects Grid** rings when a render or batch render finishes or fails.

### Rendering Without the Window

xLights can render from the command line with no window: `--headless -s <show folder> <sequence.xsq>` renders the sequences to `.fseq` and exits. Add `-q` (`--quiet`) to write the startup notices (show folder, files loaded) to the log instead of showing them in a dialog. On Windows, the **TestHeadlessRenderOptions** Lua script (**Tools › Run Scripts**) renders the sequences several times with different GPU and hardware-decode settings and recommends the fastest.

On the iPad, long-press the render button to see per-model render progress, with the status of each model being rendered.

### Troubleshooting a Render

If a render or a cancel does not finish, the log names the models still outstanding, the frame each one reached and what it is waiting on. Attach the log when you ask for help ([Tools › Package Log Files](Menus-Tools#package-log-files)).

These environment variables, set before starting xLights, write extra details to the console for diagnosing slow or memory-hungry renders:

| Variable | What it does |
|---|---|
| `XL_RENDER_PROFILE=1` | At the end of each render, lists the time spent per model and effect: render, blend, output and waiting on the GPU or on other rows |
| `XL_RENDER_MEM=1` | Reports what a render is spending memory on, and when the engine cuts back the frames it renders at once to save memory |
| `XL_NO_NATIVE_SHADER=1` | macOS and iPad: render the Shader effect through the older OpenGL path instead of natively on Metal |

> [!TIP]
> Scripts and AI assistants can render the sequence, check the render status and export frames, contact sheets, MP4 clips and animated GIFs through [Automation](Automation).

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-ui-wx/wxsmith/BatchRenderDialog.wxs, src-core/models/DMX/DmxEmitter.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/sequencer/Waveform.cpp, src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/sequencer/BatchRenderDialog.cpp, src-ui-wx/sequencer/BatchRenderProgressDialog.cpp, src-ui-wx/preferences/SequenceFileSettingsPanel.cpp, src-ui-wx/preferences/OtherSettingsPanel.cpp, src-ui-wx/xLightsMain.cpp, src-core/render/RenderEngine.cpp, src-core/effects/SPIRVShaderEffect.cpp, README.txt); originally from manual chapters/chapter-four-sequencer/rendering.md -->
