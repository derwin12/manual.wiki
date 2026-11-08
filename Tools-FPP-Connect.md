# FPP Connect

[Menus](Menus) › [Tools](Menus-Tools) › **FPP Connect**

## FPP Connect

**FPP Connect** uploads files to Falcon Player (FPP) instances used as a show player, a remote or a bridge, and to some FPP-compatible controllers (Falcon V4/V5, Genius, PowerDMX, ESPixelStick). In one go it can upload one or more sequences (with their audio), the channel inputs and outputs, and model data, to one or more devices.

Open it from:

- **Tools › FPP Connect**;
- the **FPP Connect** button on the Tools toolbar;
- the **FPP Connect** button in the controller properties on the Layout tab's Controllers panel;
- **FPP Connect** on the right-click menu of a single controller in the Layout tab's Controllers panel, which opens the window for just that controller.

You can also give it a key in **File › Key bindings** (`FPP_CONNECT`). This page is a summary; [FPP Connect](FPP-Connect) is the full reference, including modes, FSEQ types, models and UDP outputs in detail.

> [!NOTE]
> FPP Connect needs FPP 7.1 or newer (FPP 6.3.3 or newer is accepted on verified hardware). Older instances are listed as **Unsupported** and can't be ticked.

When the window opens, xLights searches the network for FPP instances. If one isn't found, click **Add FPP** and type its IP address or host name; **Re-Discover** searches again. Your computer and the FPP instances should be on the same subnet, or reachable through a proxy.

<!-- SCREENSHOT: images/menus/fpp-upload.png — the FPP Upload window (Tools > FPP Connect) with two or three FPP instances listed and a few sequences ticked in the lower pane -->

### FPP Instances

The top half has one row per device. Hover over a column heading for a description of it.

| Column | What it does |
|---|---|
| **Upload** | Tick to upload to this device. Unticked devices are left alone |
| **HostName/IP Address** | The device's name and address; click to open its web page |
| **Mode** | The FPP mode (player, remote, bridge...) |
| **Media** | Upload the audio (MP3, MP4 or WAV) with each sequence. Normally only ticked on the device that plays your show audio |
| **UDP Out** | **None**: this device doesn't send pixel data over the network. **All**: send pixel data to every controller marked Active. **Proxied**: send only to the controllers this device is a proxy for |
| **Add Proxies** | Adds proxy settings for the controllers behind this device |
| **Upload Outputs** | Uploads the latest inputs and outputs from xLights (pixel hat/cape, panel, serial and virtual matrix outputs, and the E1.31/DDP inputs). This may restart FPPD and interrupt a running show |
| **FSEQ Type** | The sequence file format to generate for this device: **V1**, **V2 zstd**, **V2 Sparse/zstd** (recommended unless your device doesn't support it) or **V2 Sparse/Uncompressed**; Falcon and PowerDMX controllers offer the zlib variants. V2 needs FPP 2.6 or newer |
| **Models** | **None**, **All** or **Local**: uploads model data for FPP's Display Testing page and pixel overlays. Usually not needed, and FPPD restarts when it is sent |
| **Playlist** | An FPP playlist to add the uploaded sequences to |
| **Description** | The device's description from its FPP network settings |
| **Version** | The FPP version |

Right-click the **Upload** heading for **Select All**, **Deselect All**, **Sort** and **Select Subnet**; right-click **HostName/IP Address** to sort by **HostName** or **IP Address**.

The way inputs are uploaded matches **Upload Input** on the Controllers panel. When the universe outputs are regenerated on FPP 10 or newer, any UDP pacing or bandwidth caps already set on FPP are kept rather than wiped.

### Sequences

The bottom half lists the sequences (`.fseq` files) with their **Sequence** name, **Modified Date**, **Media** file and **Channel Count**. **Filter** chooses **Recursive Search** or **Only Current Directory**, and **Folder** picks a subfolder. The open sequence, and the sequences you picked last time, are ticked for you. If a sequence has audio, the audio is uploaded too when **Media** is ticked.

Right-click the list for **Select All**, **Clear Selections**, **Select Highlighted**, **Deselect Highlighted**, **Select Batch Render** (the sequences you last batch rendered) and **Select Failed Uploads** (the ones that failed last time).

### Uploading

Click **Upload** to send everything to the ticked devices. **Close** closes the window without uploading.

Before uploading, xLights checks the models that it uploaded to each FPP earlier. If they no longer match your layout it warns that FPP would light the wrong pixels for Display Testing and pixel overlays, lists the devices, and offers **Upload Models** or **Leave As Is**. Model uploads include submodels and model groups (FPP 10 or newer), so FPP can run overlay effects on them.

An **Upload Progress** window then shows:

- the current step and sequence, the overall progress, the elapsed time and the time left;
- a list of each finished step (controller settings, models, each sequence) with a result for each controller - **Uploaded** (with the time taken), **Already up to date**, or **Failed** with the reason;
- a summary at the end, such as "3 uploaded, 1 already up to date, 0 failed", with the total time.

**Cancel** stops the upload. If **Keep Open** is ticked, the FPP Connect window stays open after the upload so you can upload again, for example after fixing a failed device; xLights remembers this setting. Upload and discovery problems are written to the log with extra detail, which helps when asking for help.

<!-- SCREENSHOT: images/menus/fpp-upload-progress.png — the Upload Progress window after an FPP Connect upload has finished, showing per-step / per-controller results and the summary line -->

## See Also

- [FPP Connect](FPP-Connect) - full reference
- [Controllers Tab](Controllers-Tab)
- [Batch Render](Menus-Tools#batch-render)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/controllers/FPPConnectDialog.cpp, src-ui-wx/controllers/FPPUploadProgressDialog.cpp, src-core/controllers/FPP.cpp, src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/tools/fpp-connect.md -->
