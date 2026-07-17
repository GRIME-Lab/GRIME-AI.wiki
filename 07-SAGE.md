<a id="top"></a>

<p><em>Below are the primary tools and workflows available in SAGE:</em></p>
<ul>
<li><a href="#1.0">SAGE Overview</a></li>
<li><a href="#2.0">Load Image Dataset</a></li>
<li><a href="#3.0">Annotation Steps</a>
    <ul>
        <li><a href="#3.1">Point Prompt</a></li>
        <li><a href="#3.2">Paint Prompt</a></li>
        <li><a href="#3.3">Polygon Prompt</a></li>
        <li><a href="#3.4">Manual Polygon</a></li>
    </ul>
</li>
<li><a href="#4.0">Polygon Sampling</a></li>
<li><a href="#5.0">Segmentation Controls</a></li>
<li><a href="#6.0">Mask Management</a></li>
<li><a href="#7.0">Reusable Prompt Management</a></li>
<li><a href="#8.0">Export Annotations</a></li>
<li><a href="#9.0">Extract Masks (Legacy – GRIME-AI Module)</a></li>
</ul>

<a id="1.0"></a>
<h1>SAGE Overview</h1>

<p>SAGE (Segmentation and Annotation for Geospatial Ecohydrology) is an interactive segmentation interface developed within the GRIME-AI ecosystem. It enables users to generate high-quality segmentation masks using AI-assisted prompting and manual annotation workflows.</p>

<p>SAGE is designed for environmental imagery, including fixed-camera monitoring systems, ecological time series, and field-based datasets. The system emphasizes human-in-the-loop interaction, allowing users to guide segmentation models while maintaining full control over refinement and export.</p>

<img src='graphics/SAGE_Overview.jpg'>
<hr>

<a id="2.0"></a>
<h2>Load Image Dataset</h2>

<p>Click the folder selection button in the image browser panel and choose a directory containing images. Supported image formats will automatically populate in the sidebar.</p>
<img src='graphics/SAGE_load_image_dataset.png' width="40%">

<p>Selecting an image loads it into the central canvas. Images remain unchanged on disk during segmentation. All prompts and masks remain in memory until explicitly exported.</p>

<p>The sidebar allows users to navigate between images at any time during a session.</p>

<hr>

<a id="3.0"></a>
<h2>Annotation Steps</h2>

<p>The Annotation Steps section describes how to create segmentation masks in SAGE using interactive prompts.</p>

<a id="3.1"></a>
<h3>Point Prompt</h3>

<p>The <strong>Point Prompt</strong> mode allows users to indicate regions that should be included or excluded from segmentation.</p>

<p>Select <strong>SAM2 Points</strong> from the prompt selector. To place a <strong>positive point</strong>, left-click on the image in the region that should be included in the mask. Positive points are typically displayed in one color (green) to indicate inclusion.</p>

<p>To place a <strong>negative point</strong>, right-click on the image in areas that should be excluded from the mask. Negative points are displayed in a different color (red) to indicate exclusion.</p>

<p>Multiple positive and negative points can be placed to guide the segmentation model more precisely. Additional points may be added at any time before or after running segmentation to refine the result. To remove individual prompt points, use the <strong>Erase</strong> tool described in the <a href="#5.1">Erase</a> section.</p>

<p>Point prompts can be powerful for quickly segmenting specific objects with strong contrast or distinct boundaries.</p>

<img src="graphics/SAGE_Point_prompt.gif" width="80%">

<a id="3.2"></a>
<h3>Paint Prompt</h3>

<p>The <strong>Paint Prompt</strong> mode allows users to apply brush-based guidance directly onto the image.</p>

<p>Select <strong>SAM2 Paint</strong> from the prompt selector to activate the brush tool. Click and drag over regions that should be included in the segmentation to apply <strong>positive strokes</strong>. Switch to negative mode and drag over areas that should be excluded from the mask to apply <strong>negative strokes</strong>.</p>

<p>Brush strokes provide dense spatial guidance and are especially useful for irregular, textured, or fragmented regions where placing individual points would be inefficient. To remove portions of a stroke, use the <strong>Erase</strong> tool described in the <a href="#5.1">Erase</a> section.</p>

<img src="graphics/SAGE_Paint_prompt.gif" width="80%">

<a id="3.3"></a>
<h3>Polygon Prompt</h3>

<p>The <strong>Polygon Prompt</strong> mode allows users to define a region of interest before segmentation.</p>

<p>Select <strong>SAM2 Polygon</strong> from the prompt selector. Click on the image to place vertices around the area that should be included in the mask. Close the polygon by connecting the final vertex to the starting point.</p>

<p>The polygon acts as a positive spatial constraint and guides the segmentation model toward the selected region. Additional <strong>negative points</strong> may be placed inside or outside the polygon to refine boundaries and exclude unwanted areas.</p>

<img src="graphics/SAGE_SAM_polygon.png" width="80%">

<p>Polygons are internally converted into sampled guidance points before being passed to the segmentation model. For more information, see the <a href="#4.0">Polygon Sampling</a> section. Multiple polygons may be used when segmenting complex scenes containing several distinct regions.</p>

<a id="3.4"></a>
<h3>Manual Polygon</h3>

