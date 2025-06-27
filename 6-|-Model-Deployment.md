<h2>Model Deployment Index</h2>
<p><em>Below are the tools associated with model deployment in GRIME-AI:</em></p>
<ul>
<li><a href="#6.0">Segment Images</a></li>
<li><a href="#6.1">Model Training</a></li>
<li><a href="#6.2">COCO Generation</a></li>
</ul>

<a id="6.0"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Green_Brain_Nav_Thumb.png' width="4%">Segment Images</h2>

<p>The <strong>Segment Images</strong> tab allows for automatic segmentation of images using locally stored machine learning models. Currently two model related file formats are supported: <em>.torch</em> and <em>.pth</em></p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/model-training-segmentimages-screenshot.png" width="70%">

<ul>
<li>Two <strong>Options</strong> are available for the labeling process</li>
<ul><li><strong>Save Model Masks</strong> lets the user save the masks that the model generates during the labeling process.</li>
<li><strong>Copy Original Model Images</strong> </li>
</ul>
</ul>

<a id="6.1"></a><h2>Model Building</h2>
<p>The <strong>Model Building</strong> tab allows for the building of automatic image segmentation models using a ground truth annotation file (in COCO format).</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/model-training-grimeai-screenshot.png" width="70%">
<ul>
<li>From the <strong>Training Images Folder</strong> a user can select the images associated with their ground truth annotations.</li>
<li>An <strong>Annotation File (COCO)</strong> can be chosen under the associated field, which should correspond to the images in the Training Images Folder, and is used as the ground truth for the model building.</li>
</ul>

<a id="6.2"></a><h2>COCO Generation</h2>

<p>The <strong>COCO Generation</strong> tab allows a user to generate a COCO mask using a folder of images.</p>

<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/model-training-segmentimages-tab3-screenshot.png" width="70%">


<br><p><a href="#start-of-content">Back to Top</a></p>
