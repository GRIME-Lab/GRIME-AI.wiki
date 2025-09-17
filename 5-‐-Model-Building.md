<h2>5 | Data Retrieval Index</h2>
<p><em>Below are the tools associated with model building in GRIME AI:</em></p>

<ul>
<li><a href="#5.1">Train Model</a></li>
<li><a href="#5.2">Extract Masks</a></li>
<li><a href="#5.3">Mask Editor</a></li>
</ul>

<a id="5.1"></a><h2>Train Model</h2>
<p>The <strong>Train Model</strong> tab allows for the building of automatic image 
segmentation models using a ground truth annotation file (in COCO format) and 
original images listed in the annotation file.</p>

<img src="graphics/GRIME-AI-Train-Model-Selected.png" width="70%">
<ul>
<li>A user can enter a file path to a folder using the top navigation bar. 
The directory can have one or more (training) image folder. The following illustrates
the recommended file structure.</li>

<img src="graphics/GRIME-AI-Train-Folder-Structure.png" width="30%">

<li>A (training) image folder must contain an annotation file and the original 
images listed in the annotation file in order to be detected by GRIME AI.</li>

<img src="graphics/GRIME-AI-Train-Model-Train-Folder.png" width="30%">

<li>GRIME AI searches recursively and all available image folders will be 
displayed on the Available Image Folders column. If you have selected the 
exact image folder that contains only an annotation file and images, 
a single period (".") may appear in the available image folders.</li>
<li>To begin training a model, the desired folders should be moved to the 
right column using the Move to Right button.</li>
<li>Several training parameters can be adjusted on the leftmost column 
to influence the outcome of the training.</li>
<li>When all desired images and parameters are set, clicking the Train 
button will initiate the model training.</li>
</ul>

<a id="5.2"></a><h2>Extract Masks</h2>
<p>The <strong>Extract COCO Masks</strong> feature can be found under the Tools option at the top of GRIME AI.</p>
<img src="graphics/GRIME-AI_Extract_Masks_Tool_Dropdown_Screenshot.png" width="20%">
<p>Mask generation allows a user to generate COCO <em>(Common Objects in Context)</em> format binary masks, which are used in machine learning applications.</p>
<img src="graphics/GRIME-AI-Image-Utilities-Ex.PNG" width="70%">
<p>A <strong>COCO Annotation File</strong> can be uploaded to the corresponding field. After much experimenting, the GRIME AI team found <a href="https://www.cvat.ai/">CVAT</a> to be the most seamless annotation tool for a hydrology based machine learning approach. After annotating in CVAT, a COCO file can be exported and uploaded to GRIME-AI.</p>
<p><strong>Annotation Images</strong> corresponding to the correct annotation file are also needed. A folder with the associated images should be selected.</p>

<a id="5.3"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Mask_Nav_Thumb.png' width="4%"> Mask Editor</h2>
<p>The mask editor allows for rudimentary segmentation of images. The popup window for the Mask tool can be seen below.</p>
<img src="graphics/GRIME-AI-Mask-Editor-Tab.png" width="40%">
<p>Editing with the mask editor requires an image to be open in the Image Analysis tab <img style='vertical-align:middle;' src='graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, just like with Feature Extraction.</p>
<img src="graphics/GRIME-AI-Mask-Image-Analysis-Ex1.PNG" width="60%">
<p>A <strong>Line Color</strong> must be chosen under the <strong>Drawing</strong> option for each mask polygon.</p>
<img src="graphics/GRIME-AI-Mask-Editor-Colors-Closeup-Screenshot.png" width="25%">
<p>The <strong>Fill Polygon</strong> option fills the user's polygon mask with the chosen color. <em>(As of version 0.0.5.11d, this option seems to cause crashing.)</em></p>
<p>To preview a mask, hit the <strong>Generate Mask</strong> button. A new image window will appear under the labeling window, as seen below.</p>
<img src="graphics/GRIME-AI_Mask_Generation_Screenshot.png" width="60%">
<p>Currently <em>(version 1.0.0.0)</em>, there are several bugs associated with the mask tool (like the RESET Mask button not working as intended). It is recommended to label images outside of GRIME AI and then upload the COCO file(s) to GRIME AI for machine learning applications with the <strong>Deep Learning</strong> <img style='vertical-align:middle;' src='graphics/GRIME-AI_Green_Brain_Nav_Thumb.png' width="2.5%"> tools. <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/6-%7C-Model-Deployment">See here for GRIME AI Model Deployment.</a></p>

<br><p><a href="#start-of-content">Back to Top</a></p>

