# Download/Import Models

[Layout Tab](Layout-Tab) › **Download/Import Models**

## Download/Import Models

The **Download** and **Import Custom** buttons are in the row of model buttons above the Layout preview.

![Download, Import Custom and Add Object buttons](images/layout/toolbar-end.png)

## Import Custom

Use **Import Custom** to add a model from an `.xmodel` file (for example one made with **Export xLights Model**, or one from a vendor's website).

1. Click the **Import Custom** button.
2. Click on the preview and drag out a box, then release. This marks where the model goes.
3. Choose the `.xmodel` file.

![A Tree model just imported with Import Custom, selected in the preview](images/layout/import-custom-result.png)

The imported model is the same model type it was exported as. If the `.xmodel` file contains a Custom model, the imported model is also a Custom model.

A single `.xmodel` file can contain more than one model, so several models can be exported and imported together. When such a file is imported, the models keep their positions relative to one another, and any [Motion Parent](DMX-Model#models-that-follow-a-moving-part-motion-parent) links between them are kept even if the models are renamed on import. This is how a whole prop, such as a servo and the pixels that ride on it, is shared as one file: select all of its models and use **Export xLights Model** from the right-click menu.

An exported `.xmodel` also carries the files the model uses: the picture of an Image model, a Custom model's background image, DMX model images and 3D mesh (`.obj`) files with their materials and textures, and the images of matrix faces. The file can be shared on its own and still works on another computer. When you import it (including importing faces from an `.xmodel`), those files are put in the show folder's `modeldownload/<model name>` folder and the model points to them there. If that folder already holds different files of the same name, a new folder (`<model name>-2` and so on) is used, so nothing is overwritten.

## Download

Use **Download** to add a model from a vendor's catalog.

1. Click the **Download** button.
2. Click on the preview and drag out a box, then release. This marks where the model goes.
3. In the dialog, pick the model and click **Insert Model**.

![Vendor model download dialog](images/layout/vendor-download.png)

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

![The Import Previews, Models and Viewpoints dialog listing another show's previews and groups, with the filter box and Include empty model groups](images/layout/import-previews-models-viewpoints.png)

- Tick the previews, models, groups and viewpoints to import. A filter box helps find them, and right-clicking the tree offers **Select All Model Groups**.
- **Include empty model groups** also imports groups that are empty in the other show.
- Previews that do not exist yet in your show are created.
- You can choose which of your groups the imported models are added to.
- If the other layout has a **Ruler**, imported model sizes are scaled to match your layout's ruler so they arrive at a realistic size.

**Import LOR S5 Models/Groups** on the same menu imports from a Light-O-Rama S5 preview.

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-core/models/ModelManager.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/import_export/VendorModelDialog.cpp, src-ui-wx/model/ImportPreviewsModelsDialog.cpp, src-core/XmlSerializer/XModelFiles.cpp, src-ui-wx/model/ModelFacesPanel.cpp); originally from manual chapters/chapter-four-tabs/download-import-models.md -->
