# Adding Word to User Dictionary

[Sequencer Tab](Sequencer-Tab) › [Singing Faces](Singing-Faces) › **Adding Word to User Dictionary**

When xLights breaks words down into phonemes for [Singing Faces](Singing-Faces), it looks each word up in its dictionaries. If a word is not there (a name, a made-up "cartoony" word, an unusual spelling), no phonemes appear under it. You fix this by adding the word to your **user dictionary**.

## How the Dictionaries Work

xLights loads three dictionaries, in this order:

| File | Contents |
|---|---|
| `standard_dictionary` | The main word list, supplied with xLights |
| `extended_dictionary` | Extra words, supplied with xLights |
| `user_dictionary` | Your own words. Loaded last, so its entries override the other two |

Each file is looked for first in your **show folder**, then in the `dictionaries` folder that comes with xLights. A `user_dictionary` in your show folder is used instead of the one supplied with xLights, and is not overwritten when you update xLights.

A fourth file, `phoneme_mapping`, turns the dictionary's CMU phonemes into the ten mouth shapes the [Faces effect](Effect-Faces) uses. For example `B` and `M` become **MBP**, `F` becomes **FV**, `L` becomes **L**, `AO1` becomes **O**, and `EH1` becomes **E**.

## Using the User Lyric Dictionary Dialog

The easiest way to add words is **Tools › User Lyric Dictionary**, which opens the **Edit User Lyric Dictionary** dialog. See also [Tools](Menus-Tools#user-lyric-dictionary).

![Adding HONKEY to the user lyric dictionary, copied from HONK KEY](images/sequencer/user-lyric-dictionary.png)

| Control | What it does |
|---|---|
| **Add Word** (first box) | The new word |
| **Copy From** | One or more existing words, separated by spaces, that sound like the new word. Their phonemes are shown in the box to the right |
| **Add** | Adds the new word with the copied phonemes to the list |
| **Edit Word** grid | Your user words, with a **Word** and a **Phonemes** column. Edit the phonemes directly in the grid |
| **Delete Row** | Deletes the selected rows (after confirmation) |
| **OK** | Checks every entry and saves the dictionary |
| **Cancel** | Closes without saving |

For example, to add *honkey* type `honkey` in the first box and `honk key` in **Copy From**, then click **Add**.

- Words are stored in capitals.
- If the word is already in your user dictionary you are told so. If it is in the main dictionaries you are asked whether to override it.
- When you click **OK**, every row must have phonemes, and every phoneme must be one xLights knows; otherwise you see *Invalid Phonemes for:* followed by the word.
- The dictionary is saved as `user_dictionary` in your show folder.

Once the word is in the dictionary, right-click it on the lyric track and choose **Breakdown Word** to add its phonemes.

## Editing the User Dictionary File by Hand

> [!WARNING]
> This is an advanced method. Use the dialog above unless you have a lot of words to add.

`user_dictionary` is a plain text file you can edit with any text editor, such as Notepad or Notepad++. Close xLights first. If there is no `user_dictionary` in your show folder, copy the one from the xLights `dictionaries` folder there and edit that copy.

Lines starting with `##` are comments. Each entry is on its own line: the word, then its CMU phonemes, separated by spaces or tabs. For example:

```
WOWZA  W AW1 Z AH0
```

The phonemes must be CMU-style phonemes (as used by the CMU Pronouncing Dictionary), not the mouth shapes.

### Getting Phonemes for Many Words

The [CMU lexicon tool](http://www.speech.cs.cmu.edu/tools/lextool.html) can generate phonemes for a list of words.

1. Make a text file with the missing words, one per line. Split hyphenated words such as *screa-um* into separate words (*screa* and *um*).
2. Open the lexicon tool page, click **Choose File**, pick your file, and click **Compile**.

   ![](images/manual/pasted-image-0-22.png)

3. On the results page, follow the link to the output files and open the one ending in `.dict`. It lists each word with its phonemes.

   ![](images/manual/pasted-image-0-25.png)

4. Copy the lines into your `user_dictionary` and save it.

To check a single word, use the online [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict). If it reports the word is not in the dictionary, use the lexicon tool above to generate it.

Restart xLights, open your sequence, and right-click each newly added word and choose **Breakdown Word**.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/LyricUserDictDialog.cpp, src-core/lyrics/PhonemeDictionary.cpp, src-ui-wx/xLightsMain.cpp, resources/dictionaries/user_dictionary, resources/dictionaries/phoneme_mapping); originally from manual chapters/chapter-four-sequencer/singing-faces/adding-word-to-user-dictionary.md -->
