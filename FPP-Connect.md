# FPP Connect

[Menus](Menus) › [Tools](Menus-Tools) › **FPP Connect**

**FPP Connect** uploads files to Falcon Player (FPP) instances used as a show player, a remote or a bridge, and to some FPP-compatible controllers (Falcon V4/V5, Genius, Illuminous, PowerDMX, ESPixelStick). In one go it can upload one or more sequences (with their audio), the controller inputs and outputs, proxy and UDP output settings, and model data, to one or more devices.

## Opening FPP Connect

- **Tools › FPP Connect**;
- the **FPP Connect** button on the Tools toolbar;
- the **FPP Connect** button in the controller properties on the Layout tab's Controllers panel;
- **FPP Connect** on the right-click menu of a single controller in the Layout tab's Controllers panel, which opens the window for just that controller.

You can also give it a key in **File › Key bindings** (`FPP_CONNECT`).

Before the window opens, xLights recalculates the models. If the open sequence has unsaved changes it asks whether to save it, because FPP Connect uploads the `.fseq` on disk, not what is on screen.

> [!NOTE]
> FPP Connect needs **FPP 7.1 or newer** (FPP 6.3.3 or newer is accepted on hardware with a verified cape/hat). Older instances are listed as **Unsupported**, and instances xLights can't read the version from as **Unavailable**; neither can be ticked.

When the window opens, xLights searches the network for FPP instances. Controllers in your layout set to **xLights Only** are added to the list even if they don't answer. If a device still isn't listed, click **Add FPP** and type its IP address or host name; it is remembered for next time. **Re-Discover** searches again and keeps the settings of rows already listed. Your computer and the FPP instances should be on the same subnet, or reachable through an FPP proxy.

If an FPP has a password set, xLights asks for the user name and password, and can save the password in your computer's secure credential store.

![FPP Upload window](images/menus/fpp-upload.png)

## FPP instances

The top half has one row per device. Hover over a column heading for a description of it.

