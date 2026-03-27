# wxWidgets Removal TODO — render, effects, utils, models

Goal: Make the render engine, effects, models, and utilities wx-free so a new UI can share them.

---

## 1. Cross-Cutting Patterns (address these first)

### 1a. `xLightsFrame` references throughout all directories
Nearly every directory references `xLightsFrame` for:
- **`CleanupFileLocations(xLightsFrame* frame)`** — used in RenderableEffect.h (base), BaseObject, Model, and 9 effects (ShapeEffect, TextEffect, SketchEffect, GlediatorEffect, PicturesEffect, RippleEffect, ShaderEffect, VideoEffect, VUMeterEffect). The frame is used to access the show directory and call file-move helpers. **Fix:** Replace with an interface/context object that provides show dir, media dirs, and file-move capability without coupling to the UI frame.
- **`xLightsFrame::CurrentDir`** — static member accessed from FacesEffect (papagayo config, face image validation) and models (ImageModel, ImageObject, MeshObject). Sequence-level effects are done (use SequenceMedia). **Fix:** Model-level media needs file resolution at model loading time, not through SequenceMedia.
- **`xLightsFrame::CurrentSeqXmlFile`** — accessed from RenderBuffer.cpp (GetMedia, GetHeaderInfo) and ValueCurve.cpp (warning messages). **Fix:** Pass sequence file reference through render context.
- **`xLightsApp::GetFrame()`** — called from RenderableEffect.cpp (adjustSettings SubModel buffer style migration), RenderCache.cpp (frame time), BaseObject.cpp (AddASAPWork), ModelScreenLocation.cpp (AddASAPWork), Model.cpp (house preview/camera). **Fix:** Replace with dependency injection or a non-UI service locator.
- **`xLightsFrame::IsCheckSequenceOptionDisabled()`** — called from SketchEffect.cpp, CustomModel.cpp. **Fix:** Pass config/options through context.
- **`xLightsFrame::FindNode()`** — called from FacesEffect.cpp for papagayo/corofaces preset lookup. **Fix:** Move to a utility function.

### 1b. `wxString` usage
- Replace with `std::string` everywhere in these directories.
- Key hotspots: ip_utils.cpp (12 occurrences), Curl.cpp/h (7 occurrences), MultiPointModel.cpp (3 wxString::Format calls), ShaderEffect.cpp (wxJSON parsing), ShapeEffect.cpp (2 wxString/wxUniChar), MetalSpiralsEffect.mm (1 wxString Contains call).
- Use `std::format` or `fmt::format` instead of `wxString::Format`.

### 1c. `ui/wxUtilities.h` includes
**Still included from:** RenderBuffer.cpp (`xlColorToWxColour`), Render.cpp (`ToStdString`, `Split`), SequenceFile.cpp (`DisplayError`, `FixFile`), SequenceElements.cpp (`DisplayError`, `Split`, `FixEffectFileParameter`), SequenceMedia.cpp (`GetExifOrientation`, `ApplyOrientation`), ValueCurve.cpp, plus effect files (VideoEffect, PianoEffect, GlediatorEffect, ShaderEffect, VUMeterEffect, RippleEffect).
**Fix:** These files have deeper wx dependencies (DisplayError with wxWindow*, xlColorToWxColour, GetExifOrientation/ApplyOrientation) that need abstraction interfaces before the include can be removed.

### 1d. Model-level media file resolution
Images/meshes for models (ImageModel, ImageObject, MeshObject) and face definition images (FacesEffect) are tied to the model, not the sequence. These still use `xLightsFrame::CurrentDir` and need file resolution at model loading time — not through SequenceMedia.

---

## 2. `xLights/render/` — Remaining wx Dependencies

### 2a. RenderBuffer.h/cpp — TextDrawingContext
The `RenderBuffer` class itself is mostly wx-free. All heavy wx usage is isolated in **`TextDrawingContext`** (RenderBuffer.h lines 89-129).

**RenderBuffer's remaining wx deps (minimal):**
- `xLightsFrame *frame` member — used to access `CurrentSeqXmlFile` for `GetMedia()` and `GetHeaderInfo()`. Fix via context object (see 1a).
- `TextDrawingContext*` return from `GetTextDrawingContext()` — callers use this for text/shape rendering.

**TextDrawingContext wx deps (all the heavy stuff):**
- **wx includes:** wx/colour.h, wx/dcclient.h, wx/dcmemory.h, wx/graphics.h, wx/image.h, wx/textfile.h
- **wx types:** wxImage, wxBitmap, wxMemoryDC, wxGraphicsContext, wxGraphicsFont, wxFont, wxFontInfo, wxPen, wxString, wxSize, wxDouble, wxArrayDouble, wxArrayInt
- **What it does:** Text measurement/drawing and image composition via wxDC/wxGraphicsContext.
- **Fix strategy:** Define an abstract interface in render/ and keep the wx implementation in ui/. Callers (TextEffect, ShapeEffect) would use the interface.

