# wxWidgets Removal TODO — render, effects, utils, models

Goal: Make the render engine, effects, models, and utilities wx-free so a new UI can share them.

---

## 1. Cross-Cutting Patterns (address these first)

### 1a. `xLightsFrame` references throughout all directories
Nearly every directory references `xLightsFrame` for:
- **`CleanupFileLocations(xLightsFrame* frame)`** — used in BaseObject, Model, and ~12 effects. The frame is used to access the show directory and call file-move helpers. **Fix:** Replace with an interface/context object that provides show dir, media dirs, and file-move capability without coupling to the UI frame.
- **`xLightsFrame::CurrentDir`** — static member accessed from effects (Faces, Glediator, Pictures, Ripple, Shape, Sketch, Video, VUMeter) and models (ImageModel, ImageObject, MeshObject). **Fix:** Route all media/extra file access through `SequenceMedia` (see 1e below).
- **`xLightsFrame::CurrentSeqXmlFile`** — accessed from RenderBuffer.cpp and ValueCurve.cpp. **Fix:** Pass sequence file reference through render context.
- **`xLightsApp::GetFrame()`** — called from EffectLayer.cpp, Effect.cpp, RenderCache.cpp, BaseObject.cpp, ModelScreenLocation.cpp, Model.cpp. **Fix:** Replace with dependency injection or a non-UI service locator.
- **`xLightsFrame::IsCheckSequenceOptionDisabled()`** — called from SketchEffect.cpp, CustomModel.cpp. **Fix:** Pass config/options through context.
- **`xLightsFrame::FindNode()`** — called from FacesEffect.cpp. **Fix:** Move to a utility function.

### 1b. `wxString` usage
- Replace with `std::string` everywhere in these directories.
- Key hotspots: ip_utils.cpp, Curl.cpp/h, MultiPointModel.cpp, ShaderEffect.cpp, ShapeEffect.cpp, TextEffect.cpp, MetalSpiralsEffect.mm.
- Use `std::format` or `fmt::format` instead of `wxString::Format`.

### 1c. `wxLogNull` suppression
- Used in PicturesEffect.cpp, FacesEffect.cpp, SketchEffect.cpp. **Fix:** Remove from the effect files, but first verify that `wxLogNull` exists in the UI layer where wxImages are loaded from files. If not, add it there before removing it from the effect layer.

### 1d. `ui/wxUtilities.h` includes
- Included from: RenderBuffer.cpp, Render.cpp, SequenceFile.cpp, SequenceElements.cpp, SequenceMedia.cpp, DataLayer.cpp, TextEffect.cpp, SketchEffect.cpp, ShapeEffect.cpp, plus several model files.
- **Fix:** Audit what's actually used from wxUtilities in each file and provide non-wx alternatives.

### 1e. Expand `SequenceMedia` to handle all media types
Currently `SequenceMedia` manages image caching/embedding (`ImageCacheEntry`). Expand it to be the single point of access for **all** media files needed by rendering — images, videos, shaders, text files, SVGs, Glediator files, etc. This eliminates `xLightsFrame::CurrentDir` usage from effects and models.

**What this replaces:** Every effect that currently does `IsFileInShowDir(xLightsFrame::CurrentDir, filename)` or resolves files via `FixFile()` would instead go through `SequenceMedia` to locate/cache/embed the file.

**Media types to support (sequence-level, via SequenceMedia):**
| Type | Used by |
|------|---------|
| Images (png, jpg, gif, webp) | PicturesEffect |
| Videos | VideoEffect |
| Shaders (.fs) | ShaderEffect |
| SVGs | ShapeEffect, RippleEffect, VUMeterEffect, SketchEffect |
| Glediator files | GlediatorEffect |
| Text files | TextEffect (text from file) |

**Model-level media (NOT sequence-specific, not via SequenceMedia):**
Images/meshes for models (ImageModel, ImageObject, MeshObject) and face definition images (FacesEffect) are tied to the model, not the sequence. These need file resolution at model loading time rather than through SequenceMedia. The same show-dir/media-dir path resolution and copy/embed enforcement should apply, but handled by the model loading layer instead.

