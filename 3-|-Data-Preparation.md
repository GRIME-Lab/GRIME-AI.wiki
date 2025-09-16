<h2>Data Preparation Index</h2>
<p><em>Below are the tools associated with data preparation in GRIME AI:</em></p>
<ul>
<li><a href="#3.0">Fetch Image List</a></li>
<li><a href="#3.1">Create GIF</a></li>
<li><a href="#3.2">Create Video</a></li>
<li><a href="#3.3">Composite Slice</a></li>
<li><a href="#3.4">Image Triage</a></li>
</ul>

<p>Most tools referenced on this page can be found in the <strong>Data Exploration</strong> window <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="2.5%"> , which can be accessed through the navigation bar. The Data Exploration window can be seen below.</p><br>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Data-Exploration-Tab.png" width="80%">

<a id="3.0"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Fetch Image List</h2>
<p><strong>Fetch Image List</strong> grabs a chosen folder to be used for several processes within GRIME AI.</p>
<p>After selecting a folder and hitting Fetch Image List, a progress bar should appear. When the progress bar is completed, the following window should appear:</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Image-Navigation-Tab-Ex.png" width="35%">
<img width="35%" alt="GRIME-AI-Image-Navigation-Tab-Ex_Beta16" src="https://github.com/user-attachments/assets/c5e187b2-a46f-4939-9068-3da3d0da92ec" />

<p><strong>Image Index</strong> corresponds to the current image within the folder. To preview the image of the selected index, go to the Image Analysis tab <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, located on the navigation bar.</p>
<p>The <strong>Image Navigation</strong> tool can also be accessed from the navigation bar: <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Image_Navigation_Nav_Thumb.png' width="4%"></p>
<p>The <strong>Reset Index</strong> button sets the Image Index back to 1.</p>
<p><strong>Play</strong> increases the index incrementally until it reaches the max value, or is stopped by the <strong>STOP</strong> button. <em>(Feature not working as of 0.0.5.11d)</em></p>
<p><strong>Images Retrieved</strong> displays the number of images retrieved from the selected folder.</p>
<p><strong>Close</strong> exits the current window.</p>

<a id="3.1"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Create GIF</h2>
<p>The <strong>Create GIF</strong> button makes a GIF using images from the selected folder.</p>
<p>The GIF will be in a Videos folder that is created the first time the Create GIF or Create Videos button is used.</p>
<p>The below GIF was created from a folder of 104 images using this feature.</p>
[[https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_creategifbutton_ex_infiniteloop.gif]]

<a id="3.2"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Create Video</h2>
<p>The <strong>Create Video</strong> button automatically creates a timelapse video using the images in the Images Folder path.</p>
<p>The video will be in a Videos folder that is created the first time the Create GIF or Create Videos button is used.</p>


<a id="3.3"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Composite Slice</h2>
<p>The <strong>Composite Slice</strong> tool allows a user to slice a folder full of site images into thin columns. This can be helpful in many ways, like as a first approach to analyzing a site over time, or for extracting color data from different time periods.</p>
<p>After clicking the Composite Slice button on the Data Exploration window, a window similar to the following will appear.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Composite-Slice-Ex1.png" width="50%">

<p>After choosing the position to create columns from, and the width of the slices, click Generate and the composite image will be exported.</p>
<p>Below is an example of an image created using the Composite Slice feature, with the column in the center of the image.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/CompositeImage%20-%202025-01-21T13_28_26.935003-0.jpg" width="70%">

<a id="3.4"></a><h2><img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Image_Triage_Nav_Thumb.png' width="4%"> Image Triage</h2>
<p><strong>Image Triage</strong> allows a user to selectively filter a folder of images, leaving only useful images for analysis.</p>
<p><strong>Image Triage</strong> can be found using its associated button on the navigation bar <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Image_Triage_Nav_Thumb.png' width="2.5%">, in the <strong>Data Exploration</strong> <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="2.5%"> window, or under the <strong>Tools</strong> option on the top of the GRIME AI window (see below image).</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Triage_Images_Tools_Screenshot.png" width="20%">
<p>The below window should be seen when opening Image Triage.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Triage-Window-Ex.png" width="60%">
<hr>
<p><strong>Triage Options</strong> gives a handful of options for the output of filtered images.</strong></p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Triage_Options_Screenshot.png" width="20%">
<ul>
<li><strong>Generate Report</strong> creates a CSV file with information on the visual characteristics of the images within the selected folder.</li>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_ImageTriage_Report_Ex.png" width="80%">
<li><strong>Move Bad Images</strong> moves filtered images to a separate folder, rather than deleting them. If no 'bad' images are detected, a window will appear to inform the user.</li>
<li><strong>Save Polylines</strong> saves the lines used in the processing of skewed images, for visual reference.</li>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Polyline_Ex1.jpg" width="80%">
<li><strong>Correct Alignment</strong> automatically un-skews images by rotating them. The default folder name for the images' location is <em>warp</em>.</li>
</ul>
<hr>
<p><strong>Image Transformation</strong> gives several options for parameters that Image Triage will follow.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Image_Transformation_Screenshot.png" width="35%">
<p>Using <strong>Select Reference Image</strong>, an image from the selected folder must be used for calibration for all other images within that folder.</p>
<ul><li><strong>Rotation Threshold</strong> sets the limits on how much rotation flags an image as 'bad'.</li></ul>
<p><strong>Blur</strong> takes out blurry, obstructed images.</p>
<ul>
<li><strong>Threshold</strong> refers to the acceptable amount of blur in an image. When trying to filter out images with moderate blur, water spots, or flare, the default parameters may not suffice. It may be valuable to opt for a value of 30-40 or higher.</li>
<li><strong>Shift Size</strong> refers to the area of the blur. A higher value may help with filtering out images with only certain areas affected by blur, without having to boost Threshold.</li>
</ul>
<p><strong>Brightness</strong> takes out over or under exposed images.</p>
<ul>
<li><strong>min</strong> is the minimum acceptable brightness.</li>
<li><strong>MAX</strong> is the maximum acceptable brightness.</li>
</ul>


<br><p><a href="#start-of-content">Back to Top</a></p>
