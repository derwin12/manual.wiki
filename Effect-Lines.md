# Lines Effect

[Built-in Effects](Built-in-Effects) › **Lines**

![Effect-Lines settings](images/effect-lines.png)


Draws one or more moving multi-segment lines whose points bounce off the model edges, with optional fading trails.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Lines | slider | 1-20 | Number of independent line objects drawn; each line uses the next palette color (default 2) |
| Points | slider | 2-6 | Number of control points per line; lines are drawn between consecutive points, so more points create multi-segment polylines (default 3) |
| Thickness | slider | 1-10 | Pixel width of each drawn line (default 1) |
| Speed | slider | 0.0-10.0 | How fast the line points move across the model; points bounce off the edges when they reach the boundary (default 1.0) |
| Trails | slider | 0-10 | Number of trailing afterimages left behind each line; 0 means no trails (default 0) |
| Fade Trails | checkbox | true/false | Older trail copies fade out progressively for a motion-blur look; when off, all trail copies are drawn at full opacity (default on) |

Thickness and Speed support [value curves](Value-Curves). Speed accepts fractional values (one decimal place), so slow, gentle movement is possible.

## Tips

Increase Points beyond 2 to turn simple straight lines into bouncing multi-segment polylines. Combine Trails with Fade Trails for a comet-like motion blur; leaving Fade Trails off keeps every trail copy fully opaque, which can look busy at higher Trails values.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Spirograph effect](Effect-Spirograph)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Lines.json, src-core/effects/LinesEffect.cpp); originally generated from effectmetadata -->
