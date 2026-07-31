<p><em>Below are the primary tools and workflows available in SAGE:</em></p>

<ol>
    <li><a href="#8.0">SAGE Overview</a></li>
    <li><a href="#8.1">Load an Image Dataset</a></li>
    <li><a href="#8.2">Configure Mask Display</a></li>
    <li><a href="#8.3">Manage Label Classes</a></li>
    <li><a href="#8.4">Review Masks on the Current Image</a></li>
    <li><a href="#8.5">Select an Interaction Tool</a></li>
    <li><a href="#8.6">Choose a Segmentation Mode</a></li>
    <li><a href="#8.7">Use Segmentation Controls</a></li>
    <li><a href="#8.8">Mask Unlabeled Regions</a></li>
    <li><a href="#8.9">Save COCO Annotations</a></li>
</ol>

<a id="8.0"></a>
<h2>SAGE Overview</h2>

<p>
<b>SAGE</b> (Segmentation &amp; Annotation for Geospatial Ecohydrology) is an interactive annotation 
application developed within the GRIME-AI ecosystem. It combines AI-assisted segmentation using SAM2 
with manual drawing tools for creating and editing segmentation masks.
</p>

<p>
SAGE is designed for environmental and geospatial imagery, including fixed-camera monitoring data, ecological time series, river imagery, and other field-based image datasets. A user can create multiple label classes, annotate several images, review existing masks, and save the completed dataset in COCO 1.0 format.
</p>

<p>SAGE can be launched via the Tools menu in GRIME AI or by typing "sage" after activating your Conda environment.</p>

<img src="graphics/SAGE_Overview.png" width="100%">

<a id="8.1"></a>
<h2>1. Load an Image Dataset</h2>

<p>
A user can select <b>Browse</b> at the top of the SAGE window and choose a folder containing the images to be annotated. Supported images found in the selected folder are loaded into the filmstrip at the bottom of the interface.
</p>

<ul>
    <li>The selected folder path appears in the field beside the <b>Browse</b> button.</li>
    <li>The first available image is displayed on the main canvas.</li>
    <li>A user can select an image thumbnail in the filmstrip to move between images.</li>
    <li>When the user moves to another image, the annotations for the previous image are transferred to SAGE's working COCO buffer.</li>
    <li>If the selected folder already contains supported COCO annotations, existing masks may be restored when their corresponding images are opened.</li>
</ul>

<p>
The original image files are not modified during annotation.
</p>

<img src="graphics/SAGE_load_image_dataset.png" width="75%">

<a id="8.2"></a>
<h2>2. Configure Mask Display</h2>

<p>
The controls at the top of the SAGE window determine how segmentation masks are displayed over the current image. These settings change the on-screen visualization without changing the saved mask geometry.
</p>

<ul>
    <li><b>Mask Opacity</b> – Controls the transparency of mask overlays. Lower values make the underlying image more visible, while higher values make the mask colors more prominent.</li>
    <li><b>Show Borders</b> – Displays an outline around each segmented region, which can make mask boundaries easier to inspect.</li>
    <li><b>Flash</b> – Briefly flashes a mask when it is selected, helping the user identify the corresponding region on the image.</li>
    <li><b>Display Other</b> – Displays a temporary preview of all pixels that are not covered by a defined mask. This preview is not stored as an annotation unless the <b>Mask Unlabeled</b> function is used.</li>
</ul>

<a id="8.3"></a>
<h2>3. Manage Label Classes</h2>

<p>
The <b>Label Classes</b> panel allows a user to define the categories that will be assigned to segmentation masks. A label must be selected before an annotation can be created.
</p>

<ul>
    <li><b>Name</b> – Identifies the category represented by the mask, such as <i>water</i>, <i>vegetation</i>, or <i>sky</i>.</li>
    <li><b>ID</b> – Provides the numeric category identifier used in the exported COCO annotation file.</li>
    <li><b>Add</b> – Creates a new label class using the name entered in the text field.</li>
    <li><b>Del</b> – Deletes the currently selected label class.</li>
    <li><b>Clr</b> – Clears the user-created label classes while retaining the protected <b>Other</b> class.</li>
</ul>

<p>
Label names and IDs can be edited directly in the table. Each label must have a unique name and a unique ID. SAGE will prevent COCO export if duplicate category IDs are present.
</p>

<p>
The <b>Other</b> class is created automatically with an ID of <code>999</code> and is reserved for pixels that have not been assigned to another category.
</p>

<h3>Importing and Exporting Label Classes</h3>

