# Label Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Label Model**

The Label model is a line of text placed on the layout. It is not meant to drive lights: use it to annotate your layout, mark areas of the display, or put readable names next to other models. The text is drawn centred in the model's box. A new Label shows the text "Label" in white at font size 14.

<!-- SCREENSHOT: Label model on the layout next to other props, with its Model Properties grid -->

## Settings

These are the Label-specific settings. Name, preview and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Label Text** | The text to show. |
| **Font Size** | Size of the text. 8-40. |
| **Text Color** | Colour of the text. |

> [!NOTE]
> **Faces**, **Dimming Curves**, **States**, **Strand/Node Names**, **SubModels**, **Pixel Size**, **Pixel Style** and **Black Transparency** do not apply to Label models and are greyed out. Check Sequence skips Label models in its channel checks.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/LabelPropertyAdapter.cpp, src-core/models/LabelModel.cpp, src-core/models/ModelManager.cpp, src-core/diagnostics/SequenceChecker.cpp); originally from manual chapters/chapter-four-tabs/models/label-model.md -->
