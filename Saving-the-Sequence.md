# Saving the Sequence

[Quick Start Guide](Quick-Start-Guide) › **Saving the Sequence**

1. Click the **Save** button on the toolbar, choose **File › Save**, or press **Ctrl+S** (**Cmd+S** on macOS).

   ![Main toolbar: Save and Save As are the two disk buttons, Render All is outlined](images/sequencer/render-all-toolbar.png)

2. The first time a new sequence is saved, the **Choose filename to Save Sequence:** window opens. For a musical sequence the name of the audio file is filled in for you.
3. Keep the name or type a new one, and click **Save**. The sequence must be saved inside your show folder (or a subfolder of it); the window opens there.

The sequence is saved as an `.xsq` file, together with an `.fseq` file of the rendered lighting data that players such as FPP use. When the save finishes, the status bar at the bottom of the window shows the file name.

- **File › Save Sequence As** saves a copy under a new name.
- **Ctrl+S** saves whichever tab you are on: on the Layout tab it saves the layout.

> [!TIP]
> xLights also keeps an autosave copy of your unsaved changes every few minutes (3 by default). It is a safety net, not a replacement for saving. See [Backup and Recovery](Backup-and-Recovery#autosave).

> [!TIP]
> **Tools › Check Sequence** looks for problems in your controllers, layout and sequence (channel overlaps, missing files and more) and opens a report in your web browser. See [Tools › Check Sequence](Menus-Tools#check-sequence).

See [File › Save and Save Sequence As](Menus-File#save-and-save-sequence-as) for the Render on Save and Backup On Save options.

Next: [Backup and Exit](Backup-and-Exit)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp) and the Menus-File, Sequencer-Tab and Backup-and-Recovery pages; originally from manual chapters/chapter-two-quick-start-guide/saving-the-sequence.md -->
