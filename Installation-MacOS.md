# MacOS

[Installation](Installation) › **MacOS**

## Requirements

- macOS 12.0 (Monterey) or later.
- An Apple Silicon (M-series) or Intel Mac; both are supported.

## Downloading xLights

Install xLights from the Mac App Store: [https://apps.apple.com/us/app/xlights/id1137297689](https://apps.apple.com/us/app/xlights/id1137297689). The link opens the App Store preview page; click **View in Mac App Store** to open the App Store itself.

![](images/manual/image-334.png)

1. In the App Store, search for **xLights** (or use the link above).
2. Click **Get**, then **Install**, and sign in with your Apple ID if asked. xLights is free.
3. When it has installed, open xLights from Launchpad or the Applications folder.

The App Store keeps xLights up to date along with your other apps, so there is no **Check for Updates** item on the macOS Help menu.

> [!NOTE]
> Each release on the [GitHub releases page](https://github.com/xLightsSequencer/xLights/releases) also has a macOS download (`xLights-macOS-<year>.<release>.zip`). The App Store is the recommended way to install, because it updates xLights automatically.

The first time xLights starts, it offers to create a show folder at `Documents/xLights`. See [Defining a Show Directory](Defining-a-Show-Directory#the-first-time-you-start-xlights).

## Graphics

On macOS xLights uses Metal for **GPU Rendering** of effects, blur, transitions and layer blending; it is on by default. The **Preview graphics** choice on [Preferences › Other](Preferences-Other) is not shown on macOS.

## Installing QM Vamp Plugin

The Queen Mary Vamp plugins add extra audio analysis (beats, bars, onsets and more) when you create timing tracks. They are optional and not included with xLights.

When the plugins are missing, the **New Timing** dialog lists **Download Queen Mary Vamp plugins for audio analysis**; picking it opens the [Vamp Plugin Pack](https://www.vamp-plugins.org/pack.html) page. Download the Mac installer, double-click the downloaded `.dmg` file and run the installer inside it, then close and reopen xLights. The new timing track options then appear in the **New Timing** dialog.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (README.txt, macOS/xLights.xcodeproj/project.pbxproj, macOS/Assets/xLights/Info.plist, src-ui-wx/shared/utils/wxUtilities.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-three-installation/macintosh.md -->
