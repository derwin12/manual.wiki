# Other

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Other**

The **Other** page holds the settings that don't belong on the other pages: video decoding and export, GPU and preview graphics, packaging, Tip of the Day, controller upload, model renaming, key bindings, and a few others.

Some settings only appear on some platforms or computers; they are marked below.

| Setting | Meaning |
|---|---|
| **Hardware Video Decoding** | Use the graphics card to decode video files (see below) |
| **Shaders on Background Threads** | *Windows only.* Compile and render Shader effects on background threads, which can speed up rendering of shaders |
| **GPU Rendering** | Render some effects, blur, rotozoom, transitions and layer blending on the graphics card: Metal on macOS, Vulkan on Windows and Linux. On by default; hidden if no usable GPU is found |
| **Preview graphics (restart required):** | *Windows and Linux.* **Auto**, **OpenGL** or **Vulkan** (see below) |
| **Video Export Settings** | Codec and bitrate for exported videos (see below) |
| **Packaging Sequences** | **Exclude Videos** and **Exclude Audio** (see below) |
| **Prompt issues during batch render** | Stop and show problems (such as missing models or missing effect files) during a batch render. When off, problems are skipped so the batch can run unattended. On by default |
| **Purge download cache at startup** | Clear xLights' download cache (vendor model lists and other downloaded files) each time xLights starts, so they are always fetched fresh. Worth turning on if you have a fast internet connection. **Tools › Purge Download Cache** does the same on demand |
| **Ignore vendor model recommendations** | *Windows only.* When you import a model file, don't check the vendor download list for a matching vendor model to recommend |
| **Tip Of The Day** | **Minimum Tip Level** and **Recycle tips once all seen** (see below) |
| **Link controller upload:** | **None** or **Inputs and Outputs**. With **Inputs and Outputs**, the controller **Upload Output** button uploads both inputs and outputs and the separate **Upload Input** button is hidden |
| **Model renaming alias behavior:** | When you rename a model: **Always Prompt** (ask whether to keep the old name as an alias), **Always Yes** or **Always No**. An alias lets sequences made against the old name still map to the model |
| **Use keybindings from:** | **Show Folder** (default) or **AppData-shared** (see below) |
| **eMail Address:** | An optional contact address included with crash reports, so the developers can get back to you |
| **Controller ping interval in seconds (0=Off):** | How often xLights pings the controllers listed on the Layout tab's Controllers page to show whether they are online. 0 turns pinging off |
| **Moving Head Adv - Position Zones** | **Enable Position Zones** and **Show Zone Indicator in Preview** for DMX Moving Head Adv models (see [Position Zones](DMX-Moving-Head-Advance#position-zones)) |
| **Use custom color picker** | Use xLights' own colour picker instead of the operating system's (see below) |
| **Live collaboration (beta)** | Host or join live sessions where several people edit one sequence at once (see below). Off by default |
| **Double-click on layout opens:** | What double-clicking a model in the Layout preview does: **Faces/States/Submodels** (open the submodel editor) or **Unassigned** (nothing) |

## Hardware Video Decoding

Lets xLights use the graphics card to decode video files for the Video effect. If videos don't display properly, try turning it off.

On Windows a drop-down chooses the decoder:

| Choice | Meaning |
|---|---|
| **DirectX11** | Windows' own DirectX 11 media decoder |
| **FFmpeg Auto** | Let FFmpeg choose the hardware decoder |
| **FFmpeg CUDA** | NVIDIA graphics cards |
| **FFmpeg QSV** | Intel Quick Sync |
| **FFmpeg Vulkan** | Vulkan decoding (not recommended) |
| **FFmpeg AMF** | AMD graphics cards |
| **FFmpeg DirectX11** | DirectX 11 through FFmpeg |

On Linux the checkbox alone controls hardware decoding (xLights tries VAAPI, then VDPAU). On macOS there is only the checkbox.

## Preview Graphics

*Windows and Linux.* Chooses how the model previews, sequencer grid, waveform and colour controls are drawn. Restart xLights after changing it.

| Choice | Meaning |
|---|---|
| **Auto** | OpenGL, switching to Vulkan only when OpenGL can't be hardware accelerated (for example with no vendor display driver, over Remote Desktop, or in a virtual machine) |
| **OpenGL** | Always OpenGL |
| **Vulkan** | The experimental Vulkan renderer. Falls back to OpenGL automatically if Vulkan can't start |

## Video Export Settings

Used by **File › Export House Preview Video** (see [File](Menus-File#export-house-preview-video)).

| Setting | Meaning |
|---|---|
| **Video Codec:** | **Auto**, **H.264** (default), **H.265** or **MPEG-4**. MPEG-4 is an older standard that produces large files |
| **Bitrate(KB/s,0=Auto):** | Video bitrate. 0 lets xLights choose |

On Linux, xLights encodes H.264 and H.265 on the graphics card through VAAPI when a suitable device is present, and falls back to software encoding automatically.

## Packaging Sequences

Options for **Tools › Package Sequence** (see [Tools](Menus-Tools)):

| Setting | Meaning |
|---|---|
| **Exclude Videos** | Leave video files out of the package, which can make it much smaller |
| **Exclude Audio** | Leave the audio file out of the package. Sharing music files with other people is usually not legal; the person receiving the package points the sequence at their own copy of the song |

> [!WARNING]
> If you exclude the audio, tell the people you send the package to where to get the song. The best way is to fill in the song, artist, album and music URL on the **Meta Data** tab of [Sequence Settings](Sequence-Settings).

## Tip of the Day

**Minimum Tip Level** chooses which tips appear at startup: **Off**, **Beginner** (default), **Intermediate**, **Advanced** or **Expert**. Tips below the chosen level aren't shown; **Off** turns Tip of the Day off. Tick **Recycle tips once all seen** to start again from the beginning once you have seen every tip. You can also open tips from **Help › Tip of the Day**.

## Use keybindings from

xLights keeps a copy of your key bindings (`xlights_keybindings.xml`) both in the show folder and in your user settings folder, and keeps the two in step whenever you save, back up or restore. This setting chooses which copy is used when they differ:

| Choice | Meaning |
|---|---|
| **Show Folder** | Each show folder can have its own key bindings (the default) |
| **AppData-shared** | The copy in your user settings is used, so the same key bindings apply in every show folder |

## Use custom color picker

An experimental colour picker built into xLights, used instead of the operating system's colour dialog. It has an HSV colour disc, a brightness slider, swatches of the CSS named colours, recently used colours, and a hex entry box.

## Live collaboration (beta)

Turns on live collaboration: the **File › Collaborate** menu, for hosting or joining a session in which several people edit one sequence, the layout and controllers at the same time. It is a beta and off by default. See [Live Collaboration](Live-Collaboration).

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/preferences/OtherSettingsPanel.cpp, src-ui-wx/app-shell/Collaboration.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/layout/ControllerListPanel.cpp, src-core/models/Model.cpp, README.txt); originally from manual chapters/chapter-five-menus/file/settings/other.md -->
