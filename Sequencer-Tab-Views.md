# Views

[Sequencer Tab](Sequencer-Tab) › **Views**

## Views

A view is a named list of models, groups and timing tracks, in the order you want them shown in the sequencer. Views let you work on just part of your display, for example only the props you use at Halloween, without scrolling past everything else.

You pick the view to work in from the **View:** drop-down at the top of the sequencer's row headings. You create and edit views in the **Display Elements** window.

![The Display Elements window](images/sequencer/display-elements-window.png)

### Opening the Display Elements Window

- **View › Windows › Display Elements**, or
- the **Display Elements** button on the window toolbar, or
- right-click in the row headings and choose **Edit Display Elements**, or
- press **Ctrl+F7** (the default key binding).

### The Master View

Every sequence has a **Master View**. It holds every model and timing track that is in the sequence, and its order is the order the sequence renders in.

- The Master View belongs to the sequence that is open; other sequences have their own.
- Adding a model to any other view while a sequence is open also adds it to that sequence's Master View.
- Removing a model from the Master View removes it from the sequence. If it has effects you are asked to confirm, because **all of its effects and layers are deleted**.
- Removing a timing track from the Master View deletes the timing track, after confirmation.

When you create a sequence with the wizard and don't choose a default view, the Master View starts in a sensible order: groups at the top, largest first, then models by name. You can set a default view in [Preferences › Sequences](Preferences-Sequences#default-view-for-new-sequences).

### Custom Views

Other views are saved with your layout, so they are available in every sequence. A model added to a view shows up in any sequence that uses that view.

| Button | What it does |
|---|---|
| **Add** | Creates a new view. Names may contain only letters, numbers, spaces, underscores and hyphens |
| **Delete** | Deletes the selected view after confirmation |
| **Rename** | Renames the selected view |
| **Clone** | Creates a copy of the selected view under a new name |
| **Import...** | **View From Layout File** copies views from another show's `xlights_rgbeffects.xml`; **Master View From Sequence File** copies the model list and order from another sequence |
| **Copy To Master** | Copies the view's elements and order to the Master View of the open sequence |
| **^** / **v** (beside the view list) | Moves the selected view up or down the list |

Tick a view in the view list to make it the current view.

### Adding, Removing and Ordering Elements

The **Available:** list shows the models, groups and timing tracks that are not in the view. The **Added:** list shows the ones that are, in sequencer order.

| Button | What it does |
|---|---|
| **>** | Adds the selected Available items to the view. Double-clicking an item does the same |
| **>>** | Adds every Available item |
| **<** | Removes the selected items from the view. Double-clicking an Added item does the same |
| **<<** | Removes every item |
| **^^** / **^** / **v** / **vv** | Moves the selected items to the top, up, down or to the bottom |

You can also drag items between the two lists, and drag items within the **Added** list to reorder them. In the sequencer itself you can drag a row heading up or down to reorder the rows of the current view.

Type in the **Filter models...** box above the Available list to show only matching items; the filter clears when you move items into the view. Use the **Find model...** box above the Added list, with its previous and next buttons, to jump to a model in a long view.

Click the box beside an Added item to hide or show that row in the sequencer. Hidden rows keep their effects.

### The Added List Menu

Right-click in the Added list for more options.

| Item | What it does |
|---|---|
| **Undo** | Undoes the last change to the list |
| **Hide All** / **Show All** | Hides or shows every row |
| **Hide Unused** | Hides rows that have no effects |
| **Remove Unused** | Removes items with no effects from the view |
| **Select Unused** / **Select Used** / **Select All** | Selects items in the list |
| **Sort** | Reorders the models (see below) |

The **Sort** submenu offers **By Name**, **By Name But Groups At Top**, **By Name But Groups At Top by Size**, **By Name But Groups At Top by Node Count**, **By Controller/Port But Groups At Top**, **By Controller/Port But Groups At Top by Size**, **By Start Channel But Groups At Top**, **By Start Channel But Groups At Top by Size**, **The Same as Current Master View** (custom views only), **By Type**, **Models Under This Group** (when a group is right-clicked) and **Bubble Up Groups**.

> [!TIP]
> If a view contains model groups, the sequencer shows the groups. Double-click a group's row heading to show or hide the models in it.

### Timing Tracks in Views

Timing tracks are listed in views too. A timing track you create is added to the current view and the Master View; to put the sequence's timing tracks in every view, right-click a timing track and choose **Add Timing Tracks to All Views**. Imported timing tracks are added to all views.

- **Hide All Timing Tracks** (Master View only) hides every timing track.
- **Show All Timing Tracks** is offered from any view, on both the timing track menu and the model row menu, whenever a timing track is hidden.

### Filtering the Sequencer Rows

The search button beside the **View:** drop-down (**Show sequencer prop filter**, default key **Ctrl+F**) shows a **Filter props...** box. As you type, only the model rows whose names match stay in the grid (timing tracks are not filtered), so you can find a prop in a large show. The box uses the same matching as the [Layout model filter](Layout-Tab-Layout#filter-the-model-list): words in any order, separators optional, `*` and `?` wildcards, and `/pattern/` for a regular expression.

![The prop filter with Arch typed: only the Arches group and Arch 1 to Arch 4 remain under the timing tracks](images/sequencer/prop-filter.png)

> [!IMPORTANT]
> Don't press **Enter**: the rows are filtered as you type. **Enter**, **Escape**, the box's clear button, or clicking the search button again all hide the box *and* clear the filter, so every row comes back. Leave the box open while you work on the filtered rows.

The filter is not saved with the sequence.

> [!NOTE]
> Older sequences could save the filter. Rows hidden that way stay hidden until you show them again in the Display Elements window.

### Views Elsewhere in xLights

- **Find Possible Source Effects** on the effect grid's right-click menu works in any view. If a result is on a model that is not in the current view, xLights switches to the Master View to show it.
- In the [Import Effects](Menus-Import#import-effects) mapping dialog, right-click the mapping list and choose **Edit Display Elements...** to add models to the sequence while mapping. Both mapping lists can be sorted with **Sort by Name** or **Sort by Master View** from the same menu, and the dialog can show a preview of the vendor's model next to yours for comparison.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/layout/ViewsModelsPanel.cpp, src-ui-wx/sequencer/RowHeading.cpp, MainSequencer.cpp, tabSequencer.cpp, EffectsGrid.cpp, src-ui-wx/import_export/xLightsImportChannelMapDialog.cpp, app-shell/KeyBindings.cpp, xLightsMain.cpp, README.txt); originally from manual chapters/chapter-four-sequencer/views.md -->
