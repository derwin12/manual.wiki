# xLights Model Migration: 2026.03 → 2026.04

## Major Refactoring Summary

The 2026.04 release includes a **breaking API change** for model XML attributes. The generic `parm1/parm2/parm3` pattern has been replaced with **typed member variables** and **explicit getter/setter methods**.

---

## Migration Table: parm→Member Variable Mapping

### ArchesModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numArches` | `_numArches` | Number of arches |
| `parm2` | `nodesPerArch` | `_nodesPerArch` | Nodes per arch |
| `parm3` | `lightsPerNode` | `_lightsPerNode` | Lights per node |
| `ZigZag` | `zigzag` | `_zigzag` | Boolean flag |
| `Hollow` | `hollow` | `_hollow` | Hollow percentage |
| `Gap` | `gap` | `_gap` | Gap between arches (only if non-zero) |
| `Arc` | `arc` | `_arc` | Arc angle (degrees) |

**Migration Tool:** `ReadAttrWithParmFallback(node, XmlNodeKeys::NumArchesAttribute, XmlNodeKeys::Parm1Attribute, "1")`

---

### CandyCaneModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numCanes` | `_numCanes` | Number of candy canes |
| `parm2` | `nodesPerCane` | `_nodesPerCane` | Nodes per cane |
| `parm3` | `lightsPerNode` | `_lightsPerNode` | Lights per node |
| `CandyCaneReverse` | `reverse` | `_reverse` | Reverse direction |
| `CandyCaneSticks` | `sticks` | `_sticks` | Stick configuration |
| `AlternateNodes` | `alternateNodes` | `_alternateNodes` | Alternate pattern |
| `CandyCaneHeight` | `caneheight` | `_caneheight` | Cane height |
| `CandyCaneSkew` | REMOVED | - | Converted to screen location angle |

---

### CircleModel ⚠️ **BUG: centerPercent Lost**

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `nodesPerString` | `_nodesPerString` | Nodes per string |
| `parm3` | REMOVED | - | Replaced by layer sizes |
| `InsideOut` | `insideOut` | `_insideOut` | Inside-out orientation |
| `circleSizes` | REMOVED | - | Replaced by `layerSizes` |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |
| **`centerPercent`** | **NOT READ** | **`_centerPercent`** | **⚠️ BUG: Member exists but not serialized** |

**Critical Bug:** CircleModel's `_centerPercent` member variable exists but is **NOT being read** in `DeserializeCircle()` and **NOT being written** in `Visit()`. This causes data loss for Circle models with non-default centerPercent values.

---

### CubeModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `cubeWidth` | `_cubeWidth` | Cube width |
| `parm2` | `cubeHeight` | `_cubeHeight` | Cube height |
| `parm3` | `cubeDepth` | `_cubeDepth` | Cube depth |
| `Depth` | REMOVED | - | Merged into `_cubeDepth` |
| `Start` | `cubeStart` | `_cubeStart` | Start offset (only if non-empty) |
| `Style` | `cubeStyle` | `_cubeStyle` | Cube style (only if non-empty) |
| `StrandPerLine` | `strandStyle` | `_strandStyle` | Strand style (only if non-empty) |
| `StrandPerLayer` | `strandPerLayer` | `_strandPerLayer` | Strand per layer (only if true) |

---

### CustomModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `customWidth` | `_customWidth` | Custom width |
| `parm2` | `customHeight` | `_customHeight` | Custom height |
| `Depth` | REMOVED | - | Merged into `_depth` |
| `customStrings` | `strings` | `_strings` | Number of strings (only if non-empty) |
| `customBkgImage` | `custom_background` | `_custom_background` | Background image (only if non-empty) |
| `modelBrightness` | `lightness` | `_lightness` | Lightness value (only if non-zero) |

---

### ImageModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `Image` | `imageFile` | `_imageFile` | Image file path |
| `WhiteAsAlpha` | `whiteAsAlpha` | `_whiteAsAlpha` | White as alpha |
| `OffBrightness` | `offBrightness` | `_offBrightness` | Off brightness |
| `ModelBrightness` | `onBrightness` | `_onBrightness` | On brightness |

