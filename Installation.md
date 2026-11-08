# Installation

xLights is free and runs on Windows, macOS and Linux. Download it from [https://xlights.org/releases/](https://xlights.org/releases/), or from the [GitHub releases page](https://github.com/xLightsSequencer/xLights/releases), where every release is published.

## In This Section

- [Upgrade](Installation-Upgrade): back up and update an existing installation
- [Windows](Installation-Windows)
- [MacOS](Installation-MacOS)
- [Linux](Installation-Linux)

## System Requirements

| Platform | Requirement | How it is distributed |
|---|---|---|
| **Windows** | 64-bit (x64) Windows. Windows on ARM runs the x64 version under emulation | Installer `xLights64_<year>_<release>.exe` (Authenticode signed), or `winget` |
| **macOS** | macOS 12.0 (Monterey) or later, on Apple Silicon or Intel Macs | Mac App Store |
| **Linux** | x86_64. Built on Ubuntu 24.04; similar or newer distributions work best | AppImage `xLights-<year>.<release>-x86_64.AppImage`, or a `.snap` file |

A graphics card with up-to-date drivers matters: xLights draws its previews with OpenGL (or Vulkan on Windows and Linux) and renders many effects on the GPU. See [Graphics](#graphics) below.

## First Run

The first time xLights starts, no show folder is set, so it asks whether to **Create Default Show Folder** at `Documents/xLights`. Click **Yes** to use that folder, or **No** to pick a different one. See [Defining a Show Directory](Defining-a-Show-Directory#the-first-time-you-start-xlights) and [Show Directory](Show-Directory).

Then continue with the [Quick Start Guide](Quick-Start-Guide).

## Graphics

Two settings on [Preferences › Other](Preferences-Other) affect how xLights uses the graphics card:

| Setting | What it does |
|---|---|
| **GPU Rendering** | Renders blur, rotozoom, transitions, layer blending and most effects on the graphics card (Metal on macOS, Vulkan on Windows and Linux). On by default; hidden when no usable GPU is found |
| **Preview graphics** | *Windows and Linux.* **Auto** (the default), **OpenGL** or **Vulkan**. **Auto** uses OpenGL and switches to Vulkan only when OpenGL can't be hardware accelerated, for example with no vendor display driver, over Remote Desktop, or in a virtual machine. Restart xLights after changing it |

If the previews are blank, black or very slow, update your graphics driver first, then try a different **Preview graphics** choice. See [Preview Graphics](Preferences-Other#preview-graphics).

## Optional Downloads

Nothing else is needed to start sequencing, but some features download extra files when you first use them:

- **Queen Mary Vamp plugins** add more audio analysis (beats, bars, onsets and more) when you create timing tracks. xLights doesn't include them; the **New Timing** dialog offers **Download Queen Mary Vamp plugins for audio analysis** when they are missing. See your platform's page.
- **Stem separation models**: the first time you pick a **Stem** filter on the waveform, xLights asks to download the model into an `ai-models` folder in the show folder or a media folder. See [Waveform Display Options](Timeline-and-Waveform#waveform-display-options).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (README.txt, README.linux, build_scripts/msw/xLights_4_64bit_VS.iss, macOS/xLights.xcodeproj, .github/workflows/Ubuntu_Window_Release.yml, src-ui-wx/app-shell/TabSetup.cpp, src-ui-wx/shared/utils/wxUtilities.cpp); originally from manual chapters/chapter-three-installation/README.md -->
