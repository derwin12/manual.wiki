# Song Structure Regions

[Sequencer Tab](Sequencer-Tab) › **Song Structure Regions**

Song Structure Regions divide the timeline into named, colored sections, such as *Intro*, *Verse*, *Chorus*, *Bridge* and *Outro*, so you can work on each section as a whole. Once a song is split into regions you can copy all the effects from one region to another, recolor every effect in a region, fill a region with an effect on each timing mark, and export regions as new sequences.

Each region is drawn as a colored band on the timeline ruler with its name in the lower part of the band, and as a faint tint down through the effects grid. A vertical line with a small diamond handle marks each boundary between regions.

![Song structure regions made from a Sections timing track: coloured bands on the ruler with the region names, and the matching tint in the grid](images/sequencer/song-structure-regions.png)

## Creating Regions

Regions are made by *boundaries*. The start of the sequence, each boundary, and the end of the sequence divide the timeline into regions.

### Adding Boundaries by Hand

- Right-click the timeline ruler (above the waveform) where a section starts and choose **Add Song Structure Boundary Here**, or
- hold **Alt** (**Option** on macOS) and click the ruler.

To move a boundary, drag its line on the ruler; the pointer changes to a left-right arrow when you are over it. To remove one, right-click near it and choose **Delete Song Structure Boundary**.

The first boundary splits the timeline into *Region 1* and *Region 2*; each later boundary splits the region it falls in and the new part is named *Region* plus a number. Each new region gets the next color from the palette. Use **Edit Region** to give them meaningful names. If the sequence has no song structure view yet, one called *Default* is created.

### Creating Regions from a Timing Track

If you have a timing track whose marks cover the sections of the song (for example one labelled *Verse*, *Chorus*... or one made by a Vamp segmenter plugin), right-click the timing track name and choose **Create Song Regions from Timing Track**.

- Each timing mark becomes a region, named from the mark's label. A mark with no label is named *Region 1*, *Region 2* and so on.
- Each region gets the next color from the palette.
- Gaps between marks, and any time before the first mark or after the last, become unnamed grey filler regions so the whole timeline is covered.
- The regions are put in a song structure view called *Default*. If the sequence already has song structure, you are asked to confirm, because **all existing song structure views and regions are replaced**.

## Editing a Region

Right-click inside a region on the ruler and choose **Edit Region "*name*"...**. In the **Edit Region** dialog, type a **Region Name:** and click a **Color:** swatch. The color is used for the band and the tint in the grid.

![The Edit Region dialog with Chorus typed in Region Name and the orange swatch selected](images/sequencer/edit-region-dialog.png)

## Region Menu

Right-clicking the ruler shows these items, below the zoom and tag items:

| Item | What it does |
|---|---|
| **Add Song Structure Boundary Here** | Adds a boundary at the click |
| **Delete Song Structure Boundary** | Removes the boundary next to the click. Only shown near a boundary |
| **Edit Region "*name*"...** | Renames and recolors the region |
| **Copy Effects to Region** › | Lists the other regions with their start times. Copies every effect in this region into the chosen one (see below) |
| **Apply Selected Effect Palette to Region** | Gives every effect in the region the color palette of the effect selected in the grid. Only enabled when an effect is selected |
| **Export Song Region as New Sequence** | Saves this region as a new sequence (see below) |
| **Export All Song Regions as Sequences** | Saves every named region as its own sequence |
| **Clear Song Structure** | Removes all regions, after confirmation |
| **Song Structure Views** › | Switch between, create and manage views (see below) |

Copy and palette changes act on the effects in the region's time span on every model's layers (timing tracks, and submodel and strand rows, are not changed), and can be undone with **Undo**. So can adding, moving and deleting boundaries, **Edit Region**, **Create Song Regions from Timing Track** and **Clear Song Structure**.

### Copying Effects to Another Region

**Copy Effects to Region** copies every effect that lies in the current region into the target region, moved by the difference between the two regions' start times, so each effect keeps its place relative to the start of its section. An effect is only copied where the target row is empty, so nothing already in the target region is overwritten.

> [!TIP]
> This is ideal for repeated sections. Build the effects for the first chorus, then copy them onto each of the other chorus regions.

### Filling a Region from Timing Marks

To repeat one effect on every beat of a section:

1. Place an effect at the start of the region and select it.
2. Make the timing track you want to use active.
3. Right-click the effect and choose **Fill Region from Timing Marks**.

xLights adds a copy of the effect, with the same length, at each mark of the active timing track inside the region the effect starts in. A copy is cut short at the end of the region, and skipped where the row already has an effect. If the timing track has words or phonemes, the lowest row with marks is used. The menu item is only enabled when an effect is selected, a timing track is active and the sequence has regions. You can undo it.

## Exporting Regions as Sequences

- **Export Song Region as New Sequence** opens a save dialog with the region name as the file name.
- **Export All Song Regions as Sequences** asks for a folder and writes each *named* region to its own `.xsq`, named after the region. Unnamed filler regions are skipped. A progress dialog shows each region as it is exported, and you are told if any fail.

Each exported sequence:

- starts at the beginning of the region, with the region's effects moved to the start;
- includes the timing tracks and every model that has effects in the region (with their layers, submodels and strands);
- gets its own audio file: the region's part of the song is saved as an `.m4a` file next to the new sequence;
- uses the region name as its song title.

## Song Structure Views

A sequence can hold more than one arrangement of regions, for example a coarse view of the main sections and a finer breakdown. Each view has its own regions. Right-click the ruler and use the **Song Structure Views** submenu:

| Item | What it does |
|---|---|
| *View names* | Pick the active view |
| **New View...** | Creates an empty view and makes it active |
| **Duplicate Current View...** | Copies the current view's regions into a new view |
| **Rename Current View...** | Renames the active view |
| **Delete Current View** | Deletes the active view after confirmation. Not available when there is only one view |

> [!NOTE]
> Song structure is saved with the sequence, so your regions and views are there the next time you open it.

> [!TIP]
> Scripts and AI assistants can read and replace the song structure through [Automation](Automation), as one undo step.

<!-- maintained-in-wiki: updated for xLights 2026.21 from source (src-ui-wx/sequencer/TimeLine.cpp, RowHeading.cpp, EffectsGrid.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-core/render/SongStructureManager.h, README.txt); originally from manual chapters/chapter-four-sequencer/song-structure-regions.md -->