<p>
Reusable label definitions can be imported or exported as CSV files through the <b>File</b> menu:
</p>

<ul>
    <li><b>File → Import Labels...</b> – Loads label names and IDs from a CSV file.</li>
    <li><b>File → Export Labels...</b> – Saves the current label names and IDs to a CSV file.</li>
</ul>

<p>
Each CSV row should contain the numeric label ID followed by the label name.
</p>

<img src="graphics/SAGE-Label-Classes.png" width="35%">


<a id="8.4"></a>
<h2>4. Review Masks on the Current Image</h2>

<p>
The <b>Masks on this image</b> panel lists the segmentation masks associated with the currently displayed image.
</p>

<ul>
    <li>Selecting a mask in the list highlights the corresponding region on the image.</li>
    <li>When <b>Flash</b> is enabled, the selected mask briefly flashes to make it easier to locate.</li>
    <li>A mask can also be selected directly from the image while the <b>Select</b> tool is active.</li>
    <li>The visibility control beside a mask can be used to show or hide that mask without deleting it.</li>
    <li>A mask can be renamed so that it is assigned to another available label class.</li>
    <li>A mask can be deleted individually without removing the other masks on the image.</li>
</ul>

<p>
Masks follow a first-annotation-wins ownership rule. Pixels already assigned to an existing mask cannot be claimed by a newly generated mask unless the original mask is first edited or removed.
</p>

<p>
The <b>Segment (Enter)</b> button below the list runs SAM2 using the currently placed positive and negative prompts. Pressing the <b>Enter</b> key performs the same action.
</p>

<img src="graphics/SAGE_Mask_Management.gif" width="100%">


<a id="8.5"></a>
<h2>5. Select an Interaction Tool</h2>

<p>
The <b>Tool</b> panel determines how the mouse interacts with the image canvas.
</p>

<ul>
    <li><b>Draw</b> – Activates the selected segmentation or annotation mode so that prompts or manual shapes can be placed on the image.</li>
    <li><b>Select</b> – Allows a user to select an existing mask directly from the image. The corresponding mask is highlighted in the mask list.</li>
    <li><b>Pan</b> – Allows a user to drag and reposition the image while it is zoomed in.</li>
</ul>

<a id="8.6"></a>
<h2>6. Choose a Segmentation Mode</h2>

<p>
The <b>Segmentation Mode</b> panel provides AI-assisted and manual methods for creating masks. A label class must be selected before any of these modes can be used.
</p>


<h3>6.1 Click or Drag</h3>

<p>
The <b>Click or Drag</b> mode provides point-based and paint-style prompting in a single tool.
</p>

<ul>
    <li>A left-click places a positive prompt indicating an area that should be included.</li>
    <li>A right-click places a negative prompt indicating an area that should be excluded.</li>
    <li>Clicking and dragging places multiple prompts along the cursor path, which is useful for larger or irregular regions.</li>
    <li>After the prompts have been placed, the user can select <b>Segment (Enter)</b> or press <b>Enter</b> to generate the mask.</li>
</ul>

<p>
Additional positive or negative prompts can be placed when the initial segmentation result requires further guidance.
</p>

<img src="graphics/SAGE_Click_Drag.gif" width="100%">


<h3>6.2 Polygon</h3>

<p>
The <b>Polygon</b> mode allows a user to outline a region using polygon vertices. SAGE samples positive guidance points from inside the polygon and passes those points to SAM2.
</p>

<p>
The polygon is therefore used as guidance for the model rather than being saved directly as the final mask. The generated boundary may extend beyond or differ from the drawn polygon according to the SAM2 prediction.
</p>

<h4>Polygon Sampling Options</h4>

<ul>
    <li><b>Grid</b> – Distributes guidance points in an evenly spaced pattern across the polygon.</li>
    <li><b>Random</b> – Places guidance points at randomly selected locations inside the polygon.</li>
    <li><b>Disc</b> – Uses Poisson-disc-style sampling to distribute points with more even spacing while avoiding clustering.</li>
</ul>

<p>
The selected sampling method can affect how SAM2 interprets large, irregular, or visually complex regions.
</p>


<h3>6.3 Manual Polygon</h3>

<p>
The <b>Manual Polygon</b> mode creates a mask directly from the polygon drawn by the user. SAM2 is not used in this mode.
</p>

<p>
This mode provides precise geometric control and may be useful when model-assisted segmentation does not follow the desired boundary. When the polygon is completed, its enclosed area is filled and stored as a mask for the active label.
</p>

<h3>6.4 Free-form</h3>

