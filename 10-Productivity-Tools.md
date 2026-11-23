*Below are the productivity tools in GRIME AI:*

- [Recipe Manager](#10.1)
- [Site Config Editor](#10.2)

## Recipe Manager

A **recipe** holds all the folders GRIME AI uses for one study site: where images and data are read from, where downloads are saved, and where outputs such as composite slices, videos, segmentation results and trained models are written. With a recipe for each site, you can switch sites by activating a different recipe instead of changing folder paths by hand.

Open the Recipe Manager from the **Productivity** menu: **Productivity → Recipe Manager…**

![](https://github.com/GRIME-Lab/GRIME-AI/wiki/graphics/GRIME-AI-Recipe-Manager.png)

### Recipes list

- The list on the left shows your recipes. The active recipe is marked with a star, and its name is shown under the list (*Active: <n>*). If you have not created a recipe yet, click **New Recipe** to start one.
- **New** opens a blank recipe in the form. It is not added to the list until you click **Add**.
- **Add** adds the new recipe to the list. It is available only while a new recipe is being created, and the recipe must have a name that no other recipe uses. The first recipe you add becomes the active recipe automatically. After that, use **Set Active**.
- **Duplicate** copies the selected recipe and names the copy *<n> copy*. This is a quick way to set up another site with the same folder layout.
- **Delete** deletes the selected recipe after you confirm. If it was the active recipe, the remaining recipe becomes active, or, when more than one remains, GRIME AI asks which one to make active (or to use no recipe). Hold **Ctrl** and **Alt** while clicking **Delete** to delete all recipes; GRIME AI asks you to confirm first.
- **Set Active** makes the selected recipe the active one, and its folders are applied immediately. Double-clicking a recipe in the list does the same.
- **Use No Recipe** keeps all your recipes but makes none of them active. GRIME AI goes back to its normal folder settings until a recipe is set active again.

### Recipe

- **Name**: the recipe's name, shown in the recipes list. Each recipe needs a name, and no two recipes can have the same name.
- **Root (site)**: the site's top-level folder. When you change the root, every folder that was inside the old root is moved to the same place inside the new root.
- **Auto-fill sub-folders from root**: when checked, any empty folder below is filled in as a subfolder of the root (see the table below).
- **Created** and **Modified**: when the recipe was created and last changed.
- **Reset**: sets every folder below back to its default subfolder of the root.

### Folders

Each folder has a **Browse** button to choose it. The table shows each folder's default subfolder of the root, which **Auto-fill sub-folders from root** and **Reset** use. **Image input** follows the **Test images** folder unless you set it to a different folder.

| Group            | Folder               | Auto-filled as       | What GRIME AI uses it for                                                                                                                                                                                                                                    |
| ---------------- | -------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Input folders    | Image input          | *<root>/test*        | The image folder in the Data Exploration window                                                                                                                                                                                                              |
|                  | Data input           | *<root>/data*        | Data files used by GRIME AI                                                                                                                                                                                                                                  |
| Output folders   | Composite slices     | *<root>/composites*  | Composite Slice images                                                                                                                                                                                                                                       |
|                  | Videos               | *<root>/Videos*      | Videos made with Create Video                                                                                                                                                                                                                                |
|                  | GIFs                 | *<root>/GIFs*        | GIFs made with Create GIF                                                                                                                                                                                                                                    |
|                  | Segmentation results | *<root>/predictions* | The output folder on the Segment Images tab                                                                                                                                                                                                                  |
|                  | Models               | *<root>/models*      | Trained models. Each model type gets its own subfolder, such as *sam2* or *segformer* (see [05 Model Building](https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building)). With no recipe active, models are saved in the normal GRIME AI models folder. |
| Downloads        | USGS                 | *<root>/usgs*        | The download folder on the USGS Sites tab                                                                                                                                                                                                                    |
|                  | NEON                 | *<root>/neon*        | The download folder on the NEON Sites tab                                                                                                                                                                                                                    |
|                  | PhenoCam             | *<root>/phenocam*    | The download folder on the PhenoCam Sites tab                                                                                                                                                                                                                |
| Machine Learning | Training images      | *<root>/train*       | The dataset folder on the Train Model tab                                                                                                                                                                                                                    |
|                  | Test images          | *<root>/test*        | Images held back from training, for testing the trained model                                                                                                                                                                                                |

### Saving

Click **Save** to save your recipes. Recipes are saved in the *Settings* folder of your *Documents/GRIME-AI* folder. While there are unsaved changes, the window title ends with *****. If you click **Close** with unsaved changes, GRIME AI asks whether to save them, discard them, or cancel and stay in the Recipe Manager.

### Changing a folder while a recipe is active

If you change the image folder in the Data Exploration window, or the training images folder on the Train Model tab, while a recipe is active, GRIME AI asks whether to update the recipe:

- **Update Recipe** saves the new folder in the recipe.
- **Just This Session** uses the new folder until GRIME AI is closed. The next time GRIME AI starts, the active recipe's folders are applied again.

## Site Config Editor

The **Site Config Editor** views and edits a training configuration file without opening the **ML Image Processing** window. It has the same training datasets, training label and training parameters as the **Train Model** tab (see [05 Model Building](https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building)), and can save the configuration under a new file name, for example to keep one configuration per study site or to prepare a configuration for a command-line training run.

Open it from the **Productivity** menu: **Productivity → Site Config Editor…**

![](https://github.com/GRIME-Lab/GRIME-AI/wiki/graphics/GRIME-AI-Site-Config-Editor.png)

### Configuration file

- The file being edited is shown at the top of the window. By default it is *site_config.json* in the *Settings* folder of your *Documents/GRIME-AI* folder, which is the file the Train Model tab uses.
- **Open...** opens a different configuration file.

### Training Datasets

- **Root folder**: the folder that holds your training image folders. Click **Browse** to choose it.
- **Available Training Folders** lists every folder under the root that holds an annotation file (*instances_default.json*) and all the images it lists. **Rescan** searches the root folder again.
- Use **Add**, **Add All**, **Remove** and **Remove All** to move folders between Available Training Folders and **Selected Training Folders**.
- As in the Train Model tab, the first selected folder is the reference dataset and is marked with a star. Every other selected folder is compared with it: a folder shown in black has the same labels, dark yellow means it is missing some labels, and red means a label ID conflicts with the reference dataset. Rest the mouse on a folder for details.
- **Training label**: the label the model will learn to segment. The line below it says whether the label is present in all the selected folders.

### Training Parameters

The training parameters are the same settings, with the same names, as on the Train Model tab's **Advanced** tab, followed by the **Blob Filter**, **Training Splits**, **YOLO** and **LoRA Hyperparameters** settings. See [05 Model Building](https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building) for what each one does. Settings that do not apply are grayed out, as on the Train Model tab: Overlay Interval unless Validation Overlays is set to every N epochs, the LR scheduler settings while LR Scheduler is off, and the LoRA settings while Use LoRA is off.

**Radius (fraction)** is the blob filter radius as a fraction of the image diagonal; the Train Model tab shows it in pixels. **Train (%)** and **Validation (%)** must add up to 100% or less.

The name in parentheses after each setting, such as *--epochs*, is the option that sets it from the command line (see [07 Command Line Interface (CLI)](https://github.com/GRIME-Lab/GRIME-AI/wiki/07-Command-Line-Interface-(CLI))).

### Saving

- **Save** writes your changes to the file shown at the top of the window. Settings in the file that the editor does not show are kept unchanged.
- **Save As...** saves the configuration under a new file name.
- If no training folders are selected, GRIME AI asks before saving, because the configuration cannot start a training run without them.

Changes saved to *site_config.json* appear on the Train Model tab the next time the **ML Image Processing** window is opened. The Train Model tab also saves its settings to the same file: clicking **Train** saves them, and settings changed during an ML Image Processing session are saved as well, so they are restored the next time the window is opened.
