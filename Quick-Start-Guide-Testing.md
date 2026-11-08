# Testing

[Quick Start Guide](Quick-Start-Guide) › **Testing**

If you have lights connected to a controller, you can test them straight from xLights, before or after you sequence. The computer must be able to reach the controller over the network (or USB for a serial controller).

## 1. Send the Setup to the Controller

For controllers xLights can configure (Falcon, FPP-based capes and hats, PixLite, Genius, HinksPix, WLED and others), upload the ports and models first so the controller matches xLights.

1. Open the **Layout** tab and click the **Controllers** page.
2. Select your controller.
3. Click **Upload Output**. If xLights asks you to confirm anything, such as replacing the controller's existing settings, click **Yes**.
4. When it has finished, the status bar at the bottom of the window shows a message such as *Falcon Output Upload Complete.*

![Controller Properties with the Upload Output button](images/controllers/controller-properties-ethernet.png)

> [!NOTE]
> By default **Upload Output** sends both the inputs (universes) and the outputs (ports). A separate **Upload Input** button only appears when **Link controller upload** in [Preferences › Other](Preferences-Other) is set to *None*; then click **Upload Input** first.

If your controller isn't one xLights can configure, set its ports and universes up in the controller's own web page (**Open** opens it) to match xLights.

## 2. Test the Lights

1. Choose **Tools › Test**. The **Test Lights** window opens.
2. Make sure **Output to lights** at the top is ticked.
3. On the left, tick what to test. On the **Controllers** tab tick your controller to test all of its channels, or expand it to pick a port or a model. The **Model Groups**, **Models**, **Model** and **Outputs** tabs let you choose in other ways.
4. On the right, pick a test:
   - **RGB** tab, **Function** **Background Only**: then move the **Background Color** sliders to light every selected pixel in that colour.
   - **Chase** on the same tab runs one pixel along the lights, which is good for checking the wiring order.
   - **RGB Cycle** tab, **A-B-C**: steps the lights through red, green and blue, which shows whether the colour order is right.
5. Close the window when you have finished. The lights stop.

![Test Lights window](images/menus/test-lights.png)

See [Test](Tools-Test) for every test function, how to check the colour order, and saving test selections; and [Controller Settings › Uploading](Controllers-Settings#uploading) for more on uploading.

> [!TIP]
> When your show is ready, use [FPP Connect](Tools-FPP-Connect) to copy your sequences to Falcon Player so the show can run without the computer.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/app-shell/TabSetup.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/setup/PixelTestDialog.cpp) and the Controllers-Tab, Controllers-Settings and Tools-Test pages; originally from manual chapters/chapter-two-quick-start-guide/testing.md -->