<p>
The <b>Free-form</b> mode allows a user to draw an irregular prompt path on the image. The drawn shape is converted into guidance for SAM2, which then generates the segmentation mask.
</p>
<img src="graphics/SAGE_Free_Form.gif" width="100%">
<p>
This mode is useful for regions that are difficult to describe using a small number of points or straight polygon edges.
</p>

<h3>6.5 Manual Free-form</h3>

<p>
The <b>Manual Free-form</b> mode allows a user to trace an irregular closed outline directly on the image. The enclosed shape is filled and stored as a mask without running SAM2.
</p>
<img src="graphics/SAGE_Manual_Free_Form.gif" width="100%">
<p>
This mode behaves similarly to <b>Manual Polygon</b>, but the boundary is created using a continuous freehand stroke instead of individually placed polygon vertices.
</p>

<h3>6.6 Edge Trace</h3>

<p>
The <b>Edge Trace</b> mode allows a user to drag along the approximate center of an object or feature. SAGE analyzes nearby image edges and generates:
</p>

<ul>
    <li>positive prompts along the traced path, and</li>
    <li>negative prompts outside the detected boundaries on both sides of the path.</li>
</ul>

<p>
These prompts are then passed to SAM2 to generate the mask. Edge Trace may be useful for elongated features or regions with visible boundaries.
</p>

<ul>
    <li>The <b>+</b> and <b>-</b> keys adjust the point-sampling interval.</li>
    <li>The <b>[</b> and <b>]</b> keys adjust the edge-search width.</li>
</ul>


<h3>6.7 Import Mask</h3>

<p>
The <b>Import Mask</b> mode allows a user to load an existing mask and use it as reusable prompt guidance. Supported mask formats include:
</p>

<ul>
    <li><code>.tif</code> and <code>.tiff</code></li>
    <li><code>.png</code></li>
    <li><code>.jpg</code> and <code>.jpeg</code></li>
    <li><code>.npy</code></li>
</ul>

<p>
When a mask is loaded, SAGE converts its foreground region into seed prompts for the current image. If the mask dimensions differ from the active image, it is resized using nearest-neighbor interpolation.
</p>

<p>
SAGE also attempts to create a label from the imported mask filename. Common suffixes such as <code>_mask</code>, <code>_roi</code>, <code>_label</code>, <code>_labels</code>, and <code>_seg</code> are removed from the suggested label name.
</p>

<h4>Imported Mask Controls</h4>

<ul>
    <li><b>Load Mask File...</b> – Selects the mask that will be used to generate seed prompts.</li>
    <li><b>Apply Seeds</b> – Applies seed prompts from the loaded mask to the current image.</li>
    <li><b>Auto-Seed</b> – Automatically applies the loaded seed mask when another image is opened.</li>
    <li><b>Load New...</b> – Replaces the currently loaded seed mask.</li>
    <li><b>Unload</b> – Removes the seed mask from the current SAGE session.</li>
</ul>

<p>
This feature is especially useful for time-series imagery in which a similar region of interest appears in approximately the same location across many images.
</p>

<img src="graphics/SAGE_Import_Mask.gif" width="100%">


<a id="8.7"></a>
<h2>7. Use Segmentation Controls</h2>


<h3>7.1 Segment</h3>

<p>
The <b>Segment (Enter)</b> button runs SAM2 using the active positive and negative prompts. The same action can be performed by pressing the <b>Enter</b> key.
</p>

<p>
If a valid mask is produced, it is added to the <b>Masks on this image</b> list using the currently selected label.
</p>


<h3>7.2 Erase</h3>

<p>
The <b>Erase</b> button activates an eraser for removing positive and negative prompt points. It does not directly erase portions of a completed segmentation mask.
</p>

<p>
The eraser radius can be adjusted by holding the <b>R</b> key while dragging. The current eraser area is displayed on the image while the tool is active.
</p>
<img src="graphics/SAGE_Eraser.gif" width="100%">

<h3>7.3 Clear Points</h3>

<p>
The <b>Clear Points</b> button removes all active positive and negative prompts from the current image without deleting completed masks.
</p>

<p>
The <b>Backspace</b> key can also be used to remove previously placed prompts one at a time.
</p>

<a id="8.8"></a>
<h2>8. Mask Unlabeled Regions</h2>

<p>
The <b>Mask Unlabeled</b> button creates a single mask covering every pixel that has not already been assigned to another mask. The generated region is assigned to the protected <b>Other</b> label class.
</p>