---

### IciclesModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `lightsPerString` | `_lightsPerString` | Lights per string |
| `DropPattern` | `dropPatternString` | `_dropPatternString` | Drop pattern string |
| `AlternateNodes` | `alternateNodes` | `_alternateNodes` | Alternate pattern |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### MatrixModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `nodesPerString` | `_nodesPerString` | Nodes per string |
| `parm3` | `strandsPerString` | `_strandsPerString` | Strands per string |
| `MatrixStyle` | `vMatrix` | `_vMatrix` | Vertical matrix |
| `AlternateNodes` | `alternateNodes` | `_alternateNodes` | Alternate pattern |
| `NoZig` | `noZigZag` | `_noZigZag` | No zigzag |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### ModelGroup

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `centreDefined` | `centreDefined` | `m_centreDefined` | Center defined flag |
| `centrex` | `xCentreOffset` | `m_xCentreOffset` | X center offset (only if non-zero) |
| `centrey` | `yCentreOffset` | `m_yCentreOffset` | Y center offset (only if non-zero) |
| `DefaultCamera` | `defaultCamera` | `m_defaultCamera` | Default camera |
| `LayerSizes` | `layerSizes` | `m_layerSizes` | Layer sizes |
| `ModelNames` | `models` | `m_baseModels` | Base models list |

---

### MultiPointModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `multiStrings` | REMOVED | - | Replaced by screen location |
| `numPoints` | REMOVED | - | Replaced by screen location |
| `pointData` | REMOVED | - | Replaced by screen location |
| `layerSizes` | `layerSizes` | `m_layerSizes` | Layer sizes |

**Note:** MultiPointModel no longer uses direct parm values. All configuration is now handled through `MultiPointScreenLocation`.

---

### SingleLineModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `nodesPerString` | `_nodesPerString` | Nodes per string |
| `parm3` | `lightsPerNode` | `_lightsPerNode` | Lights per node |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### SphereModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `startLatitude` | `_startLatitude` | Start latitude |
| `parm2` | `endLatitude` | `_endLatitude` | End latitude |
| `parm3` | `sphereDegrees` | `_sphereDegrees` | Sphere degrees |
| `Degrees` | REMOVED | - | Merged into `_sphereDegrees` |
| `AlternateNodes` | `alternateNodes` | `_alternateNodes` | Alternate pattern |
| `NoZig` | REMOVED | - | Replaced by screen location |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### SpinnerModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of spinner strings |
| `parm2` | `nodesPerArm` | `_nodesPerArm` | Nodes per arm |
| `parm3` | `armsPerString` | `_armsPerString` | Arms per string |
| `Hollow` | `hollow` | `_hollow` | Hollow percentage |
| `StartAngle` | `startAngle` | `_startAngle` | Start angle |
| `Arc` | `arc` | `_arc` | Arc angle |
| `ZigZag` | `zigzag` | `_zigzag` | Zigzag pattern |
| `Alternate` | `alternate` | `_alternate` | Alternate pattern |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### StarModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `nodesPerString` | `_nodesPerString` | Nodes per string |
| `parm3` | `starPoints` | `_starPoints` | Star points |
| `StarStartLocation` | `starStartLocation` | `_starStartLocation` | Star start location |
| `starRatio` | `starRatio` | `_starRatio` | Star ratio |
| `StarCenterPercent` | `starCenterPercent` | `_innerPercent` | Star center percent |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |
| `StarSizes` | REMOVED | - | Replaced by `layerSizes` |

---

### PolyLineModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `lightsPerNode` | `_lightsPerNode` | Lights per node |
| `parm2` | `nodesPerString` | `_totalLightCount` | Total light count |
| `parm3` | `polyStrings` | `_strings` | Number of strings |
| `DropPattern` | `dropPatternString` | `_dropPatternString` | Drop pattern string |
| `AlternateNodes` | `alternateNodes` | `_alternateNodes` | Alternate pattern |
| `ModelHeight` | `modelHeight` | `_height` | Model height |
| `Seg1-SegN` | `Seg1-SegN` | `_polyLineSizes[]` | Segment sizes (only if !autoDistribute) |
| `Corner1-CornerN` | `Corner1-CornerN` | `_polyCorner[]` | Corner settings |
| `PolyNode1-PolyNodeN` | `PolyNode1-PolyNodeN` | `_polyLineSizes[]` | Individual node sizes |
| `PolySegsExpanded` | `segsExpanded` | `_segsCollapsed` | Segments expanded flag |

