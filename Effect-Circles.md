# Circles Effect

[Built-in Effects](Built-in-Effects) › **Circles**

![Effect-Circles settings](images/effect-circles.png)


Draws moving, bouncing, or radiating circles, with optional plasma blending and bubble motion.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Number of Circles | slider | 1-10 | Number of circles drawn on the model (in radial mode, the number of color rings) (default 3) |
| Size | slider | 1-20 | Radius of each circle (in radial mode, the thickness of the concentric rings) (default 5) |
| Speed | slider | 1-30 | How fast the circles move across the model (in radial mode, the speed of outward ring expansion) (default 10) |
| Bounce | checkbox | on/off | Circles bounce off the edges of the model instead of wrapping around |
| Radial | checkbox | on/off | Draws expanding concentric rings radiating outward from a center point, using alternating palette color bands |
| Plasma | checkbox | on/off | Uses a metaball algorithm so overlapping circle influence fields blend into smooth organic plasma-like shapes |
| Radial 3D | checkbox | on/off | Draws expanding concentric rings with a continuously cycling rainbow hue based on distance from center, for a 3D depth look |
| Bubbles | checkbox | on/off | Draws hollow circle outlines instead of filled circles and launches them upward at slightly random angles, simulating rising bubbles |
| Linear Fade | checkbox | on/off | Fades each circle from full brightness at the center to dark at the edge instead of a solid fill |
| X Center | slider | -50 to 50 | Shifts the center point of radial rings horizontally (default 0) |
| Y Center | slider | -50 to 50 | Shifts the center point of radial rings vertically (default 0) |

X Center and Y Center are only enabled when Radial or Radial 3D is checked. All five sliders support [value curves](Value-Curves).

## Tips

Enable Radial (or Radial 3D for a rainbow depth variant) to turn the effect into expanding concentric rings, and use X Center/Y Center to move the ring origin off-center. Combine Plasma with a higher Number of Circles for blended, organic shapes, or Bubbles with Linear Fade for a soft rising-bubble look.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Ripple Effect](Effect-Ripple)
- [Shockwave Effect](Effect-Shockwave)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Circles.json, src-core/effects/CirclesEffect.cpp); originally generated from effectmetadata -->
