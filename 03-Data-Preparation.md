<p><em>Below are the tools associated with data preparation in GRIME AI:</em></p>
<ul>
<li><a href="#3.0">Fetch Image List</a></li>
<li><a href="#3.1">Create GIF</a></li>
<li><a href="#3.2">Create Video</a></li>
<li><a href="#3.3">Composite Slice</a></li>
<li><a href="#3.4">Image Triage</a></li>
</ul>
<img width="490" height="701" alt="GRIME-AI_Image_Triage_Options_Dialog" src="https://github.com/user-attachments/assets/0373ee3f-4191-415b-81ef-ddaaa888093c" />

<p>Most tools referenced on this page can be found in the <strong>Data Exploration</strong> window <img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="2.5%"> , which can be accessed through the navigation bar. The Data Exploration window can be seen below.</p><br>
<img src="graphics/GRIME-AI-Data-Exploration-Tab.png" width="80%">

<a id="3.0"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Fetch Image List</h2>
<p><strong>Fetch Image List</strong> grabs a chosen folder to be used for several processes within GRIME AI.</p>
<p>After selecting a folder and hitting Fetch Image List, a progress bar should appear. When the progress bar is completed, the following window should appear:</p>
<img width="50%" alt="GRIME-AI-Image-Navigation-Tab-Ex_Beta16" src="https://github.com/user-attachments/assets/c5e187b2-a46f-4939-9068-3da3d0da92ec" />

<p><strong>Image Index</strong> corresponds to the current image within the folder. To preview the image of the selected index, go to the Image Analysis tab <img style='vertical-align:middle;' src='graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, located on the navigation bar.</p>
<p>The <strong>Image Navigation</strong> tool can also be accessed from the navigation bar: <img style='vertical-align:middle;' src='graphics/GRIME-AI_Image_Navigation_Nav_Thumb.png' width="4%"></p>
<p>The <strong>Reset Index</strong> button sets the Image Index back to 1.</p>
<p><strong>Play</strong> increases the index incrementally until it reaches the max value, or is stopped by the <strong>STOP</strong> button. <em>(Feature not working as of 0.0.5.11d)</em></p>
<p><strong>Images Retrieved</strong> displays the number of images retrieved from the selected folder.</p>
<p><strong>Close</strong> exits the current window.</p>

<a id="3.1"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Create GIF</h2>
<p>The <strong>Create GIF</strong> button makes a GIF using images from the selected folder.</p>
<p>The GIF will be in a Videos folder that is created the first time the Create GIF or Create Videos button is used.</p>
<p>The below GIF was created from a folder of 104 images using this feature.</p>
[[graphics/GRIME-AI_creategifbutton_ex_infiniteloop.gif]]

<a id="3.2"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Create Video</h2>
<p>The <strong>Create Video</strong> button automatically creates a timelapse video using the images in the Images Folder path.</p>
<p>The video will be in a Videos folder that is created the first time the Create GIF or Create Videos button is used.</p>


<a id="3.3"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="4%"> Composite Slice</h2>
<p>The <strong>Composite Slice</strong> tool allows a user to slice a folder full of site images into thin columns. This can be helpful in many ways, like as a first approach to analyzing a site over time, or for extracting color data from different time periods.</p>
<p>After clicking the Composite Slice button on the Data Exploration window, a window similar to the following will appear.</p>
<img src="graphics/GRIME-AI-Composite-Slice-Ex1.png" width="50%">

<p>After choosing the position to create columns from, and the width of the slices, click Generate and the composite image will be exported.</p>
<p>Below is an example of an image created using the Composite Slice feature, with the column in the center of the image.</p>
<img src="graphics/CompositeImage%20-%202025-01-21T13_28_26.935003-0.jpg" width="70%">