| Column | What it does |
|---|---|
| **Upload** | Tick to upload to this device. Unticked devices are left alone |
| **HostName/IP Address** | The device's name and address; click either to open its web page (through the proxy, if the device is behind one) |
| **Mode** | The FPP mode the device reports, such as `player`, `remote` or `bridge`. See [Mode](#mode) |
| **Media** | Upload the audio (MP3, MP4 or WAV) with each sequence. Tick it only on the device that plays your show audio. Video files can also be sent for a Virtual Matrix |
| **UDP Out** | **None**, **All** or **Proxied**: whether this FPP sends pixel data on to other controllers. See [UDP Out](#udp-out) |
| **Add Proxies** | Adds proxy settings on this FPP for the controllers behind it. Ticked for you when a controller in your layout uses this FPP as its proxy |
| **Upload Outputs** | Uploads the latest inputs and outputs from xLights to the controller hardware shown (pixel hat/cape, panels, serial and virtual matrix outputs, and the E1.31/DDP inputs). The check box is labelled with the hat/cape name. This may restart FPPD and interrupt a running show |
| **FSEQ Type** | The sequence file format to generate for this device. See [FSEQ Type](#fseq-type) |
| **Models** | **None**, **All** or **Local**: uploads model data for FPP's Display Testing page and pixel overlays. See [Models](#models) |
| **Playlist** | An FPP playlist to add the uploaded sequences to. Only shown for `player` and `master` devices; pick one or type a new name |
| **Description** | The device's description from its FPP network settings |
| **Version** | The FPP version |

Right-click a heading for more:

| Heading | Menu |
|---|---|
| **Upload** | **Select All**, **Deselect All**, **Sort** (ticked devices first), **Select Subnet** (tick only the devices in one subnet) |
| **HostName/IP Address** | **Sort by HostName**, **Sort by IP Address** |
| **Media** | **Deselect All** |
| **Upload Outputs** | **Select All**, **Deselect All** |

Your choices on each row (and the sort order, filter, folder and window size) are remembered for the show folder.

### Mode

xLights doesn't set the mode; it shows what the device reports and adjusts some defaults to it.

| Mode | What it means |
|---|---|
| **player** (or **master**) | Runs its own playlist and schedule. With MultiSync on, it also tells remotes what to play |
| **remote** | Plays what a player tells it to over MultiSync. It doesn't need the audio |
| **bridge** | Plays nothing itself; it passes E1.31/Art-Net/DDP data it receives straight to its outputs |

How the mode changes FPP Connect:

- The **Playlist** column is only offered for `player` and `master` devices.
- The default **FSEQ Type** is **V2 zstd** for a `master` and **V2 Sparse/zstd** for everything else.
- On Falcon controllers, **Media** starts ticked except in `remote` mode, and a remote Falcon is never sent the audio.
- Falcon, Genius and Illuminous controllers in `bridge` mode aren't listed, since there is nothing to upload to them. ESPixelStick controllers are only listed in `remote` mode.
- **UDP Out** starts at **All** when this device is the only player on the network. See [UDP Out](#udp-out).

A typical multi-FPP show has one player that owns the schedule and plays the audio (tick **Media** only there), and remotes around the yard that follow it.

### FSEQ Type

| Device | Choices |
|---|---|
| FPP | **V1**, **V2 zstd**, **V2 Sparse/zstd** (recommended), **V2 Sparse/Uncompressed** |
| Falcon V4/V5, PowerDMX | **V1**, **V2 zlib**, **V2 Sparse/zlib** (default), **V2 Sparse/Uncompressed**, **V2 Uncompressed** |
| Genius | **V2 Sparse/zlib** (default), **V2 Sparse/Uncompressed**, **V2 zlib**, **V2 Uncompressed**; Genius firmware 1.x only takes **V2 Sparse/Uncompressed** |
| ESPixelStick | **V2 Sparse/Uncompressed** (fixed) |

A sparse file holds only the channels a remote actually outputs, so it is smaller and faster to send. If the remote already has an identical copy of the sequence it isn't sent again.

> [!NOTE]
> FPP older than 10.4 can only read 255 sparse ranges. If a sequence needs more, xLights merges the ranges down to 255 for those devices.

### Models

**Models** uploads a list of your models (name, start channel, channel count, strings and, for custom models, the node layout) to the FPP. FPP uses it on its **Display Testing** page, so you can light one model from the FPP web page, and for pixel overlay effects. On FPP 10 or newer the upload also includes submodels and model groups, so FPP can run overlay effects on them, and the 3D objects used by its virtual display.

| Choice | What it uploads |
|---|---|
| **None** | Nothing (default). Right for most devices |
| **All** | Every model in the show, on every controller, plus the virtual display layout. Use it on the main FPP if you want to test the whole show from its web page |
| **Local** | Only the models on this FPP's own channels, without the virtual display layout. Only works when the FPP's IP address matches exactly one controller in your layout. Good for a remote on a small Pi |

> [!WARNING]
> Uploading models restarts FPPD, which interrupts a running show.

Before uploading, xLights checks the models that it uploaded to each FPP earlier. If they no longer match your layout, it warns that FPP would light the wrong pixels for Display Testing and pixel overlays, lists the devices, and offers **Upload Models** or **Leave As Is**.

### UDP Out

**UDP Out** sets up this FPP's own E1.31/DDP outputs, so that when it plays a sequence it sends the pixel data on to other controllers over the network.

| Choice | What it does |
|---|---|
| **None** | No change; this FPP doesn't send pixel data to other controllers |
| **All** | Sends pixel data to every controller in your layout marked **Active** |
| **Proxied** | Sends pixel data only to the controllers whose **FPP Proxy** (set in the controller's properties) is this FPP. Use it for controllers your show computer can't reach directly |

UDP Out starts at **All** when this is the only player on the network, and at **Proxied** when it is a proxy for other controllers. On FPP 10 or newer, any UDP pacing or bandwidth limits already set on FPP are kept when the outputs are rewritten.

## Sequences

The bottom half lists the sequences (`.fseq` files) with their **Sequence** name, **Modified Date**, **Media** file and **Channel Count**.

| Control | What it does |
|---|---|
| **Filter** | **Recursive Search** also lists sequences in subfolders (except Backup); **Only Current Directory** lists just the chosen folder |
| **Folder** | The folder to list sequences from |
| **Selected** | How many sequences are ticked |

The open sequence, and the sequences you picked last time, are ticked for you. If a sequence has audio, the audio is uploaded too on devices with **Media** ticked.

Right-click the list for **Select All**, **Clear Selections**, **Select Highlighted**, **Deselect Highlighted**, **Select Batch Render** (the sequences you last batch rendered) and **Select Failed Uploads** (the ones that failed last time).

## Uploading

Click **Upload** to send everything to the ticked devices. **Close** closes the window without uploading. Tick **Keep Open** to keep the window open after the upload, for example to upload again after fixing a failed device; xLights remembers this setting.

The upload runs in steps:

1. **Models**: checks the models already on each FPP (see [Models](#models)).
2. **Controller settings**: for each device, sends the playlist, proxies, UDP outputs, controller outputs (**Upload Outputs**) and models that are ticked, and restarts FPPD if a change needs it.
3. **Sequences**: for each sequence, builds the file each device needs (for example a sparse file for a remote) and sends it with its audio, to all devices at once. Devices that already have an up-to-date copy are skipped.
4. **Playlists**: adds the sequences to the chosen playlists.

An **Upload Progress** window shows:

- the current step and sequence, the overall progress, the elapsed time and the time left;
- a **Completed** list of each finished step with a result for each device: **Uploaded** (with the time taken), **Already up to date**, or **Failed** with the reason. Under each device, the sequence's media file is listed as uploaded (with its size), already up to date, or not found; a device that only needed the audio shows **Uploaded media**;
- a summary at the end, such as "3 uploaded, 1 already up to date, 0 failed", with the total time.

A divider between the device progress bars and the **Completed** list can be dragged to give either more room; extra window height goes to the list. xLights remembers where you left the divider.

**Cancel** stops the upload. Upload and discovery problems are written to the log with extra detail, which helps when asking for help.

![FPP Connect Upload Progress window](images/menus/fpp-upload-progress.png)

> [!TIP]
> If a device failed, fix it and use **Select Failed Uploads** on the sequence list to send just the sequences that didn't make it.

## See Also

- [Controllers Tab](Controllers-Tab)
- [Batch Render](Menus-Tools#batch-render)
- [Configure Matrix Panels](Configure-Matrix-Panels)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/controllers/FPPConnectDialog.cpp, src-ui-wx/controllers/FPPUploadProgressDialog.cpp, src-core/controllers/FPP.cpp, src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/tools/fpp-connect.md -->
