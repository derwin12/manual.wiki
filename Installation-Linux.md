# Linux

[Installation](Installation) › **Linux**

## Downloading xLights

Each release on the [GitHub releases page](https://github.com/xLightsSequencer/xLights/releases) has two Linux downloads for 64-bit PCs (x86_64):

| File | What it is |
|---|---|
| `xLights-<year>.<release>-x86_64.AppImage` | A single file that runs on most distributions. The usual choice |
| `xlights_<year>.<release>_amd64.snap` | A snap package (it is attached to the release, not published in the Snap Store) |

The official builds are made on Ubuntu 24.04. Ubuntu 24.04 and other distributions of a similar age or newer give the best compatibility.

You can also build xLights from the source at [https://github.com/xLightsSequencer/xLights](https://github.com/xLightsSequencer/xLights), following the included `README.linux` file.

## Installing xLights

### AppImage

1. Download the latest `xLights-<year>.<release>-x86_64.AppImage` file.
2. Make it executable, for example `chmod +x ./xLights-2026.19-x86_64.AppImage` (or tick **Allow executing file as program** in your file manager's Properties).
3. Run the file directly.

To upgrade, use **Help › Check for Updates**, which downloads the new AppImage, or download it yourself and repeat these steps. See [Upgrade](Installation-Upgrade).

### Snap

Because the snap file is downloaded rather than installed from the Snap Store, install it with the `--dangerous` option:

```
sudo snap install --dangerous ./xlights_2026.19_amd64.snap
```

The snap can read and write show folders in your home folder and on removable drives, and can use USB and serial DMX adapters.

The first time xLights starts, it offers to create a show folder at `Documents/xLights`. See [Defining a Show Directory](Defining-a-Show-Directory#the-first-time-you-start-xlights).

## Graphics

xLights runs on both X11 and Wayland. Keep your graphics drivers up to date.

- **Preview graphics** ([Preferences › Other](Preferences-Other#preview-graphics)) is **Auto** by default: OpenGL, switching to Vulkan when OpenGL would only be software rendered (llvmpipe), for example in a virtual machine or without a proper driver. Choose **Vulkan** or **OpenGL** to force one; restart xLights after changing it.
- **GPU Rendering** renders many effects with Vulkan when a usable GPU is found.
- **Hardware Video Decoding** uses VAAPI, then VDPAU. Exported videos (house preview and model export) use VAAPI hardware encoding when available and fall back to software automatically.

The graphics adapters (name, PCI id and kernel driver) are recorded in the xLights log, which helps when asking for help with display problems.

## Other Features

- **Stem separation** (waveform **Stem - Drums / Bass / Other / Vocals**, plus **Guitar** and **Piano**) works on Linux. The first use downloads the model; see [Waveform Display Options](Timeline-and-Waveform#waveform-display-options).
- **Generate Custom Model** can identify nodes with a webcam on Linux, as on Windows and macOS. See [Webcam Node Identification](Generate-Custom-Model#webcam-node-identification).
- **Live collaboration** (beta) finds sessions on the network through the Avahi service. If `avahi-daemon` isn't running, the session list says *Finding sessions needs the Avahi service (avahi-daemon), which isn't running. You can still join by address.* Start it (for example `sudo systemctl enable --now avahi-daemon`) or join by the address the host shows. See [Joining by Address](Live-Collaboration#joining-by-address).
- The **Queen Mary Vamp plugins** for extra audio analysis are optional. When they are missing, the **New Timing** dialog offers **Download Queen Mary Vamp plugins for audio analysis**, which opens the [Vamp Plugin Pack](https://www.vamp-plugins.org/pack.html) page.

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (README.txt, README.linux, src-core/collab/CollabNetPortable.cpp, snap/snapcraft.yaml, .github/workflows/Ubuntu_Window_Release.yml, .github/workflows/snap-publish.yml, src-ui-wx/xLightsMain.cpp, src-ui-wx/shared/utils/wxUtilities.cpp); originally from manual chapters/chapter-three-installation/linux.md -->