**Note:** PolyLineModel uses `PolyPointScreenLocation` for complex multi-point configurations. Segment sizes, corner settings, and individual node sizes are serialized dynamically based on model state.

---

### StringModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `numStrings` | `_numStrings` | Number of strings |
| `parm2` | `nodesPerString` | `_nodesPerString` | Nodes per string |
| `Dir` | REMOVED | - | Replaced by screen location |
| `StartSide` | REMOVED | - | Replaced by screen location |

---

### TreeModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `treeType` | `_treeType` | Tree type |
| `parm2` | `treeDegrees` | `_degrees` | Tree degrees |
| `parm3` | `treeRotation` | `_rotation` | Tree rotation |
| `TreeDegrees` | REMOVED | - | Merged into `_degrees` |
| `TreeRotation` | REMOVED | - | Merged into `_rotation` |
| `TreeSpiralRotations` | `treeSpiralRotations` | `_spiralRotations` | Spiral rotations |
| `TreeBottomTopRatio` | `treeBottomTopRatio` | `_botTopRatio` | Bottom-top ratio |
| `TreePerspective` | `treePerspective` | `_perspective` | Perspective |
| `AlternateNodes` | `exportFirstStrand` | `_firstStrand` | First strand (adjusted -1) |
| `NoZig` | REMOVED | - | Replaced by screen location |
| `StrandDir` | REMOVED | - | Replaced by screen location |
| `exportFirstStrand` | REMOVED | - | Replaced by screen location |

---

### WindowFrameModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `parm1` | `topNodes` | `_topNodes` | Top nodes count |
| `parm2` | `sideNodes` | `_sideNodes` | Side nodes count |
| `parm3` | `bottomNodes` | `_bottomNodes` | Bottom nodes count |
| `WFStartLocation` | REMOVED | - | Replaced by screen location |
| `Rotation` | `rotation` | `_rotation` | Rotation angle |

---

### WholeHouseModel

| 2026.03 Attr | 2026.04 Attr | 04 Member Variable | Notes |
|--------------|--------------|-------------------|-------|
| `WholeHouseData` | REMOVED | - | **Model removed in 2026.04** |
| `Width` | REMOVED | - | Model removed |
| `Height` | REMOVED | - | Model removed |

**Note:** WholeHouseModel has been **removed** from 2026.04. Users should migrate to alternative models.

---

## Critical Bug: CircleModel centerPercent Not Serialized

### Problem

The `CircleModel` class in 2026.04 has a `_centerPercent` member variable that controls the inner circle size, but:

1. **Not Read:** `XmlDeserializingModelFactory::DeserializeCircle()` does NOT read `centerPercent` from XML
2. **Not Written:** `BaseSerializingVisitor::Visit(CircleModel&)` does NOT write `centerPercent` to XML

### Evidence

**CircleModel.h (lines 40-41, 56):**
```cpp
[[nodiscard]] int GetCenterPercent() const { return _centerPercent; }
void SetCenterPercent(int val) { _centerPercent = val; }
int _centerPercent = 0;
```

**XmlDeserializingModelFactory.cpp (lines 510-530) - MISSING centerPercent read:**
```cpp
Model* XmlDeserializingModelFactory::DeserializeCircle(...) {
    CircleModel* model = new CircleModel(xlights->AllModels);
    CommonDeserializeSteps(model, node, xlights, importing);
    model->SetNumCircleStrings(ReadAttrWithParmFallback(...));
    model->SetCircleNodesPerString(ReadAttrWithParmFallback(...));
     // ... layer sizes, insideOut ...
     // MISSING: model->SetCenterPercent(...)
    model->Setup();
    return model;
}
```