### 2b. Render.cpp (render orchestration, partially UI)
**wx types:** wxGauge, wxStaticText, wxMouseEvent, wxTimerEvent, wxCommandEvent
**wx functions:** CallAfter, wxYield, wxBell, IMPLEMENT_DYNAMIC_CLASS
**UI methods:** OnProgressBarDoubleClick, OnRenderStatusTimerTrigger, ExportModel — these are xLightsFrame member functions defined in this file.
**Fix strategy:**
- Move the xLightsFrame member functions (progress UI, export dialog) to a UI-layer file.
- Replace wxGauge progress reporting with a callback/observer interface.
- Replace wxYield with proper async signaling.

### 2c. SequenceFile.cpp (sequence loading)
**wx types:** wxDirDialog, wxMessageBox, wxArrayString, wxGetNumberFromUser
**Fix strategy:**
- Replace dialog calls with a UI callback interface (prompt for directory, show error, get number).
- Replace wxArrayString with std::vector<std::string>.

### 2d. Effect.h/cpp, EffectLayer.h/cpp, Element.h/cpp, SequenceElements.h/cpp
- Primarily `xLightsFrame*` parameter dependencies (see 1a).
- EffectLayer.cpp calls `xLightsApp::GetFrame()->RenderMainThreadEffects()` and `GetEffectManager()`.
- Effect.cpp calls `xLightsApp::GetFrame()->GetEffectTextFromWindows()` — this is UI-dependent.

### 2e. PixelBuffer.h/cpp
- `xLightsFrame* frame` member and constructor parameter.
- Fix via context object (see 1a).

### 2f. ValueCurve.cpp
- References `xLightsFrame::CurrentSeqXmlFile` (see 1a).
- Includes `ui/wxUtilities.h`.

### 2g. RenderCache.cpp
- Calls `xLightsApp::GetFrame()` to access sequence frame time (see 1a).

---

## 3. `xLights/effects/` — Remaining wx Dependencies

### 3a. Effect rendering files with wx type usage

**ShaderEffect.cpp** — HEAVIEST in effects:
- `#include <wx/wx.h>`, `<wx/config.h>`
- `ShaderGLCanvas(wxWindow *parent)` — GL canvas subclass
- Uses wxJSON library (`../../xSchedule/wxJSON/jsonreader.h`) — wxJSONReader, wxJSONValue
- `wxGLAttributes`, `wxGLContext`, `wxGLContextAttrs`, `wxMilliSleep()`
- **Fix:** Replace wxJSON with nlohmann/json or similar. Abstract GL canvas creation.

**TextEffect.h/cpp:**
- wxImage for text rendering cache, wxBitmap conversion
- `std::unordered_map<CachedTextInfo, wxImage*, ...> textCache`
- wxFontInfo usage
- **Fix:** Depends on RenderBuffer text abstraction (2a). Replace wxImage cache with xlImage.

**ShapeEffect.cpp:**
- `wxImage *i = buffer.GetTextDrawingContext()->FlushAndGetImage()` — wxImage
- `wxString(ch)`, `wxUniChar` — character to string conversion
- `wxFontInfo` member variable and parameters
- **Fix:** Depends on RenderBuffer abstraction (2a).

**MetalSpiralsEffect.mm:**
- `wxString(SettingsMap[...]).Contains("Active=TRUE")` — wxString for string search
- **Fix:** Replace with `std::string::find`.

### 3b. `xLightsFrame::CurrentDir` in effects
- FacesEffect.cpp: `parse_model` for papagayo config path, `CheckEffectSettings` for face image validation.
- MovingHeadEffect.cpp: commented-out debug code (negligible).
- **Fix:** These are model-level concerns, see 1d.

### 3c. `CleanupFileLocations(xLightsFrame*)` (see 1a)
Files: RenderableEffect.h (base), ShapeEffect, TextEffect, SketchEffect, GlediatorEffect, PicturesEffect, RippleEffect, ShaderEffect, VideoEffect, VUMeterEffect.

### 3d. Stale includes in RenderableEffect.cpp
RenderableEffect.cpp still includes `FanEffect.h`, `PinwheelEffect.h`, `SpiralsEffect.h` — these were only needed for pre-2020 migration constants and can be removed now.

### 3e. RenderableEffect.cpp adjustSettings
Base `adjustSettings` has post-2024.05 SubModel buffer style migration that calls `xLightsApp::GetFrame()->GetModel()`. Needs dependency injection (see 1a).

---

## 4. `xLights/utils/` — Remaining wx Dependencies

### 4a. ip_utils.cpp
**wx types:** wxString, wxRegEx, wxIPV4address, wxIPV6address
**wx functions:** wxIsMainThread(), wxMilliSleep()
**Fix:** Replace wxRegEx with std::regex. Replace wxIPV4address/wxIPV6address with platform socket APIs or lightweight IP parsing. Replace wxMilliSleep with std::this_thread::sleep_for. Replace wxIsMainThread with a custom thread check.

