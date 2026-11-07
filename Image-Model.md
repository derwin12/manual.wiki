# Image Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Image Model**

![Image Model](images/manual/image-641.png)

The Image model shows a picture of a prop, lit according to the model's channel values. Use it for props you cannot show as dots of light, such as blow molds, inflatables and incandescent cut-outs or wire-frames. Load a photo or drawing of the prop and xLights brightens and dims the picture as the prop is sequenced.

With a **Single Color** string type the picture is shown in its own colours and its brightness follows the channel. With an RGB string type the picture is turned into a greyscale image and tinted with the colour being sent, so it can show colour changes as well.

![Properties of an Image model](images/layout/model-properties-image.png)

## Settings

These are the Image-specific settings. Name, start channel, controller connection, string type and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Image** | The picture of the prop. Image files: png, bmp, jpg, gif, jpeg, webp. |
| **Off Brightness** | How bright the picture is drawn when the channel is off, so the prop stays visible on the layout. 0-200; for example 10 keeps a dim picture showing. |
| **Read White As Alpha** | For grey pixels (equal red, green and blue), uses the pixel's brightness as its transparency: black becomes fully transparent and white fully opaque. Useful for a picture of lights on a black background. |

> [!NOTE]
> **Faces**, **Dimming Curves**, **States**, **Strand/Node Names**, **SubModels**, **Pixel Size**, **Pixel Style** and **Black Transparency** do not apply to Image models and are greyed out.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/ImagePropertyAdapter.cpp, src-core/models/ImageModel.cpp); originally from manual chapters/chapter-four-tabs/models/image-model.md -->