**BaseSerializingVisitor.cpp (lines 660-672) - MISSING centerPercent write:**
```cpp
void BaseSerializingVisitor::Visit(const CircleModel& model) {
    AttrCollector attrs;
    CommonVisitSteps(model, attrs);
    attrs.Add(XmlNodeKeys::NumStringsAttribute, ...);
    attrs.Add(XmlNodeKeys::NodesPerStringAttribute, ...);
    AddBoxedScreenLocationAttributes(model, attrs);
    attrs.Add(XmlNodeKeys::InsideOutAttribute, ...);
    attrs.Add(XmlNodeKeys::LayerSizesAttribute, ...);
     // MISSING: attrs.Add(XmlNodeKeys::CircleCenterPercentAttribute, ...);
    WriteOpenTag(...);
    WriteCloseTag();
}
```

### Impact

- Circle models with non-default `centerPercent` values will **lose this setting** when saved and reloaded
- Existing sequences with Circle models that have custom centerPercent will have that value ignored
- New Circle models created in 2026.04 cannot persist their centerPercent value

### Fix Required

1. Add `CircleCenterPercentAttribute = "centerPercent"` to `XmlNodeKeys.h`
2. Add `model->SetCenterPercent(...)` to `DeserializeCircle()`
3. Add `attrs.Add(XmlNodeKeys::CircleCenterPercentAttribute, ...)` to `CircleModel::Visit()`

---

## DMX Models

DMX models **do NOT use the parm1/parm2/parm3 pattern** in either 2026.03 or 2026.04. They use named attributes throughout.

### DMX Models Summary

| Model | 2026.03 Attrs | 2026.04 Attrs | Changes |
|-------|---------------|---------------|---------|
| DmxFloodArea | DmxFixture, base DmxModel | DmxFixture, base DmxModel | None |
| DmxFloodlight | DmxFixture, base DmxModel | DmxFixture, base DmxModel | None |
| DmxGeneral | DmxFixture, base DmxModel | DmxFixture, base DmxModel | None |
| DmxMovingHead | DmxFixture, DmxStyle, HideBody, PanMotor, TiltMotor | Same | None |
| DmxMovingHeadAdv | DmxFixture, PanMotor, TiltMotor, BaseMesh, YokeMesh, HeadMesh | Same | None |
| DmxServo | DmxFixture, NumServos, Bits16, Brightness, Transparency, Servo/StaticImage/MotionImage | Same | None |
| DmxServo3d | DmxFixture, NumServos, NumStatic, NumMotion, Bits16, Brightness, Linkage, Servo/StaticMesh/MotionMesh | Same | None |
| DmxSkull | DmxFixture, DmxEyeBrtChannel, HasJaw/Pan/Tilt/Nod/EyeUD/EyeLR/Color, Bits16, MeshOnly, Orient settings, Servos, Meshes | Same | None |

**Note:** All DMX models have been stable with no parm1/parm2/parm3 migration needed.

---

## Summary Statistics

| Metric | 2026.03 | 2026.04 | Change |
|--------|---------|---------|--------|
| Models with parm1/parm2/parm3 | 14 | 0 | **-14** |
| Models using named attributes | 0 | 15 | **+15** |
| Models removed | - | 1 (WholeHouseModel) | **-1** |
| Models with ScreenLocation | 7 | 10 | **+3** |
| Models with serialization bugs | N/A | 1 (CircleModel) | **-1** |

---

## Migration Path

For existing `.xsq` sequence files:

```xml
<!-- 2026.03 format -->
<model name="Arches" ModelStartChannel="1" parm1="3" parm2="10" parm3="1" ZigZag="1" Hollow="70" Gap="0" Arc="180" />

<!-- 2026.04 format -->
<model name="Arches" ModelStartChannel="1" numArches="3" nodesPerArch="10" lightsPerNode="1" zigzag="1" hollow="70" gap="0" arc="180" />
```

### Backward Compatibility

The 2026.04 migration code uses `ReadAttrWithParmFallback()` to provide backward compatibility:

```cpp
model->SetNumArches(ReadAttrWithParmFallback(node, XmlNodeKeys::NumArchesAttribute, XmlNodeKeys::Parm1Attribute, "1"));
```

This reads the new attribute first, then falls back to the old `parm1` if not present.