**Architecture:**
- Generalize `ImageCacheEntry` or add parallel cache entry types for non-image media (videos, shaders, etc. don't need the same pixel caching but do need path resolution and embedding).
- `SequenceMedia` resolves files by searching show directory, configured media directories, and embedded data — replacing direct `FixFile()`/`CurrentDir` usage.
- Effects access media via `RenderBuffer::GetSequenceMedia()` (already exists).

**UI changes:**
- The "Images" tab in SequenceSettings becomes "Media", grouping entries by type (Images, Videos, Shaders, etc.).
- When invoked from a specific context (e.g., the PicturesEffect image picker), the media panel filters to show only the relevant type.
- Embed/extract operations work for all media types, not just images.

**Media location enforcement:**
- When a user selects a media file from outside the show directory or configured media directories, prompt to either copy it into one of those locations or embed it in the sequence. This is already done for images — extend the same behavior to all media types (videos, shaders, SVGs, meshes, etc.).
- Effects should only store paths relative to the show/media directories, never absolute paths to arbitrary locations.

**Implementation is similar to the existing embedded image work** — extend the pattern to cover additional file types with appropriate caching strategies per type.

---

## 2. `xLights/render/` — Remaining wx Dependencies

### 2a. RenderBuffer.h/cpp
The `RenderBuffer` class itself is mostly wx-free. All heavy wx usage (wxImage, wxBitmap, wxMemoryDC, wxGraphicsContext, wxFont, wxPen, wxBrush, etc.) is isolated in the **`TextDrawingContext`** class (lines 89-129 of RenderBuffer.h).

**RenderBuffer's remaining wx deps (minimal):**
- `xLightsFrame *frame` member (line 534) — used to access `CurrentSeqXmlFile` for `GetMedia()` and `GetHeaderInfo()`. Fix via context object (see 1a).
- `TextDrawingContext*` return from `GetTextDrawingContext()` — callers use this for text/shape rendering.

**TextDrawingContext wx deps (all the heavy stuff):**
- **wx includes:** wx/colour.h, wx/dcclient.h, wx/dcmemory.h, wx/graphics.h, wx/image.h, wx/textfile.h
- **wx types:** wxImage, wxBitmap, wxMemoryDC, wxGraphicsContext, wxGraphicsFont, wxFont, wxFontInfo, wxPen, wxString, wxSize, wxDouble, wxArrayDouble, wxArrayInt
- **What it does:** Text measurement/drawing and image composition via wxDC/wxGraphicsContext.
- **Fix strategy:** TextDrawingContext should be moved out of the render layer entirely — it's a wx-based implementation of text/2D drawing. Define an abstract interface in render/ and keep the wx implementation in ui/. Callers (TextEffect, ShapeEffect) would use the interface.

### 2b. Render.cpp (render orchestration, partially UI)
**wx types:** wxGauge, wxStaticText, wxMouseEvent, wxTimerEvent, wxCommandEvent
**wx functions:** CallAfter, wxYield, wxBell, IMPLEMENT_DYNAMIC_CLASS
**UI methods:** OnProgressBarDoubleClick, OnRenderStatusTimerTrigger, ExportModel — these are xLightsFrame member functions defined in this file.
**Fix strategy:**
- Move the xLightsFrame member functions (progress UI, export dialog) to a UI-layer file.
- Replace wxGauge progress reporting with a callback/observer interface.
- Replace wxYield with proper async signaling.
- Replace IMPLEMENT_DYNAMIC_CLASS with non-wx event mechanism.

### 2c. SequenceFile.cpp (sequence loading)
**wx types:** wxDirDialog, wxMessageBox, wxArrayString, wxGetNumberFromUser
**Fix strategy:**
- Replace dialog calls with a UI callback interface (prompt for directory, show error, get number).
- Replace wxArrayString with std::vector<std::string>.

### 2d. Effect.h/cpp, EffectLayer.h/cpp, Element.h/cpp, SequenceElements.h/cpp
- Primarily `xLightsFrame*` parameter dependencies (see 1a above).
- EffectLayer.cpp calls `xLightsApp::GetFrame()->RenderMainThreadEffects()` and `GetEffectManager()`.
- Effect.cpp calls `xLightsApp::GetFrame()->GetEffectTextFromWindows()` — this is UI-dependent.

### 2e. PixelBuffer.h/cpp
- `xLightsFrame* frame` member and constructor parameter.
- Fix via context object (see 1a).

### 2f. ValueCurve.cpp
- References `xLightsFrame::CurrentSeqXmlFile` (see 1a).

### 2g. RenderCache.cpp
- Calls `xLightsApp::GetFrame()` (see 1a).

---

## 3. `xLights/effects/` — Remaining wx Dependencies

### 3a. Effect rendering files with wx type usage

**ShaderEffect.cpp** — HEAVIEST in effects:
- `#include <wx/wx.h>`, `<wx/config.h>`
- `ShaderGLCanvas(wxWindow *parent)` — GL canvas subclass
- Uses wxJSON library (`../../xSchedule/wxJSON/jsonreader.h`)
- **Fix:** Replace wxJSON with nlohmann/json or similar. Abstract GL canvas creation.

**TextEffect.h/cpp:**
- wxImage for text rendering cache, wxBitmap conversion
- `std::unordered_map<CachedTextInfo, wxImage*, ...> textCache`
- wxFont bitmap access (`font->get_bitmap()`)
- **Fix:** Depends on RenderBuffer text abstraction (2a). Replace wxImage cache with xlImage.

**ShapeEffect.cpp:**
- `wxImage *i = buffer.GetTextDrawingContext()->FlushAndGetImage()` — wxImage
- `wxString(ch)` — character to string conversion
- **Fix:** Depends on RenderBuffer abstraction (2a).

**MetalSpiralsEffect.mm:**
- `wxString(SettingsMap[...]).Contains("Active=TRUE")` — wxString for string search
- **Fix:** Replace with `std::string::find`.

### 3b. `xLightsFrame::CurrentDir` access (see 1a)
Files: FacesEffect.cpp, GlediatorEffect.cpp, PicturesEffect.cpp, RippleEffect.cpp, ShapeEffect.cpp, SketchEffect.cpp, VideoEffect.cpp, VUMeterEffect.cpp

### 3c. `CleanupFileLocations(xLightsFrame*)` (see 1a)
Files: RenderableEffect.h (base), ShapeEffect, TextEffect, SketchEffect, GlediatorEffect, PicturesEffect, RippleEffect, ShaderEffect, VideoEffect, VUMeterEffect

### 3d. Panel files (LOW PRIORITY — these ARE UI code)
All *Panel.cpp files are expected to have wx deps. These will remain wx-dependent or be rewritten for the new UI. Not part of this cleanup.

---

## 4. `xLights/utils/` — Remaining wx Dependencies

### 4a. ip_utils.cpp
**wx types:** wxString, wxRegEx, wxIPV4address, wxIPV6address
**wx functions:** wxIsMainThread(), wxMilliSleep()
**Fix:** Replace wxRegEx with std::regex. Replace wxIPV4address/wxIPV6address with platform socket APIs or a lightweight IP parsing utility. Replace wxMilliSleep with std::this_thread::sleep_for. Replace wxIsMainThread with a custom thread check.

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

### 4d. Already wx-free (no work needed):
string_utils.h/cpp, AnimatedImage.h/cpp, xlImage.h/cpp, ThreadUtils.h, xlPoint.h, xlRect.h, xlSize.h, Base64.h, nanosvg_xl.h, CurlManager.h, CursorType.h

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
**wx types:** wxMessageDialog, wxMessageBox
**Fix:** Replace dialogs with UI callbacks.

### 5c. ViewObjectManager.cpp
**wx types:** wxMessageBox
**Fix:** Replace with UI callback.

### 5d. CustomModel.cpp
**wx includes:** wx/wx.h
**wx types:** wxMessageBox
**Fix:** Replace with UI callback.

### 5e. MeshObject.cpp
**wx types:** wxMessageBox, wxDirDialog
**Fix:** Replace with UI callbacks.

### 5f. MultiPointModel.cpp
**wx types:** wxString::Format
**Fix:** Replace with std::format or snprintf.

### 5g. TerrainObject.cpp
**wx types:** wxImage (for heightmap loading)
**Fix:** Replace with xlImage or stb_image.

### 5h. DMX/DmxServo.cpp, DMX/DmxServo3D.cpp
**wx types:** wxMessageBox
**Fix:** Replace with UI callback or logging.

### 5i. BaseObject.cpp, ModelScreenLocation.cpp
- Call `xLightsApp::GetFrame()` (see 1a).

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
2. **Remove `xLightsFrame::CurrentDir` static** — pass show directory through context. This unblocks most effect and model cleanup.
3. **Remove `xLightsApp::GetFrame()` calls** — inject dependencies instead.
4. **Clean up `utils/`** — ip_utils, Curl, CurlManager are self-contained and can be converted independently.
5. **Clean up `models/`** — mostly wxMessageBox replacements after abstractions exist.
6. **Clean up `effects/`** — mostly CurrentDir and CleanupFileLocations after abstractions exist.
7. **Clean up `render/`** — RenderBuffer is last because it's the hardest (2D graphics abstraction).
8. **Move files** from top-level xLights/ into appropriate subdirectories.
