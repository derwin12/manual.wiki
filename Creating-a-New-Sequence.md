# Creating a New Sequence

[Quick Start Guide](Quick-Start-Guide) › **Creating a New Sequence**

A sequence is one song's light show. Here we create a musical sequence (timed to an audio file) and add a timing track of beats to drop effects on.

## Run the New Sequence Wizard

1. Click the **New Sequence** button on the toolbar, choose **File › New Sequence**, or press **Ctrl+N** (**Cmd+N** on macOS).
2. Click the **musical sequence** button.

   ![New Sequence wizard, first page](images/menus/new-sequence-wizard.png)

3. Choose your audio file (an `.mp3` is the safest choice) and click **Open**. The sequence length is taken from the song.
4. Choose the frame timing: **50 ms** (20 frames per second) is the most common choice, and the one to pick if you're not sure.
5. Under **Select a View:** leave **All Models**, so every model in your layout is added to the sequence.
6. Click **Quick Start**.

The new, empty sequence opens on the **Sequencer** tab, with your models and groups as rows and an empty timing track called **New Timing** at the top.

> [!TIP]
> **More Options >>** instead of Quick Start lets you import data from another sequencer, fill in the song's metadata and create timing tracks before the sequence opens. See [New Sequence](New-Sequence).

## Add a Beat Timing Track

Timing marks divide the song into beats, bars or any other intervals, and effects you drop snap between them.

1. Right-click the **New Timing** name at the top of the rows and choose **Add Timing Track**.
2. In the **New Timing** dialog choose **Audio Tempo** and click **OK**. xLights detects the song's tempo and shows the BPM; click **Yes** to create the track. A timing track called something like *Tempo (120 BPM)* is added, with one mark per beat.

   ![The New Timing dialog](images/sequencer/new-timing-dialog.png)

3. If you installed the Queen Mary Vamp plugins, the list also has their entries, such as bar and beat tracking, which you can use instead.

You can add more timing tracks at any time. See [Timing Tracks](Timing-Tracks).

> [!TIP]
> Save the sequence now (**Ctrl+S**) so it has a name. See [Saving the Sequence](Saving-the-Sequence).

## In This Section

- [Adding Models to a View](Adding-Models-to-a-View): only needed for models added to the layout after the sequence was created.

Next: [Adding Effects](Adding-Effects)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/SeqSettingsDialog.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/import_export/SeqFileUtilities.cpp) and the New-Sequence and Timing-Tracks pages; originally from manual chapters/chapter-two-quick-start-guide/creating-a-new-sequence/README.md -->
