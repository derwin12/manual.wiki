# Download/Import Models

[Layout Tab](Layout-Tab) › **Download/Import Models**

## Download/Import Models

The **Download** and **Import Custom** buttons are in the row of model buttons above the Layout preview.

<!-- SCREENSHOT: right end of the model button row, with the Download and Import Custom buttons highlighted -->

## Import Custom

Use **Import Custom** to add a model from an `.xmodel` file (for example one made with **Export xLights Model**, or one from a vendor's website).

1. Click the **Import Custom** button.
2. Click on the preview and drag out a box, then release. This marks where the model goes.
3. Choose the `.xmodel` file.

<!-- SCREENSHOT: a model just imported with Import Custom, selected in the preview -->

The imported model is the same model type it was exported as. If the `.xmodel` file contains a Custom model, the imported model is also a Custom model.

A single `.xmodel` file can contain more than one model, so several models can be exported and imported together. When such a file is imported, the models keep their positions relative to one another.

## Download

Use **Download** to add a model from a vendor's catalog.

1. Click the **Download** button.
2. Click on the preview and drag out a box, then release. This marks where the model goes.
3. In the dialog, pick the model and click **Insert Model**.

<!-- SCREENSHOT: vendor model download dialog with the vendor/category tree, the "Filter models..." box, a selected model with its picture and the Insert Model button -->

| Part of the dialog | What it does |
|---|---|
| **Filter models...** | Narrows the vendor/category/model tree to matching models |
| Model tree | Vendors, their categories and models. You can select several models to download them at once |
| Vendor details | The vendor's website, Facebook and other links |
| **Don't download this vendors list of models** | Stops this vendor's catalog being downloaded |
| **Insert Model** | Adds the selected model(s) to the layout |

> [!NOTE]
> Models are provided by the vendors, not by xLights. They are free to use in your layout, but the designs are copyrighted and not licensed for recreation or public distribution.

> [!NOTE]
> If a model is incorrect or missing, please contact the vendor. The catalog is filled by vendors that support the xLights project.

## Import from Another Layout

To copy models from another show, right-click the preview and choose **Import Previews/Models/Groups/Viewpoints**, then pick that show's `xlights_rgbeffects.xml` file.

<!-- SCREENSHOT: "Import Previews, Models and Viewpoints" dialog with the tree of previews, models, groups and viewpoints, the filter box and "Include empty model groups" -->

- Tick the previews, models, groups and viewpoints to import. A filter box helps find them, and right-clicking the tree offers **Select All Model Groups**.
- **Include empty model groups** also imports groups that are empty in the other show.
- Previews that do not exist yet in your show are created.
- You can choose which of your groups the imported models are added to.
- If the other layout has a **Ruler**, imported model sizes are scaled to match your layout's ruler so they arrive at a realistic size.

**Import LOR S5 Models/Groups** on the same menu imports from a Light-O-Rama S5 preview.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/import_export/VendorModelDialog.cpp, src-ui-wx/model/ImportPreviewsModelsDialog.cpp); originally from manual chapters/chapter-four-tabs/download-import-models.md -->
