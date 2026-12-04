# Pictures Effect

[Built-in Effects](Built-in-Effects) › **Pictures**

![Effect-Pictures settings](images/effect-pictures.png)

Displays a still image, animated GIF or SVG drawing on the model, with movement, scaling, wrapping and transparency controls.

## Choosing the image

The top of the panel shows a preview of the current image (animated for GIFs) and its file name, with three buttons:

- **Select...** opens the media picker, where you choose an image already used by the sequence or add a new one. Supported files are GIF, JPG/JPEG, PNG, WebP, BMP and SVG. SVG images are drawn sharp at the model's size rather than scaled from a bitmap.
- **AI Generate...** creates an image with an AI image service (set one up in [Services](Preferences-Services)) and uses it.
  You can also right-click a lyric phrase and choose **Generate AI Image for Phrase...** to add a Pictures effect with an image generated from the phrase, timed to it (see [Timing Tracks](Timing-Tracks#creating-and-editing-marks)).
- The **X** button clears the image.

Images can be stored inside the `.xsq` (embedded) or referenced from disk, and are managed on the [Media tab of Sequence Settings](Sequence-Settings#media). They are loaded once when the sequence opens and cached for rendering.

When you select an image that is larger than the model in both directions while Scaling is No Scaling, xLights sets Scaling to **Scale To Fit** for you.

## Parameters

The settings under the image are followed by four tabs: **Start Position** (X-axis Center, Wrap X, Y-axis Center), **End Position** (X-axis Center, Y-axis Center), **Start Scale** and **End Scale** (one Scaling slider each). Each position tab shows its two centers as an X/Y center control.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Movement | dropdown | none, left, right, up, down, up-left, down-left, up-right, down-right, peekaboo, wiggle, zoom in, peekaboo 90, peekaboo 180, peekaboo 270, flag wave, up once, down once, vector, tile-left, tile-right, tile-down, tile-up | How the image moves across the model: scrolling, peekaboo pop-ins, wiggle, zoom, flag wave, single-pass moves, vector (from the Start Position to the End Position) and tiling modes (default none) |
| Movement Speed | slider | 0.0-20.0 | How fast the image moves in the chosen direction (default 1.0) |
| Frame Rate Adj | slider | 0.0-20.0 | Playback speed multiplier for animated GIF frames; above 1.0 speeds the animation up, below 1.0 slows it down (default 1.0) |
| Offsets In Pixels | checkbox | true/false | The X-axis/Y-axis Center values are read as pixel counts instead of percentages of the model size (default off) |
| Scaling | dropdown | No Scaling, Scale To Fit, Scale Keep Aspect Ratio, Scale Keep Aspect Ratio Crop | How the image is resized to the model: No Scaling uses the image's own pixel size, Scale To Fit stretches it to fill, and the Keep Aspect Ratio options keep its proportions, with or without cropping (default No Scaling) |
| Shimmer | checkbox | true/false | The image flickers on and off on alternate frames (default off) |
| Loop Animated GIF | checkbox | true/false | An animated GIF starts again from its first frame after the last one, looping for the whole effect (default off) |
| Suppress GIF Background | checkbox | true/false | Treats an animated GIF's background color as transparent so the effects underneath show through (default on) |
| X-axis Center | slider | -100 to 100 | **Start Position tab:** horizontal offset of the image's start position, as a percentage of the model width (or pixels with Offsets In Pixels). **End Position tab:** horizontal offset of the end position, used by the vector movement (default 0) |
| Wrap X | checkbox | true/false | **Start Position tab:** the image wraps around horizontally, so pixels that scroll off one side come back on the other (default off) |
| Y-axis Center | slider | -100 to 100 | **Start Position tab:** vertical offset of the image's start position, as a percentage of the model height (or pixels with Offsets In Pixels). **End Position tab:** vertical offset of the end position, used by the vector movement (default 0) |
| Scaling | slider | 0-1000 | **Start Scale tab:** size of the image at the start of the effect, as a percentage (100 = original size). **End Scale tab:** size at the end; the image changes smoothly from the start size to the end size (default 100) |

Under the checkboxes, a **Transparent Black** checkbox with a threshold slider (0-300) makes image pixels at or below that brightness transparent, so dark backgrounds disappear.

The End Position tab's X-axis Center and Y-axis Center are only enabled when Movement is **vector**. The Start Position centers support [value curves](Value-Curves).

## Tips

Use "vector" Movement with the Start Position and End Position tabs to move an image between two points, and the Start Scale and End Scale tabs to zoom it at the same time. Animated GIFs loop when "Loop Animated GIF" is on; turn off "Suppress GIF Background" if you want the GIF's own background color to show instead of the effects underneath.

If a sequence has animated GIFs placed as Video effects, **Check Media...** on the [Media tab](Sequence-Settings#media) offers to convert them into Pictures effects, which handle animated GIFs properly.

Pictures effects render quickly, even with large photos on small models in No Scaling mode, and sequences with hundreds of pictures open about twice as fast as in older versions.

Matrix faces in the [Faces effect](Effect-Faces) have the same movement, position and scaling controls as this effect.

## See Also

- [Sequence Settings](Sequence-Settings)
- [Video effect](Effect-Video)
- [Faces effect](Effect-Faces)
- [Shape effect](Effect-Shape)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (resources/effectmetadata/Pictures.json, src-core/effects/PicturesEffect.cpp, src-ui-wx/effectpanels/PicturesPanel.cpp, src-ui-wx/sequencer/EffectsGrid.cpp); originally generated from effectmetadata -->
