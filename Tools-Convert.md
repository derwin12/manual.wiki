# Convert

[Menus](Menus) › [Tools](Menus-Tools) › **Convert**

## Convert

**Tools › Convert** opens the **xLights File Conversion** window. It converts channel data from one sequencer format to another, most often to the `.fseq` format that Falcon Player (FPP) plays on a Raspberry Pi or BeagleBone.

It works on raw channel data, not effects, and it is **not** the way to bring a sequence into xLights:

> [!WARNING]
> To use another sequencer's work in an xLights sequence, use [Import › Import Effects](Menus-Import), or add the file as a data layer in [Sequence Settings](Sequence-Settings).

> [!NOTE]
> The channel numbers in the files are matched against the controllers you have defined, so make sure your controllers and networks are set up accurately before you convert. For LMS files, LOR networks should come first, followed by DMX starting at universe 1.

<!-- SCREENSHOT: images/menus/convert.png — the xLights File Conversion window (Tools > Convert), with a file chosen and the Output Format list open -->

### Formats

Files you can convert (**Choose Files**):

- xLights/FPP sequences (`.fseq`)
- LOR music sequences (`.lms`) and LOR animation sequences (`.las`)
- Vixen 2 sequences (`.vix`)
- Glediator record files (`.gled`)
- Lynx Conductor sequences (`.seq`)
- HLS sequences (`.hlsIdata`)

Formats you can write (**Output Format**):

| Output Format | Writes |
|---|---|
| **xLights/FPP, \*.fseq** | An FPP / xLights sequence data file |
| **Lynx Conductor, \*.seq** | A Lynx Conductor sequence |
| **Vix,Vixen 2.1 \*.vix sequence file** | A Vixen 2.1 sequence |
| **Vir, Vixen 2.1 \*.vir routine file** | A Vixen 2.1 routine |
| **LOR Sequence \*.las or \*.lms** | A LOR sequence (`.lms` if the input has audio, otherwise `.las`) |
| **Lcb, LOR clipboard \*.lcb** | A LOR clipboard file |
| **HLS \*.hlsnc** | An HLS file |
| **LedBlinky Animation \*.lwax** | A LedBlinky animation |

> [!NOTE]
> **Glediator Record File \*.gled** is in the Output Format list but xLights 2026.20 does not write it: the conversion reports "Nothing to write - invalid output format".

### Converting a File

1. Click **Choose Files**. In the file window, change the file type to the kind of file you want to convert, go to the folder it is in, and select it (you can select several).
2. Choose the **Output Format**.
3. Tick **All channels off at end** to turn every channel off at the end of the sequence (tick it if unsure).
4. Tick **Show Verbose Channel Map** to list how the input's channels were mapped. This is useful for finding missing or misaligned channels.
5. For LOR files, set the **LOR Import Options**:
   - **Map Empty LMS Channels** - also map channels that have no data.
   - **Map LMS Channels with no network** - also map channels that aren't on a network.
   - **Time Resolution** - **25 ms**, **50 ms** or **100 ms** (40, 20 or 10 frames per second). Choose 50 ms if unsure.
6. Click **Start Conversion**.

Progress and any problems are shown under **Conversion Messages**. The converted file has the same name as the input, with the new extension, and is written to your show folder.

With **Show Verbose Channel Map** ticked, the messages show which input channels became which xLights channels. Use this to correct the channel mapping or to add missing LOR controllers on the Controllers tab, then convert again.

## See Also

- [Coming from LOR](Coming-from-LOR)
- [Menus › Import](Menus-Import)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/import_export/ConvertDialog.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/tools/convert.md -->