<a id="3.4"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Image_Triage_Nav_Thumb.png' width="4%"> Image Triage</h2>
<p><strong>Image Triage</strong> checks every image in a folder and marks the poor-quality ones (blurry, too dark, too bright, overexposed or with a dominant color cast), so only useful images go on to analysis.</p>
<p><strong>Image Triage</strong> can be found using its associated button on the navigation bar <img style='vertical-align:middle;' src='graphics/GRIME-AI_Image_Triage_Nav_Thumb.png' width="2.5%">, in the <strong>Data Exploration</strong> <img style='vertical-align:middle;' src='graphics/GRIME-AI_Folder_Operations_Nav_Thumb.png' width="2.5%"> window, or under the <strong>Tools</strong> option on the top of the GRIME AI window (see below image).</p>
<img src="graphics/GRIME-AI_Triage_Images_Tools_Screenshot.png" width="20%">
<p>The <strong>Image Triage Options</strong> window below opens. Its default settings are shown. Click <strong>OK</strong> to run triage. If no poor-quality images are found, a message says so.</p>
<img src="graphics/GRIME-AI_Image_Triage_Options_Dialog.png" width="45%">
<hr>
<h3>Output</h3>
<ul>
<li><strong>Generate report</strong> saves a report in the image folder: a CSV file and an Excel workbook with the scores for every image processed, and a JSON file with the triage settings used. See <a href="#3.4.1">Triage report</a> below.</li>
<li><strong>Move bad images</strong> moves poor-quality images into a <em>MovedImages</em> subfolder so they are excluded from downstream processing. Nothing is deleted.</li>
</ul>
<hr>
<h3>Alignment</h3>
<ul>
<li><strong>Correct alignment</strong> detects camera rotation and shift between each image and a reference image. Click <strong>Browse</strong> to select a known-good reference image from the same camera.</li>
<li><strong>Rotation threshold (&deg;)</strong>: images rotated more than this many degrees from the reference get an aligned copy saved in a <em>warp</em> subfolder. The default is 0.25.</li>
<li><strong>Save alignment overlays</strong> saves diagnostic images, in a <em>poly</em> subfolder, showing how each image was matched to the reference.</li>
</ul>
<img src="graphics/GRIME-AI_Polyline_Ex1.jpg" width="80%">
<hr>
<h3>Blur detection</h3>
<p>GRIME AI has two blur detectors. They measure blur in different ways, so each catches cases the other can miss.</p>
<ul>
<li><strong>Blur detection (edge-based)</strong> measures how strong the edges in an image are. An image whose edge score is below the slider value is blurry. Moving the slider toward <em>More sensitive</em> marks more images as blurry. The range is 0 to 5000 and the default is 150. Use <strong>Calibrate</strong> to find the best value for your camera.</li>
<li><strong>Blur detection (frequency-based)</strong> has no setting. It compares each image's fine detail with the median of all the images in the folder, and marks images far below the median as blurry. A calibration made with the same focus region keeps this comparison within limits set from your labeled images. Folders with fewer than 30 images use the edge-based detector only.</li>
</ul>
<p>When both detectors are on, an image is blurry only when both say so. Low-contrast scenes such as snow or fog lower the edge-based score even when the image is sharp; requiring both keeps those images. When only one detector runs, its result is used.</p>
<hr>
<h3>Brightness</h3>
<p>Two sliders share one 0 to 255 brightness scale, which is the image's average brightness.</p>
<ul>
<li><strong>Too bright</strong> (orange, top): images brighter than this value are poor quality. The colored part of the bar, from the pointer to the right end, is the poor-quality range. Dragging left is more sensitive. The default is 215.</li>
<li><strong>Too dark</strong> (blue, bottom): images darker than this value are poor quality. The colored part of the bar, from the left end to the pointer, is the poor-quality range. Dragging right is more sensitive. The default is 40.</li>
</ul>
<p>Images between the two values are kept. You can drag a pointer, click anywhere on a bar, or type a value in the box beside it. <strong>Too dark</strong> always stays below <strong>Too bright</strong>.</p>
<hr>
<h3>Exposure</h3>
<ul>
<li><strong>Check exposure</strong> marks an image as poor quality when a large part of it is overexposed (near pure white). <strong>Overexposed area limit</strong> sets how large: at the default of 40%, an image is poor quality when more than 40% of it is near pure white.</li>
</ul>
<p>This is different from <strong>Too bright</strong>, which looks at average brightness. Snow is bright on average but keeps its texture, so it stays under the overexposed area limit. With <strong>Check exposure</strong> on, <strong>Too bright</strong> can be set high to keep snow scenes while overexposed images are still caught.</p>
<hr>
<h3>Color balance</h3>
<ul>
<li><strong>Check color balance</strong> marks an image as poor quality when one color dominates it, such as sunrise or sunset lighting or a camera white balance problem. <strong>Dominant color limit</strong> sets how much: at the default of 50%, an image is poor quality when one color makes up more than 50% of its total color.</li>
</ul>
<hr>
<h3>Calibrate and focus region</h3>
<ul>
<li><strong>Calibrate...</strong> opens the calibration tool, which sets the blur and brightness values from your own labeled images.</li>
<li><strong>Use focus region</strong> restricts blur scoring to the focus region defined in Calibrate. It is enabled only after a focus region has been saved.</li>
</ul>
<hr>
<a id="3.4.1"></a><h3>Triage report</h3>
<p>With <strong>Generate report</strong> checked, each run saves three files in the image folder, named <em>ImageTriage_&lt;date&gt;_&lt;time&gt;</em>:</p>
<ul>
<li>a <strong>CSV</strong> file with one row per image,</li>
<li>an <strong>Excel workbook</strong> with the same rows on a <em>Triage Results</em> worksheet (file names are clickable links) and the run's settings on a <em>Triage Settings</em> worksheet,</li>
<li>a <strong>JSON</strong> file with the run's settings.</li>
</ul>
<p>The report columns are:</p>
<table>
<tr><th>Column</th><th>What it holds</th></tr>
<tr><td>Blur Score (frequency-based)</td><td>Frequency-based blur score. Blank when that detector did not run.</td></tr>
<tr><td>Blur Attrib.</td><td><em>Blurry</em> or <em>Nominal</em></td></tr>
<tr><td>Blur Score (edge-based)</td><td>Edge-based blur score</td></tr>
<tr><td>Brightness</td><td>Average brightness, 0 to 255</td></tr>
<tr><td>Brightness Attrib.</td><td><em>Too Dark</em>, <em>Too Bright</em> or <em>Nominal</em></td></tr>
<tr><td>Overexposed Area (%)</td><td>Percentage of the image that is near pure white. Blank when Check exposure is off.</td></tr>
<tr><td>Overexposed Attrib.</td><td><em>Overexposed</em> or <em>Nominal</em></td></tr>
<tr><td>Dominant Color (%)</td><td>Share of total color taken by the strongest color</td></tr>
<tr><td>Color Balance Attrib.</td><td><em>Color Imbalance</em> or <em>Nominal</em></td></tr>
<tr><td>Quality</td><td><em>Review</em> for a poor-quality image, otherwise <em>Nominal</em></td></tr>
<tr><td>Rotation, H. Shift, V. Shift</td><td>Rotation and shift from the reference image, when Correct alignment is on</td></tr>
<tr><td>Filename</td><td>The image file</td></tr>
<tr><td>Moved</td><td><em>Y</em> if the image was moved to MovedImages, otherwise <em>N</em></td></tr>
</table>

<br><p><a href="#start-of-content">Back to Top</a></p>
