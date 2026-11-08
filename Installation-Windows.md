# Windows

[Installation](Installation) › **Windows**

xLights for Windows is a 64-bit (x64) program. The installer and the programs it installs are Authenticode signed, so Windows SmartScreen and antivirus programs should recognise them as coming from a known publisher.

## Downloading xLights

Download the latest installer from [https://xlights.org/releases/](https://xlights.org/releases/), or from the [GitHub releases page](https://github.com/xLightsSequencer/xLights/releases). The Windows installer is the file named `xLights64_<year>_<release>.exe`, for example `xLights64_2026_19.exe`.

## Installing xLights <a href="#installing" id="installing"></a>

1. Double-click the downloaded `.exe` file.
2. Choose the destination folder. The default is `C:\Program Files\xLights`; to upgrade, keep the folder you used before.
3. Choose whether to create a desktop icon, then click **Install**.
4. The installer also installs the Microsoft Visual C++ Redistributable that xLights needs.
5. Click **Finish**. Leave **Launch application** ticked to start xLights straight away.

![](images/manual/image-934.png)

Besides xLights itself, the program folder holds the command-line helpers `xlDo.exe` and `fseq_convert.exe`, the pronunciation dictionaries used for lip sync, and the effect and controller definition files.

The first time xLights starts, it offers to create a show folder at `Documents\xLights`. See [Defining a Show Directory](Defining-a-Show-Directory#the-first-time-you-start-xlights).

### Winget

xLights is also available from the winget package manager. In a terminal, run:

```
winget install --id xLightsSequencer.xLights
```

Later, `winget upgrade --id xLightsSequencer.xLights` installs a newer release.

### Windows on ARM

There is no native ARM build; xLights runs under the x64 emulation in Windows on ARM. To work correctly, an OpenGL on DirectX 12 driver needs to be installed: [OpenCL, OpenGL, and Vulkan Compatibility Pack](https://apps.microsoft.com/detail/9nqpsl29bfff?hl=en-us\&gl=US\&ocid=pdpshare) in the Microsoft Store.

## Graphics

Keep your graphics driver up to date; xLights uses the graphics card for its previews, many effects and video decoding.

- **Preview graphics** ([Preferences › Other](Preferences-Other#preview-graphics)) is **Auto** by default: OpenGL, switching to Vulkan when OpenGL can't be hardware accelerated, such as on a machine with only the generic Microsoft display driver or over Remote Desktop.
- **GPU Rendering** renders many effects with Vulkan when a usable GPU is found.
- **Hardware Video Decoding** uses the DirectX 11 decoder by default; see [Hardware Video Decoding](Preferences-Other#hardware-video-decoding).

> [!TIP]
> To find the fastest GPU and video decode settings for your computer, run the **TestHeadlessRenderOptions** script from **Tools › Run Scripts**. See [Lua Scripting](Lua-Scripting#available-scripts).

The graphics adapters, OpenGL renderer and Vulkan device are recorded in the xLights log and in crash reports, which helps when asking for help with display problems.

## Installing Queen Mary Vamp Plugins

The Queen Mary Vamp plugins add extra audio analysis (beats, bars, onsets and more) when you create timing tracks. They are optional and not included in the installer.

When the plugins are missing, the **New Timing** dialog lists **Download Queen Mary Vamp plugins for audio analysis**; picking it downloads the Vamp Plugin Pack installer. Run it, then close and reopen xLights. You can also get the pack from [https://www.vamp-plugins.org/pack.html](https://www.vamp-plugins.org/pack.html).

![](images/manual/image-58.png)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (README.txt, build_scripts/msw/xLights_4_64bit_VS.iss, .github/workflows/Ubuntu_Window_Release.yml, src-ui-wx/shared/utils/wxUtilities.cpp, src-ui-wx/sequencer/RowHeading.cpp); originally from manual chapters/chapter-three-installation/windows.md -->
