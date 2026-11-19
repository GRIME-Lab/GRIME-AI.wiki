<p><em>Below are the productivity tools in GRIME AI:</em></p>
<ul>
<li><a href="#10.1">Recipe Manager</a></li>
<li><a href="#10.2">Site Config Editor</a></li>
</ul>

<a id="10.1"></a><h2>Recipe Manager</h2>
<p>A <strong>recipe</strong> holds all the folders GRIME AI uses for one study site: where images and data are read from, where downloads are saved, and where outputs such as composite slices, videos, segmentation results and trained models are written. With a recipe for each site, you can switch sites by activating a different recipe instead of changing folder paths by hand.</p>
<p>Open the Recipe Manager from the <strong>Productivity</strong> menu: <strong>Productivity &rarr; Recipe Manager&hellip;</strong></p>
<img src="graphics/GRIME-AI-Recipe-Manager.png" width="70%">

<h3>Recipes list</h3>
<ul>
<li>The list on the left shows your recipes. The active recipe is marked with a star, and its name is shown under the list (<em>Active: &lt;name&gt;</em>). If you have not created a recipe yet, click <strong>New Recipe</strong> to start one.</li>
<li><strong>New</strong> opens a blank recipe in the form. It is not added to the list until you click <strong>Add</strong>.</li>
<li><strong>Add</strong> adds the new recipe to the list. It is available only while a new recipe is being created, and the recipe must have a name that no other recipe uses. The first recipe you add becomes the active recipe automatically. After that, use <strong>Set Active</strong>.</li>
<li><strong>Duplicate</strong> copies the selected recipe and names the copy <em>&lt;name&gt; copy</em>. This is a quick way to set up another site with the same folder layout.</li>
<li><strong>Delete</strong> deletes the selected recipe after you confirm. If it was the active recipe, the remaining recipe becomes active, or, when more than one remains, GRIME AI asks which one to make active (or to use no recipe). Hold <strong>Ctrl</strong> and <strong>Alt</strong> while clicking <strong>Delete</strong> to delete all recipes; GRIME AI asks you to confirm first.</li>
<li><strong>Set Active</strong> makes the selected recipe the active one, and its folders are applied immediately. Double-clicking a recipe in the list does the same.</li>
<li><strong>Use No Recipe</strong> keeps all your recipes but makes none of them active. GRIME AI goes back to its normal folder settings until a recipe is set active again.</li>
</ul>

<h3>Recipe</h3>
<ul>
<li><strong>Name</strong>: the recipe's name, shown in the recipes list. Each recipe needs a name, and no two recipes can have the same name.</li>
<li><strong>Root (site)</strong>: the site's top-level folder. When you change the root, every folder that was inside the old root is moved to the same place inside the new root.</li>
<li><strong>Auto-fill sub-folders from root</strong>: when checked, any empty folder below is filled in as a subfolder of the root (see the table below).</li>
<li><strong>Created</strong> and <strong>Modified</strong>: when the recipe was created and last changed.</li>
<li><strong>Reset</strong>: sets every folder below back to its default subfolder of the root.</li>
</ul>

