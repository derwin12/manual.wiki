# Services

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Services**

The **Services** page is where you turn on and set up the AI services xLights can use. Once a service is enabled and configured, xLights can use it to generate colour palettes, generate images (for example for the Pictures effect), help map models when importing effects, and turn sung vocals into lyrics.

![Preferences > Services page](images/menus/preferences-services.png)

## Supported Services

Each service is a category in the property grid. What each one can do:

| Service | Color Palette | Images | Mapping | Speech to Text | Settings |
|---|---|---|---|---|---|
| **ChatGPT** | Yes | Yes | | | **Bearer Token**, **Model**, **Image Model** |
| **Claude** | Yes | | Yes | | **API Key**, **Model** |
| **ollama** | Yes | | | | **Host**, **Port**, **Https**, **Model** |
| **Gemini** | | Yes | | | **API Key**, **Model** |
| **Generic OpenAI Client** | Yes | Yes | | Yes | **Base URL**, **API Key**, **Completion Model**, **Image Model**, **Transcribe Model** |
| **Apple Intelligence** | Yes (macOS 26+) | Yes (macOS 15.4+) | | Yes | *(no keys needed)* |
| **OpenVINO (local)** | | Yes | | Yes | **Inference Device**, model folders, image size and steps. Only in builds that include OpenVINO |

ChatGPT, Claude, ollama and the Generic OpenAI Client also offer a **Prompt** feature, used for general text requests such as model mapping.

* **Generic OpenAI Client** works with any local or remote service that implements the OpenAI v1 API; point **Base URL** at it.
* **ollama** runs models on your own computer (or another on your network) through Ollama; no key is needed.
* **Apple Intelligence** only appears on Apple Silicon Macs, and runs on the Mac itself.

Additional services can be supplied as plug-ins in an `ai_plugins` folder next to the xLights program; they appear in the list automatically.

## Configuring a Service

For each service:

* Tick the **Enable** box for each feature you want that service to handle, for example **Enable Color Palette** or **Enable Images**. You can use one service for palettes and another for images.
* Enter the **API Key** or **Bearer Token** for hosted services. It is shown masked.
* Choose the **Model** to use (and **Image Model** where offered).

### Model Lists

ChatGPT, the Generic OpenAI Client and ollama fetch the list of available models from the server and show **Model** as a drop-down, so you can pick a model rather than typing its name. The list is fetched again when you change the key, address or port. The AI image generation dialog has a model picker too.

## Testing a Service

At the bottom of the page, choose an enabled service from **Select Service** and click **Test**. xLights reports **Service ... is valid** if the service answered, or shows the error it returned. If the service isn't fully configured yet, you are told which settings to check.

## What the Services Are Used For

| Feature | Where you use it |
|---|---|
| **Color Palette** | **Generate Palette** on the Colors panel's palette menu creates a palette from a text description |
| **Images** | **Tools › Generate AI Image**, the **AI Generate...** button on the Pictures effect, **AI Generate...** on the **Media** tab of [Sequence Settings](Sequence-Settings#media), and **Generate AI Image for Phrase...** on a lyric phrase's right-click menu (see [Timing Tracks](Timing-Tracks#creating-and-editing-marks)). |
| **Mapping** | Helps auto-map models in **Import › Import Effects** |
| **Speech to Text** | **AI Speech 2 Lyrics** on a timing track's right-click menu (in a sequence with audio) turns the vocals into lyrics |

When more than one service is enabled for a feature, you choose between them:

- **Generate Color Palette** has an **AI Service** drop-down above the **Song** / **Free Form** description.
- For images, xLights asks you to **Choose AI Image Generator** before the **Generate Image** dialog opens.

### The Generate Image Dialog

Type a **Prompt**, set any **Options** the service offers (for example the model and size), and click **Generate**. Before using the image you can change it:

| Button | What it does |
|---|---|
| **Resize** | Sets a new **Width** and **Height** in pixels, with a **Scaling Type** of **Normal**, **Bilinear**, **Bicubic**, **Box Average** or **Crop/Border** |
| **Crop** | Drag a rectangle on the image, then click **Crop** to keep only that part |
| **Reset** | Goes back to the image as generated |

**Size:** shows the current pixel size, so you can match the image to your matrix or model. **Save** writes the image to a file; when the dialog is opened from the Pictures effect or Sequence Settings the button is **Use Image** and puts the image straight into the effect or sequence.

> [!NOTE]
> Which features are available depends on the services you have enabled and on your platform. If no service is enabled for a feature, its menu items and buttons are hidden or report that no service is configured.

> [!TIP]
> The **API Port** on the [Output](Preferences-Output) page is a different thing: it lets AI tools outside xLights (through its MCP server) drive xLights, rather than xLights calling an AI service. See [Automation](Automation). On iPad that is **Settings › Automation** (off by default).

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/preferences/ServicesPanel.cpp, src-ui-wx/sequencer/EffectsGrid.cpp, src-core/ai/ServiceManager.cpp, src-core/ai/chatGPT.cpp, src-core/ai/claude.cpp, src-core/ai/gemini.cpp, src-core/ai/ollama.cpp, src-core/ai/GenericClient.cpp, src-core/ai/AppleIntelligence.cpp, src-core/ai/OpenVINOService.cpp, src-core/ai/aiType.h, src-ui-wx/ai/AIImageDialog.cpp, src-ui-wx/ai/AIColorPaletteDialog.cpp, src-ui-wx/effectpanels/PicturesPanel.cpp); originally from manual chapters/chapter-five-menus/file/settings/services.md -->
