<p><em>Below are the tools associated with model building in GRIME AI:</em></p>

<ul>
<li><a href="#5.1">Train Model</a></li>
</ul>

<a id="5.1"></a><h2>Train Model</h2>
<p>The <strong>Train Model</strong> tab allows for the building of automatic image 
segmentation models using a ground truth annotation file (in COCO format) and 
original images listed in the annotation file. Open the Deep Learning tab by clicking the <img src="graphics/GRIME-AI_Green_Brain_Nav_Thumb.png" width="3%"> symbol on the navigation bar. 
The ML image Processing page will open. </p>

<img src="graphics/GRIME-AI-ML-Image-Processing-Train-Model-Screenshot.png" width="70%">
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
<li>The Image folders will appear in the Available Image Folders section. To use a folder of images, select the desired folder and click the Move to Right option.</li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Selected-Image-Screenshot.png" width="70%">

<li>Before running the training, it is important to use the dropdown on the Label Selection to ensure it is set to the desired category. </li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Label-Selection-Screenshot.png" width="30%">

<li>Then fill in the site Name</li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Site-Name-Screenshot.png" width="70%">

<li>Several training parameters can be adjusted on the leftmost column to influence the outcome of the training.</li>

<li>When all desired images and parameters are set, select the Train button found underneath the Label Selection.</li>

<li>A Training in-progress window will then open showing the percent progress. </li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-In-Progress-Screenshot.png" width="30%">

<li>The new models can be found in a folder named ‘sam2’ under ‘Models’ within the GRIME-AI folder. </li>
<img src="graphics/GRIME-AI-ML-New-Model-location-Screenshot.png" width="75%">

To begin using these new models see <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/6-%E2%80%90-Model-Deployment"> GRIME-AI Model Deployment </a> 
</ul>


<br><p><a href="#start-of-content">Back to Top</a></p>

