# Faces Effect

[Built-in Effects](Built-in-Effects) › **Faces**

![Effect-Faces settings](images/effect-faces.png)


Drives singing-face models, mapping phonemes (fixed or from a timing track) and eye state onto the model's defined face nodes/images.

## Parameters

The panel starts with a **Mouth Movements** box, then Face Definition, an **Eyes** box (State, Blink Frequency, Blink Duration), the outline and singing options, a Transparent Black row, and the Matrix-face movement settings. The positioning settings sit on four tabs: **Start Position** (X-axis Center, Wrap X, Y-axis Center), **End Position** (X-axis Center, Y-axis Center), **Start Scale** (Scale Start) and **End Scale** (Scale End).

Two rows are custom controls:

- **Mouth Movements** - pick **Phoneme** and a fixed mouth shape (AI, E, FV, L, MBP, O, U, WQ, etc, rest, (off)), or pick **Timing Track** to drive the mouth automatically from the phoneme labels of a lyric timing track (only timing tracks with phrase/word/phoneme layers are listed).
- **Transparent Black** - a checkbox plus a threshold slider (0-300). When checked, face image pixels darker than the threshold are keyed out as transparent.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Face Definition | choice | (face definitions on the model) | Which face definition on the model to use; face definitions map phonemes to specific nodes or image files (default Default) |
| State | choice | Open, Closed, Auto, (off) | Eye state: Open keeps eyes always open, Closed keeps them shut, Auto adds periodic random blinking (blinks happen during rest or (off)), (off) disables eye rendering (default Auto) |
| Blink Frequency | choice | Slowest, Slow, Normal, Fast, Fastest | How often automatic blinks occur; only enabled when State is Auto (default Normal) |
| Blink Duration | choice | Short, Normal, Long, Longer | How long each automatic blink keeps the eyes closed; only enabled when State is Auto (default Normal) |
| Show outline | checkbox | on/off | Also draws the face outline nodes, using the defined outline node group |
| Suppress shimmer | checkbox | on/off | Prevents the shimmer animation on phoneme shapes defined with a shimmer suffix in the face definition |
| Use State as outline | choice | (states defined on the model) | Uses one of the model's state definitions as the face outline instead of the default outline; only enabled when Show outline is checked |
| Suppress when not singing | checkbox | on/off | Hides the entire face (including outline) during rest phonemes or when no phoneme is active; requires a Timing Track |
| Lead In/Out Frames | spin | 0-1000 | Frames to show the face before the first phoneme and after the last phoneme on the timing track; only enabled when Suppress when not singing is checked (default 0) |
| Fade during lead in/out | checkbox | on/off | Fades face brightness gradually during the lead-in/out frames instead of appearing/disappearing abruptly; only enabled when Suppress when not singing is checked |
| Movement | choice | none, left, right, up, down, up-left, down-left, up-right, down-right, peekaboo, wiggle, zoom in, peekaboo 90, peekaboo 180, peekaboo 270, flag wave, up once, down once, vector, tile-left, tile-right, tile-down, tile-up | Direction the face image moves across the model; Matrix faces only (default none) |
| Movement Speed | slider | 0.0-20.0 | How fast the face image moves in the chosen direction; Matrix faces only (default 1.0) |
| Frame Rate Adj | slider | 0.0-20.0 | Playback speed multiplier for animated GIF face images; above 1.0 speeds up the animation; Matrix faces only (default 1.0) |
| Offsets In Pixels | checkbox | on/off | Treats the X/Y center offsets as pixel counts instead of percentages of the model size; Matrix faces only |
| Scaling | choice | Default (from face), No Scaling, Scale To Fit, Scale Keep Aspect Ratio, Scale Keep Aspect Ratio Crop | How the face image is resized to fit a Matrix face; Default (from face) uses the scaling set on the face definition (default Default (from face)) |
| X-axis Center | slider | -100 to 100 | *Start Position tab.* Horizontal offset of the face image's starting position, as a percentage of model width; supports a value curve (default 0) |
| Wrap X | checkbox | on/off | *Start Position tab.* Wraps the image horizontally so pixels that scroll off one side reappear on the other; Matrix faces only |
| Y-axis Center | slider | -100 to 100 | *Start Position tab.* Vertical offset of the face image's starting position, as a percentage of model height; supports a value curve (default 0) |
| X-axis Center | slider | -100 to 100 | *End Position tab.* Horizontal offset of the ending position when Movement is vector (default 0) |
| Y-axis Center | slider | -100 to 100 | *End Position tab.* Vertical offset of the ending position when Movement is vector (default 0) |
| Scale Start | slider | 0-1000 | *Start Scale tab.* Scale of the face image at the start of the effect, as a percentage; 100 is original size (default 100) |
| Scale End | slider | 0-1000 | *End Scale tab.* Scale at the end of the effect; the image changes smoothly from Scale Start to this value (default 100) |

## Notes

- **Show outline** checked -> enables **Use State as outline**.
- **State** = Auto -> enables **Blink Frequency** and **Blink Duration**.
- **Suppress when not singing** checked -> enables **Lead In/Out Frames** and **Fade during lead in/out**.
- **Movement** = vector -> enables the **End Position** X-axis Center and Y-axis Center.
- Movement, Movement Speed, Frame Rate Adj, Offsets In Pixels, Scaling and the position/scale tabs only affect **Matrix** (image-based) faces. They work like the matching controls on the [Pictures effect](Effect-Pictures).

## Tips

Define face layouts in the model's Faces properties, mapping phonemes to nodes or images; see [Singing Faces](Singing-Faces). Use a lyric Timing Track with phoneme marks for automatic lip-sync instead of a single fixed Phoneme.

A Faces effect placed on a submodel lights only the nodes that belong to that submodel. Automatic eye blinks are calculated independently for each frame (since 2026.15) so Faces renders in parallel; blink timing can differ slightly from renders made with older releases. Faces on large matrix models renders much faster since 2026.17.

When importing LOR S5/S6 sequences, singing faces get lip-sync timing tracks built from their mouth shapes (one per voice), and each face can be mapped onto a model as a Faces effect driven by that track.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Singing Faces](Singing-Faces)
- [Timing Tracks](Timing-Tracks)
- [State Effect](Effect-State)
- [Pictures Effect](Effect-Pictures)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Faces.json, src-core/effects/FacesEffect.cpp, src-ui-wx/effectpanels/FacesPanel.cpp); originally generated from effectmetadata -->
