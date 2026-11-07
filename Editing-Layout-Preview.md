# Editing Layout Preview

[Layout Tab](Layout-Tab) › **Editing Layout Preview**

## Editing Preview Layouts

The **Preview** dropdown above the layout lists the available previews, lets you switch between them, and lets you create new ones. To create a new preview, choose **&lt;Create New Preview&gt;**.

![The Preview dropdown](images/layout/preview-dropdown.png)

> [!NOTE]
> When would you create an extra preview? If you are on a corner block and want to sequence from two directions, if you have a very wide block and want to split it so everything does not become small, or if you are sequencing several houses in your street.

Enter a name for the preview and click OK. The names *Default*, *All Models* and *Unassigned*, and names already in use, are not allowed.

<!-- SCREENSHOT: "Create New Preview" name prompt -->

The new preview is created and selected. It starts with the same background image as the Default preview.

With nothing selected, the **Background Properties** pane lets you choose a different **Background Image** for this preview and set its **Fill**, **Brightness** and **Transparency**. **Width** and **Height** are not shown for your own previews; they use the size of the Default layout. Click **Save** to save. See [Objects › 2D Background Image](Layout-Tab-Objects#2d-background-image).

<!-- SCREENSHOT: a user-created preview selected, showing its Background Properties -->

Models and groups you create while this preview is selected are added to it. To move existing models to it, change their **Preview** setting (see [Model Settings › Preview](Model-Settings#preview)), or select several models and use **Bulk Edit** › **Preview**. For several groups, use **Bulk Edit Preview** on the Groups list right-click menu.

## Rename or Delete a Preview

Right-click the preview and choose **Rename this Preview** or **Delete this Preview**. These only appear for previews you created.

<!-- SCREENSHOT: preview right-click menu on a user preview, showing Delete this Preview and Rename this Preview -->

When a preview is deleted (after you confirm), all models assigned to it become *Unassigned* and need to be assigned to another preview. The Layout tab switches back to *Default*.

## Showing a Preview While Sequencing

Once you have your own previews, the **View** menu has a **Previews** submenu. Click a preview's name to show or hide it in its own window while sequencing. **Show All** shows or hides all of them.

<!-- SCREENSHOT: View > Previews submenu listing user previews and Show All -->

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-four-tabs/editing-layout-preview.md -->
