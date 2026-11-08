# Shader Effect

[Built-in Effects](Built-in-Effects) › **Shader**

![Effect-Shader settings](images/effect-shader.png)


Renders a GLSL fragment shader (an ISF-style `.fs` file, often adapted from ShaderToy) as the effect, with a live animated preview and controls generated from the shader's own inputs.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Lead in frames | slider | 0-1000 | Number of frames to pre-render before the effect starts, so time-based shaders reach the desired visual state right at the beginning of the effect. |
| Offset X | slider | -100 to 100 | Horizontal offset (%) of the shader viewport. Only has an effect for shaders that use `iResolution` / coordinate uniforms. Supports a value curve. |
| Offset Y | slider | -100 to 100 | Vertical offset (%) of the shader viewport. Only has an effect for shaders that use `iResolution` / coordinate uniforms. Supports a value curve. |
| Zoom | slider | -100 to 100 | Zoom level for the shader output: positive zooms in, negative zooms out, 0 is native scale. Only has an effect for shaders that use `iResolution` / coordinate uniforms. Supports a value curve. |

The panel also has three controls that are not plain settings:

- **Shader file** (top of the panel): **Select...** picks a `.fs` file, the red **X** clears it, and **Download** opens a dialog for downloading shaders. An animated preview and the file name are shown once a shader is chosen. The file is loaded before any other setting so the shader's inputs are known when the effect is opened.
- **Time Speed** (between Lead in frames and Offset X): a slider from -10.00 to 10.00 (default 1.00) that scales how fast shader time runs; negative values run time backwards. Supports a value curve.
- **Shader parameters** (below Zoom): a set of controls built from the inputs declared in the selected `.fs` file, rebuilt whenever the file changes. Float inputs become sliders with a value curve, inputs with a list of values become dropdowns, bool inputs become checkboxes, event inputs become dropdowns listing the sequence's timing tracks, and 2D point inputs become a pair of X/Y sliders with value curves. Color inputs have no control; they take the effect's palette colors in order. Each control's label, range and default come from the shader file.

## Tips

Shaders written for ShaderToy can often be adapted with minor edits. The Offset X/Y and Zoom controls only do anything if the shader itself reads the coordinate/resolution uniforms; a shader that ignores them looks the same whatever they are set to. Use **Lead in frames** to skip past an unwanted start-up transient in time-based shaders.

If a shader fails to compile, xLights shows a warning naming the file and the effect renders as solid yellow; the xLights log has the compiler details.

Shaders render natively on Metal (macOS/iPad) and Vulkan (Windows/Linux), falling back to OpenGL when those are unavailable. On macOS/iPad, setting the environment variable `XL_NO_NATIVE_SHADER=1` forces the OpenGL path if a shader looks different on Metal.

A shader file can be embedded in the sequence (see the [Media tab of Sequence Settings](Sequence-Settings#media)). If you edit the `.fs` file on disk after embedding it, right-click it in the Media tab and choose **Re-embed from Disk** to refresh the embedded copy. On iPad, dropping a shader file onto the effects grid creates a Shader effect at that spot.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Sequence Settings](Sequence-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Shader.json, src-core/effects/ShaderEffect.cpp, src-ui-wx/effectpanels/ShaderPanel.cpp); originally generated from effectmetadata -->