<h3>Folders</h3>
<p>Each folder has a <strong>Browse</strong> button to choose it. The table shows each folder's default subfolder of the root, which <strong>Auto-fill sub-folders from root</strong> and <strong>Reset</strong> use. <strong>Image input</strong> follows the <strong>Test images</strong> folder unless you set it to a different folder.</p>
<table>
<tr><th>Group</th><th>Folder</th><th>Auto-filled as</th><th>What GRIME AI uses it for</th></tr>
<tr><td rowspan="2">Input folders</td><td>Image input</td><td><em>&lt;root&gt;/test</em></td><td>The image folder in the Data Exploration window</td></tr>
<tr><td>Data input</td><td><em>&lt;root&gt;/data</em></td><td>Data files used by GRIME AI</td></tr>
<tr><td rowspan="5">Output folders</td><td>Composite slices</td><td><em>&lt;root&gt;/composites</em></td><td>Composite Slice images</td></tr>
<tr><td>Videos</td><td><em>&lt;root&gt;/Videos</em></td><td>Videos made with Create Video</td></tr>
<tr><td>GIFs</td><td><em>&lt;root&gt;/GIFs</em></td><td>GIFs made with Create GIF</td></tr>
<tr><td>Segmentation results</td><td><em>&lt;root&gt;/predictions</em></td><td>The output folder on the Segment Images tab</td></tr>
<tr><td>Models</td><td><em>&lt;root&gt;/models</em></td><td>Trained models. Each model type gets its own subfolder, such as <em>sam2</em> or <em>segformer</em> (see <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building">05 Model Building</a>). With no recipe active, models are saved in the normal GRIME AI models folder.</td></tr>
<tr><td rowspan="3">Downloads</td><td>USGS</td><td><em>&lt;root&gt;/usgs</em></td><td>The download folder on the USGS Sites tab</td></tr>
<tr><td>NEON</td><td><em>&lt;root&gt;/neon</em></td><td>The download folder on the NEON Sites tab</td></tr>
<tr><td>PhenoCam</td><td><em>&lt;root&gt;/phenocam</em></td><td>The download folder on the PhenoCam Sites tab</td></tr>
<tr><td rowspan="2">Machine Learning</td><td>Training images</td><td><em>&lt;root&gt;/train</em></td><td>The dataset folder on the Train Model tab</td></tr>
<tr><td>Test images</td><td><em>&lt;root&gt;/test</em></td><td>Images held back from training, for testing the trained model</td></tr>
</table>
<h3>Saving</h3>
<p>Click <strong>Save</strong> to save your recipes. Recipes are saved in the <em>Settings</em> folder of your <em>Documents/GRIME-AI</em> folder. While there are unsaved changes, the window title ends with <strong>*</strong>. If you click <strong>Close</strong> with unsaved changes, GRIME AI asks whether to save them, discard them, or cancel and stay in the Recipe Manager.</p>

<h3>Changing a folder while a recipe is active</h3>
<p>If you change the image folder in the Data Exploration window, or the training images folder on the Train Model tab, while a recipe is active, GRIME AI asks whether to update the recipe:</p>
<ul>
<li><strong>Update Recipe</strong> saves the new folder in the recipe.</li>
<li><strong>Just This Session</strong> uses the new folder until GRIME AI is closed. The next time GRIME AI starts, the active recipe's folders are applied again.</li>
</ul>

<a id="10.2"></a><h2>Site Config Editor</h2>
<p>The <strong>Site Config Editor</strong> views and edits a training configuration file without opening the <strong>ML Image Processing</strong> window. It has the same training datasets, training label and training parameters as the <strong>Train Model</strong> tab (see <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building">05 Model Building</a>), and can save the configuration under a new file name, for example to keep one configuration per study site or to prepare a configuration for a command-line training run.</p>
<p>Open it from the <strong>Productivity</strong> menu: <strong>Productivity &rarr; Site Config Editor&hellip;</strong></p>
<img src="graphics/GRIME-AI-Site-Config-Editor.png" width="80%">

<h3>Configuration file</h3>
<ul>
<li>The file being edited is shown at the top of the window. By default it is <em>site_config.json</em> in the <em>Settings</em> folder of your <em>Documents/GRIME-AI</em> folder, which is the file the Train Model tab uses.</li>
<li><strong>Open...</strong> opens a different configuration file.</li>
</ul>

<h3>Training Datasets</h3>
<ul>
<li><strong>Root folder</strong>: the folder that holds your training image folders. Click <strong>Browse</strong> to choose it.</li>
<li><strong>Available Training Folders</strong> lists every folder under the root that holds an annotation file (<em>instances_default.json</em>) and all the images it lists. <strong>Rescan</strong> searches the root folder again.</li>
<li>Use <strong>Add</strong>, <strong>Add All</strong>, <strong>Remove</strong> and <strong>Remove All</strong> to move folders between Available Training Folders and <strong>Selected Training Folders</strong>.</li>
<li>As in the Train Model tab, the first selected folder is the reference dataset and is marked with a star. Every other selected folder is compared with it: a folder shown in black has the same labels, dark yellow means it is missing some labels, and red means a label ID conflicts with the reference dataset. Rest the mouse on a folder for details.</li>
<li><strong>Training label</strong>: the label the model will learn to segment. The line below it says whether the label is present in all the selected folders.</li>
</ul>

<h3>Training Parameters</h3>
<p>The training parameters are the same settings, with the same names, as on the Train Model tab's <strong>Advanced</strong> tab, followed by the <strong>Blob Filter</strong>, <strong>Training Splits</strong>, <strong>YOLO</strong> and <strong>LoRA Hyperparameters</strong> settings. See <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/05-Model-Building">05 Model Building</a> for what each one does. Settings that do not apply are grayed out, as on the Train Model tab: Overlay Interval unless Validation Overlays is set to every N epochs, the LR scheduler settings while LR Scheduler is off, and the LoRA settings while Use LoRA is off.</p>
<p><strong>Radius (fraction)</strong> is the blob filter radius as a fraction of the image diagonal; the Train Model tab shows it in pixels. <strong>Train (%)</strong> and <strong>Validation (%)</strong> must add up to 100% or less.</p>
<p>The name in parentheses after each setting, such as <em>--epochs</em>, is the option that sets it from the command line (see <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/07-Command-Line-Interface-(CLI)">07 Command Line Interface (CLI)</a>).</p>

<h3>Saving</h3>
<ul>
<li><strong>Save</strong> writes your changes to the file shown at the top of the window. Settings in the file that the editor does not show are kept unchanged.</li>
<li><strong>Save As...</strong> saves the configuration under a new file name.</li>
<li>If no training folders are selected, GRIME AI asks before saving, because the configuration cannot start a training run without them.</li>
</ul>
<p>Changes saved to <em>site_config.json</em> appear on the Train Model tab the next time the <strong>ML Image Processing</strong> window is opened. Clicking <strong>Train</strong> on the Train Model tab saves the tab's settings to the same file.</p>

<br><p><a href="#start-of-content">Back to Top</a></p>
