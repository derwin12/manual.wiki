# FPP Connect

**FPP Connect** is xLights' tool for uploading sequences, media, models, and
controller/network configuration to one or more **Falcon Player (FPP)**
instances — and to a handful of "FPP-like" pixel controllers (Falcon
F16V4/F48V4/F16V5, Genius, PowerDMX, ESPixelStick).

## Opening FPP Connect

- **Tools > FPP Connect** menu item, or
- The **FPP Connect** button on the Layout/Setup screen, next to the
  Discover / Add USB / Add Ethernet / Add Null controller buttons.

Before the dialog opens, xLights recalculates your layout/models and, if the
currently open sequence has unsaved changes, prompts you to save it first.

> Make sure your computer and the FPP instance(s) are on the same network
> subnet, or that you've configured an FPP proxy, or upload/discovery may fail.

## Dialog Layout

The **FPP Upload** window is split into two resizable panes.

### Top pane — FPP Instance list

One row per discovered (or manually added) device, with these columns:

| Column | Purpose |
|---|---|
| **Upload** | Check to include this device as an upload target. Disabled and shown as "Unsupported" or "Unavailable" if the device can't be used (see [Version Requirements](#version-requirements)). |
| **HostName** / **IP Address** | Clickable links that open the device's web UI in your browser (routed through an FPP proxy automatically if one is configured). |
| **Description** | Device description reported by FPP. |
| **Mode** | The FPP mode — `player`, `master`, `remote`, `bridge`, etc. |
| **Version** | Full FPP version string. |
| **FSEQ Type** | Sequence format to generate for this device — see [FSEQ Type](#fseq-type). |
| **Media** | Upload the paired audio/video file along with the sequence. |
| **Models** | `None` / `All` / `Local` — upload model/display-map data for FPP's virtual display feature. |
| **UDP Out** | `None` / `All` / `Proxied` — configure pixel-output UDP forwarding from this instance. |
| **Add Proxies** | Push proxy IP mappings so this FPP relays pixel data for other controllers. |
| **Playlist** | Pick (or type) an FPP playlist name to append uploaded sequences to. Only shown for `player`/`master` mode instances. |
| **Pixel Hat/Cape** | Upload full controller I/O configuration (pixel/panel/virtual-matrix/serial outputs and bridge inputs) for the detected controller hardware. |

Right-clicking most column headers opens a context menu:

- **Upload** header — Select All, Deselect All, Sort by upload state, and
  **Select Subnet** (pick a `/24` subnet from a list and check only instances in it).
- **HostName** header — Sort instances alphabetically by hostname.
- **IP Address** header — Sort instances numerically by IP.
- **Media** header — Deselect All.
- **Pixel Hat/Cape** header — Select All / Deselect All.

### Bottom pane — Sequences to upload

| Control | Purpose |
|---|---|
| **Filter** | `Recursive Search` scans subfolders of the sequence directory (skipping Backup); `Only Current Directory` scans just the top level. |
| **Folder** | Choose a subfolder of the show directory to scan instead of the default sequence folder. |
| **Selected: n/n** | Running count of checked vs. total sequences. |
| **Sequence list** | A checkbox tree of `.fseq`/`.eseq` files found, with **Sequence**, **Modified Date**, **Media**, and **Channel Count** columns. The currently open sequence is auto-checked, as are sequences you had selected the last time you used FPP Connect. |

Right-clicking the sequence list gives you: Select All, Clear Selections,
Select Highlighted, Deselect Highlighted, **Select Batch Render** (re-check
whatever you last queued in Batch Render), and **Select Failed Uploads**
(re-check sequences that failed to upload last time).

### Bottom button bar

| Button | Purpose |
|---|---|
| **Add FPP** | Manually add an instance by IP/hostname if it wasn't discovered automatically. It's probed, authenticated, and remembered for next time. |
| **Re-Discover** | Re-runs network discovery and merges any newly found instances without disturbing rows you've already configured. |
| **Keep Open** | Keep the dialog open after a successful upload instead of closing automatically. |
| **Upload** | Starts the upload (see [Upload Process](#upload-process) below). |
| **Cancel** | Closes the dialog without uploading. |

## FSEQ Type

Choose the compression/format used when generating the `.fseq` file for a
given device:

- **FPP targets**: `V1`, `V2 zstd`, `V2 Sparse/zstd`, `V2 Sparse/Uncompressed`
  (defaults to sparse/zstd, or `V2 zstd` if the instance is in `master` mode).
- **Falcon V4/V5 and PowerDMX targets**: `V1`, `V2 zlib`, `V2 Sparse/zlib`,
  `V2 Sparse/Uncompressed`, `V2 Uncompressed`.
- **ESPixelStick / Genius**: fixed to `V2 Sparse/Uncompressed`.

V2 formats require **FPP 2.6 or later**.

## Upload Process

Clicking **Upload** runs through these steps for every checked instance and
checked sequence, shown in a progress dialog with a gauge per device:

1. Any previously recorded failed-upload list is cleared.
2. For each checked device: upload the playlist assignment, upload proxy
   mappings (if **Add Proxies** is checked), upload UDP-out universe
   configuration (if **UDP Out** isn't `None`), and — if **Pixel Hat/Cape**
   is checked — upload the full pixel/panel/serial output and bridge input
   configuration.
3. If **Models** is `All` or `Local`, model memory maps and the display map
   are uploaded (this always forces a restart).
4. FPPD is restarted on the device if any configuration change required it.
5. Each checked sequence is prepared (validated, re-encoded to the selected
   FSEQ type if needed, media file located) and uploaded to every checked
   device — sequence data is streamed in batches, in parallel, across all
   target devices at once.
6. Playlists are uploaded/updated again and devices restarted a final time
   if needed.
7. The dialog reports success, cancellation, or a **Problems Uploading**
   message box listing any errors or warnings.

> **Warning:** Checking **Pixel Hat/Cape** uploads I/O configuration before
> sequence data and **will restart FPPD**, which can interrupt a currently
> running show. Only check it when you intend to push controller config
> changes.

## Credentials and Errors

- If a device returns an authentication error, xLights prompts for a
  username/password (default username `admin`), with an option to save the
  password to your OS's secure credential store for future sessions.
- Devices that can't be reached, or whose FPP version is too old to support
  FPP Connect, show **Unavailable** or **Unsupported** in the FSEQ Type
  column and can't be checked for upload.

## Version Requirements

FPP Connect only allows uploading to an FPP build that is:

- **FPP 7.1 or later**, or
- **FPP 6.3.3 or later** with a verified cape/hat identified.

Older FPP builds are excluded entirely. A few other notes:

- **FPP 7+** generates its own model overlays from the uploaded channel data,
  so the **Models** dropdown is generally unnecessary — it's mainly useful
  for pre-7.0 FPP builds or specific virtual-display setups.
- **FPP 9.0+** doesn't need the legacy restart-flag API call in most cases
  (model uploads still force it regardless of version).
- File uploads to **FPP 7+** use a chunked upload API; older builds use a
  simpler single-request upload.

## Persisted Settings

FPP Connect remembers, per show directory:

- Window size/position and splitter position.
- Sequence list sort order, filter, and folder selection.
- The last set of checked sequences and any that failed to upload.
- Manually added (forced) IP addresses/hostnames.
- Per-device settings (upload checkbox, media, FSEQ type, models, UDP out,
  pixel outputs, proxy) so your choices carry over between sessions.
- Saved credentials (if you opt to save a password), via your OS credential
  store.

---

## See Also
- [[Controllers-Tab]]
- [[Menus]]
- [[Quick-Start-Guide]]

---
*Last updated: 2026-07-05*