<p>The <strong>Manual Polygon</strong> mode allows users to create a segmentation mask directly from drawn geometry without invoking model inference.</p>

<p>Select <strong>Manual Polygon</strong> from the prompt selector. Click on the image to place vertices around the desired region and close the shape to generate the mask immediately.</p>

<img src="graphics/SAGE_Manual_polygon.png" width="80%">

<p>Polygons are internally converted into sampled guidance points before being passed to the segmentation model. For more information, see the <a href="#4.0">Polygon Sampling</a> section. This mode provides full geometric control and is useful for precise ground-truth annotation.</p>

<hr>

<a id="4.0"></a>
<h2>Polygon Sampling</h2>

<p>The <strong>Polygon Sampling</strong> feature controls how drawn polygons are converted into guidance points for the segmentation model. Instead of acting as a fixed mask, polygons are internally sampled to generate distributed positive prompts within the selected region.</p>

<p>SAGE provides multiple sampling strategies to control how guidance is distributed across the polygon:</p>

<ul>
<li><strong>Grid Sampling</strong> distributes points evenly across the polygon area, providing uniform coverage.</li>
<li><strong>Random Sampling</strong> places points randomly within the polygon to introduce spatial variability.</li>
<li><strong>Disc Sampling</strong> distributes points within localized circular regions for more concentrated guidance.</li>
</ul>

<img src="graphics/SAGE_Polygon_sampling.png" width="45%">
<p>The choice of sampling strategy can influence segmentation results, particularly in large or visually complex regions. Sampling parameters may be adjusted to control the density and distribution of generated guidance points.</p>

<hr>

<a id="5.0"></a>
<h2>Segmentation Controls</h2>

<p>The <strong>Segmentation Controls</strong> panel provides tools for managing prompts and generated masks during annotation.</p>

<a id="5.1"></a>
<h3>Erase</h3>

<p>The <strong>Erase</strong> button enables removal of individual prompt elements. When activated, clicking on existing points or strokes will remove them without clearing the entire annotation.</p>

<p>The eraser radius can be adjusted by holding the <strong>R</strong> (or <strong>r</strong>) key while left-clicking and dragging. Moving the cursor toward the center reduces the eraser size, while dragging away from the center increases the radius.</p>

<img src="graphics/SAGE_Eraser.gif" width="80%">

<p>Pressing the <strong>Backspace</strong> key removes previously placed prompt points one at a time in reverse order.</p>


<h3>Clear Points</h3>

<p>The <strong>Clear Points</strong> button removes all active prompt points from the current image. This allows users to restart prompt placement without affecting the loaded image.</p>


<h3>Segment</h3>

<p>The <strong>Segment</strong> button runs the segmentation model using the currently placed prompts. Pressing the <strong>Enter</strong> key will also execute segmentation.</p>

<p>Once executed, the generated mask will appear as an overlay on the image. Segmentation can be run multiple times as prompts are added or refined.</p>

<h3>Mask Opacity</h3>

<p>The <strong>Mask Opacity</strong> slider controls the transparency of the generated mask overlay. Adjusting opacity allows users to better visualize the underlying image while inspecting segmentation results.</p>

<p>Increasing opacity makes the mask more prominent, while decreasing opacity makes the original image more visible.</p>

<img src="graphics/SAGE_Mask_opacity.png" width="45%">

<hr>

<a id="6.0"></a>
<h2>Mask Management</h2>

<p>The <strong>Mask Management</strong> section lists all masks associated with the current image. Selecting a mask highlights the corresponding region on the image.</p>

<p>To rename a mask, double left-click the mask name and type the new label. If an existing mask file (see <a href="#7.0">Reusable Prompt Management</a>) is loaded, the mask label will automatically populate from the loaded mask file.</p>

<p>To delete a mask, double left-click the mask area on the image. Masks can also be removed individually without affecting other annotations.</p>

<img src="graphics/SAGE_Mask_management.gif" width="80%">

<hr>

<a id="7.0"></a>
<h2>Reusable Prompt Management</h2>

<p>The <strong>Seed / Prompt Controls</strong> section allows users to load, apply, and manage reusable prompt configurations.</p>

<p><strong>Load Seed Mask</strong> imports a previously saved seed mask file. Once loaded, the file name is displayed directly below the Load Seed Mask button to confirm the active seed.</p>

<p><strong>Unload</strong> removes the currently loaded seed mask from the session.</p>

<img src="graphics/SAGE_Existing_Mask.gif" width="80%">

<p><strong>Apply Seeds</strong> applies the loaded seed prompts to the active image, allowing users to reuse previously defined guidance.</p>

<p>The <strong>Auto-Seed</strong> option automatically carries prompt guidance forward to subsequent images, which is useful for time-series datasets with gradually changing scenes.</p>

<hr>

<a id="8.0"></a>
<h2>Export Annotations</h2>

<p>SAGE supports export in <strong>COCO 1.0</strong> format.</p>

<img src="graphics/SAGE_Export_COCO.png" width="45%">

<p>Select <strong>Save COCO 1.0 (All Images)</strong>, choose an output directory, and SAGE will generate a COCO-compatible dataset including images and annotation files suitable for downstream training and evaluation workflows.</p>

<hr>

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

<br><p><a href="#top">Back to Top</a></p>