### 4b. Curl.h/cpp
**wx types:** wxString, wxProgressDialog, wxFile, wxFileName, wxURL, wxMemoryBuffer, wxChar
**wx functions:** wxYield(), wxString::Format()
**Fix:**
- Remove wxProgressDialog dependency — use a progress callback function instead.
- Replace wxFile with std::fstream or C file I/O.
- Replace wxFileName with std::filesystem::path.
- Replace wxURL with libcurl URL parsing.
- Replace wxMemoryBuffer with std::vector<uint8_t>.
- Replace wxString::Format with std::format/fmt::format.

### 4c. CurlManager.cpp
**wx types:** wxAppConsole (for app name)
**wx functions:** wxYieldIfNeeded()
**Fix:** Pass app name as config. Replace wxYieldIfNeeded with proper async patterns.

---

## 5. `xLights/models/` — Remaining wx Dependencies

### 5a. Model.cpp (HEAVIEST in models)
**wx includes:** wx/sstream.h, wx/mstream.h, wx/wfstream.h, wx/wx.h, wx/zipstrm.h, wx/progdlg.h
**wx types:** wxFileInputStream, wxZipInputStream, wxZipEntry, wxString, wxProgressDialog, wxMessageBox, wxFileSelector
**UI coupling:** xLightsApp::GetFrame(), GetModelManager().GetXLightsFrame(), wxCURSOR_DEFAULT
**Fix:**
- Replace wx stream/zip with miniz or libzip for ZIP handling.
- Replace wxFileSelector with UI callback.
- Replace wxMessageBox calls with UI callback.
- Replace wxProgressDialog parameter with progress callback.

### 5b. ModelManager.cpp
**wx types:** wxMessageDialog, wxMessageBox (4 dialog calls)
**Fix:** Replace dialogs with UI callbacks.

### 5c. ViewObjectManager.cpp
**wx types:** wxMessageBox (2 calls)
**Fix:** Replace with UI callback.

### 5d. CustomModel.cpp
**wx includes:** wx/wx.h
**wx types:** wxMessageBox
**UI coupling:** xLightsFrame::IsCheckSequenceOptionDisabled()
**Fix:** Replace with UI callback. Pass config through context.

### 5e. MeshObject.cpp
**wx types:** wxMessageBox, wxDirDialog
**Fix:** Replace with UI callbacks.

### 5f. MultiPointModel.cpp
**wx types:** wxString::Format (3 calls for coordinate formatting)
**Fix:** Replace with std::format or snprintf.

### 5g. TerrainObject.cpp
**wx types:** wxImage (for heightmap loading)
**Fix:** Replace with xlImage or stb_image.

### 5h. DMX/DmxServo.cpp, DMX/DmxServo3D.cpp
**wx types:** wxMessageBox (1 call each)
**Fix:** Replace with UI callback or logging.

### 5i. BaseObject.cpp, ModelScreenLocation.cpp
- Call `xLightsApp::GetFrame()->GetOutputModelManager()->AddASAPWork()` (see 1a).

---

## 6. Files to Move INTO These Directories

### Move to `render/`:
| File | Reason |
|------|--------|
| ColorCurve.h/cpp | Effect color curve serialization |
| DimmingCurve.h/cpp | Output dimming curves |

### Move to `utils/`:
| File | Reason |
|------|--------|
| Color.h/cpp | Core color type, belongs with xlPoint/xlRect/xlSize |
| UtilFunctions.h/cpp | Generic utilities (time formatting, MIDI, etc.) |
| UtilClasses.h/cpp | SettingValue and other data structures |
| Parallel.h/cpp | Thread pool for parallel rendering |
| JobPool.h/cpp | Job queue management |
| AudioManager.h/cpp | Audio decoding (non-UI) |
| CachedFileDownloader.h/cpp | HTTP download caching |
| TempFileManager.h/cpp | Temp file cleanup |
| FontManager.h/cpp | Font management |
| GitUtils.h/cpp | Git command wrappers |

---

## 7. Suggested Implementation Order

1. **Create abstraction interfaces** — RenderContext (replaces xLightsFrame* params), UICallbacks (replaces wxMessageBox/wxFileSelector/wxDirDialog), TextRenderer (replaces wxDC text ops), ProgressReporter (replaces wxProgressDialog/wxGauge).
2. **Quick wins** — Remove stale includes from RenderableEffect.cpp (3d). Replace MetalSpiralsEffect.mm wxString with std::string::find. Replace MultiPointModel wxString::Format with std::format.
3. **Remove `xLightsFrame::CurrentDir` static** — pass show directory through context. This unblocks model-level media cleanup.
4. **Remove `xLightsApp::GetFrame()` calls** — inject dependencies instead.
5. **Clean up `utils/`** — ip_utils, Curl, CurlManager are self-contained and can be converted independently.
6. **Clean up `models/`** — mostly wxMessageBox replacements after abstractions exist.
7. **Clean up `effects/`** — mostly CleanupFileLocations and remaining wx types after abstractions exist.
8. **Clean up `render/`** — RenderBuffer/TextDrawingContext is last because it's the hardest (2D graphics abstraction).
9. **Move files** from top-level xLights/ into appropriate subdirectories.
