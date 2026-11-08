# Sketch Effect

[Built-in Effects](Built-in-Effects) › **Sketch**

![Effect-Sketch settings](images/effect-sketch.png)


Draws a user-defined bezier sketch (created in the Effect Assist panel) onto the display, progressively or with simple motion-graphics-style animation.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Opacity | slider | 0-255 | Opacity of the background tracing image shown in the Effect Assist panel while sketching. Reference image only — does not affect rendered output. |
| Draw Percentage | slider | 0-100 | Percentage of the effect duration over which the sketch progressively draws on; the rest of the duration shows the fully drawn sketch. Disabled when Motion is enabled. |
| Thickness | slider | 1-25 | Line thickness in pixels used when drawing the sketch. |
| Motion | checkbox | true/false | When enabled, the full sketch is drawn over the entire effect duration but only a percentage of it is rendered at any given time, producing a simple motion-graphics look. |
| Motion Percentage | slider | 1-100 | Percentage of the sketch rendered at any given time. Only used when Motion is enabled. |

The top of the panel shows a short explanation of the effect with links to demo videos, a read-only display of the current sketch definition, and a background image picker. The background image is only a tracing reference shown in the Effect Assist window (at the **Opacity** above); it is never rendered.

The sketch itself is drawn and edited in the [Effect Assist](View-Windows#effect-assist) window: click to add points, **Shift** toggles the segment type (line, one-point curve, two-point curve), **Esc** ends the current path, **Space** closes it, and **Delete** removes a point or segment; the mouse wheel and middle button zoom and pan. The **Paths** list there shows each path with an optional description: select one or more paths to delete them (the **Delete** key works too), reorder them with the Move Up/Move Down buttons, and type a label in the path description box. Right-click a path for Reverse, Delete, Move Up/Down and Move to Top/Bottom. Sketches can be saved to and loaded from `.xsketch` files. On iPad, a touch editor in the panel lets you drag endpoints and Bezier handles, add line segments, or start a new disconnected path.

When **Motion** is checked, **Motion Percentage** is enabled and **Draw Percentage** is disabled. Draw Percentage, Thickness and Motion Percentage support [value curves](Value-Curves).

Sketch effects in LOR S5/S6 sequences (such as drawn singing faces) are imported as SVG [Pictures](Effect-Pictures) effects rather than as Sketch effects.

## Tips

Open the Effect Assist window to draw or edit the sketch; there is no way to set the path from the settings panel alone. Paths are drawn in list order, so reorder them to change which part of the sketch appears first. Use Draw Percentage for a "being drawn" reveal, or enable Motion with a smaller Motion Percentage to make a short segment travel along the full path.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Effect Assist window](View-Windows#effect-assist)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Pictures Effect](Effect-Pictures)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Sketch.json, src-core/effects/SketchEffect.cpp, src-ui-wx/effectpanels/assist/SketchAssistPanel.cpp); originally generated from effectmetadata -->