<p>
This function is intended to be used after the desired target regions have been annotated. If the annotations are later changed, selecting <b>Mask Unlabeled</b> again regenerates the Other mask so that it matches the remaining unlabeled area.
</p>

<p>
Unlike <b>Display Other</b>, which provides only a temporary preview, <b>Mask Unlabeled</b> creates an annotation that is included in the saved COCO file.
</p>

<a id="8.9"></a>
<h2>9. Save COCO Annotations</h2>

<p>
The <b>Save COCO 1.0 (All Images)</b> button saves the annotation dataset for all images processed in the selected folder.
</p>

<p>
Before saving, SAGE:
</p>

<ul>
    <li>updates the working annotations for the currently open image,</li>
    <li>updates annotations for other images visited during the session,</li>
    <li>records the current label names and category IDs,</li>
    <li>checks that no label classes share the same ID, and</li>
    <li>converts the masks into COCO-compatible annotation data.</li>
</ul>

<p>
The saved annotations include image information, categories, polygon segmentation, run-length encoding, bounding boxes, mask areas, and label assignments where available.
</p>

<p>
If an earlier annotation file already exists, SAGE creates a backup before replacing it with the updated COCO file. After saving, a confirmation window displays the output location and the numbers of images and annotations written.
</p>

<img src="graphics/SAGE_Export_COCO.png" width="35%">

<a id="9.0"></a><h2>Extract Masks (Legacy – GRIME-AI Module)</h2>
<img src="graphics/Disclaimer.png" width="20px" style="vertical-align:middle; margin-right:6px;">
<strong>Note:</strong> The features below are currently part of GRIME-AI.  They are being documented here because they are planned to be integrated into **SAGE** in future releases.

<p>The <strong>Extract COCO Masks</strong> feature can be found under the Tools option at the top of GRIME AI.</p>
<img src="graphics/GRIME-AI_Extract_Masks_Tool_Dropdown_Screenshot.png" width="20%">
<p>Mask generation allows a user to generate COCO <em>(Common Objects in Context)</em> format binary masks, which are used in machine learning applications.</p>
<img src="graphics/GRIME-AI-Image-Utilities-Ex.PNG" width="70%">
<p>A <strong>COCO Annotation File</strong> can be uploaded to the corresponding field. After much experimenting, the GRIME AI team found <a href="https://www.cvat.ai/">CVAT</a> to be the most seamless annotation tool for a hydrology based machine learning approach. After annotating in CVAT, a COCO file can be exported and uploaded to GRIME-AI.</p>
<p><strong>Annotation Images</strong> corresponding to the correct annotation file are also needed. A folder with the associated images should be selected.</p>

<a id=""></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Mask_Nav_Thumb.png' width="4%"> Mask Editor (Legacy – GRIME-AI Module)</h2>
<img src="graphics/Disclaimer.png" width="20px" style="vertical-align:middle; margin-right:6px;">
<strong>Note:</strong> This editor exists in GRIME-AI and will eventually be unified within SAGE’s labeling framework.

<p>The mask editor allows for rudimentary segmentation of images. The popup window for the Mask tool can be seen below.</p>
<img src="graphics/GRIME-AI-Mask-Editor-Tab.png" width="40%">

<p>Editing with the mask editor requires an image to be open in the Image Analysis tab <img style='vertical-align:middle;' src='graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, just like with Feature Extraction.</p>
<img src="graphics/GRIME-AI-Mask-Image-Analysis-Ex1.PNG" width="60%">
<p>A <strong>Line Color</strong> must be chosen under the <strong>Drawing</strong> option for each mask polygon.</p>
<img src="graphics/GRIME-AI-Mask-Editor-Colors-Closeup-Screenshot.png" width="25%">
<p>The <strong>Fill Polygon</strong> option fills the user's polygon mask with the chosen color. <em>(As of version 0.0.5.11d, this option seems to cause crashing.)</em></p>
<p>To preview a mask, hit the <strong>Generate Mask</strong> button. A new image window will appear under the labeling window, as seen below.</p>
<img src="graphics/GRIME-AI_Mask_Generation_Screenshot.png" width="60%">
<p>Currently <em>(version 1.0.0.0)</em>, there are several bugs associated with the mask tool (like the RESET Mask button not working as intended). It is recommended to label images outside of GRIME AI and then upload the COCO file(s) to GRIME AI for machine learning applications with the <strong>Deep Learning</strong> <img style='vertical-align:middle;' src='graphics/GRIME-AI_Green_Brain_Nav_Thumb.png' width="2.5%"> tools.

<br>
<p><a href="#top">Back to Top</a></p>