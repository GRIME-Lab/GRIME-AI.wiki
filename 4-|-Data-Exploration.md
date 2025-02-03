<h2>Data Exploration Index</h2>
<p><em>Below are the tools associated with data exploration in GRIME-AI:</em></p>
<ul>
<li><a href="#4.1">Feature Extraction</a></li>
<li><a href="#4.2">Mask Generation</a></li>
<li><a href="#4.3">Edge Detection</a></li>
<li><a href="#4.4">Water Level</a></li>
</ul>

<a id="4.1"></a><h2>Feature Extraction</h2>
<p>Feature Extraction is a tool for extracting visual information like color, intensity, and texture from a region of interest in an image. The Feature Extraction tool works in tandem with the Image Analysis tab <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, so both must be opened to extract image features. Before utilizing Feature Extraction, a reference folder must also be chosen in the Data Exploration tab. Below is an example of the Image Analysis tab open with a successful image fetch.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_ImageAnalysisTab_Window.png" width="80%"><br>
<p>After clicking the Color Segmentation button on the navigation bar, the below window should appear.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/Capture.PNG" width="30%">
<hr>
<p>This window has several options, which will be broken down into detail, starting with the <strong>Define ROI</strong> field.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_select_features_top_portion.PNG" width="30%">
<p>A ROI is a <em>region of interest</em> used for visual analysis. Any number of ROIs can be created, to analyze different sections of an image.</p>
<p>Each ROI should be given a name, to be typed into the <strong>Name</strong> field. Although the names are arbitrary, descriptive names are recommended.</p>
<p><strong>Color Clusters</strong>, located to the right of the Name field, are used to find average colors within the ROI. By increasing or decreasing the amount, more or fewer color clusters will be shown.</p>
<p>The <strong>Shape</strong> field changes the shape of the ROI to be used. Currently there are two options: Rectangle, and Ellipse. These are self explanatory, and one can be chosen per ROI.</p>
<p>The final fields are for quality of life.</p>
<p><strong>Display ROIs</strong> displays an outline of the ROI on the left window of the Image Analysis tab. <strong>Display ROI Colors</strong> displays the colors from the color cluster in the right window of the Image Analysis tab. <strong>Delete All ROIs</strong> wipes all current ROIs.<p>

<hr>

<p>Several pieces of visual data can be extracted from a whole image or from a ROI within an image.</p>
<p><strong>Feature Calculations</strong> gives all current options for visual feature extraction.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Feature_Calculations_Screenshot.PNG" width="30%">
<ul>
<li><strong>Region Select</strong> allows for the selection of either the entire image, or a ROI for feature extraction.</li>
<li><strong>Feature Select</strong> gives a number of options for types of visual data to be extracted.</li>
<ol>
<li><strong>Shannon Entropy</strong></li>
<li><strong>Intensity</strong></li>
<li><strong>Color (HSV)</strong></li>
<li><strong>Texture</strong></li>
</ol>
<li><strong>Greenness</strong></li>
<ol>
<li><strong>GCC (Greenness Index)</strong></li>
<li><strong>GLI (Green Leaf Index)</strong></li>
<li><strong>ExG (Excess Green Index)</strong></li>
<li><strong>NDVI (Norm. Dif. Veg. Index)</strong></li>
</ol>
</ul>
<p><strong>Build Feature File</strong> creates a CSV with all selected features after being analyzed.</p>

<a id="4.2"></a><h2>Mask Generation</h2>
<p>The mask editor allows for rudimentary segmentation of images. The popup window for the Mask tool can be seen below.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Mask-Editor-Tab.png" width="40%">
<p>Editing with the mask editor requires an image to be open in the Image Analysis tab <img style='vertical-align:middle;' src='https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_ImageAnalysisTab_Closeup.png'>, just like with Feature Extraction.</p>
<p>A <strong>Line Color</strong> must be chosen under the <strong>Drawing</strong> option for each mask polygon.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Mask-Image-Analysis-Ex1.PNG" width="60%">
<p>To preview a mask, hit the Generate Mask button. A new image window will appear under the labeling window, as seen below.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_Mask_Generation_Screenshot.png" width="60%">

<a id="4.3"></a><h2>Edge Detection</h2>
<p>The Edge Detection Methods tool is found on the navigation bar and is used to automatically detect edges of streams and foliage lines in images using a variety of computer vision approaches. The example window can be found below.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI-Edge-Detection-Methods-Ex.PNG" width="30%">
<p>Each radio button in the menu corresponds to a different edge detection method.</p>
<hr>
<p><strong>Canny</strong> is the standard edge detection algorithm. It has a high computing cost, but can be more accurate than Sobel. It works by first applying a Gaussian filter to an image, and then finding edges by comparing gradients of pixels in the image.</p>
<p>Three values are adjustable under the Canny edge detection method: HIGH Threshold, Low Threshold, and Order of Kernel.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_canny_window_screenshot.png">
<p>The process of finding the upper and lower thresholds is called <em>hysteresis</em>. It's also the final process in Canny edge detection.</p>
<p>From the OpenCV official documentation:<ul>
<li><strong>HIGH Threshold: </strong>If a pixel gradient is higher than the upper threshold, the pixel is accepted as an edge.</li>
<li><strong>Low Threshold: </strong>If a pixel gradient value is below the lower threshold, then it is rejected.</li>
<li><strong>Order of Kernel: </strong>If the pixel gradient is between the two thresholds, then it will be accepted only if it is connected to a pixel that is above the upper threshold.</li>
</ul>
</p>
<p>An upper:lower ratio between 2:1 and 3:1 is recommended.</p>
<p>See <a href="https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html">here</a> for more information on Canny.</p>
<hr>
<p><strong>Sobel</strong> is the second built-in edge detection method. It works by calculating the edges within an image as derivatives.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_sobel_window_screenshot.png">
<p>It comes with 4 editable options (which correspond to direction of the derivative): Sobel X, Sobel Y, Sobel XY, and Kernel Size.</p>
<ul>
<li><strong>Sobel X</strong> scans the image on the X-axis, and is concerned with horizontal changes in the pixel gradient.</li>
<li><strong>Sobel Y</strong> scans the image on the Y-axis, and is concerned with vertical changes in the pixel gradient.</li>
<li><strong>Sobel XY</strong> scans the image on a diagonal axis, and is concerned with diagonal changes in the pixel gradient.</li>
</ul>
<p>Kernel size can be set to 1, 3, 5, or 7. A change in the kernel size corresponds to a change in the matrix size used in the differentiation operation.</p>
<p>See <a href="https://docs.opencv.org/3.4/d2/d2c/tutorial_sobel_derivatives.html">here</a> for more information on Sobel.</p>
<hr>
<p>Three additional edge detection methods are featured in GRIME-AI: Laplacian, SIFT, and ORB.</p>
<img src="https://github.com/JohnStranzl/GRIME-AI/blob/main/graphics/GRIME-AI_laplacian_sift_orb.png">
<p><strong>Laplacian</strong> is a derivative of the Sobel derivative. It uses one symmetrical kernel, whereas Sobel uses X and Y. See <a href="https://docs.opencv.org/4.x/d5/d0f/tutorial_py_gradients.html">here</a> for more information.</p></p>
<p><strong>SIFT</strong>: For more information on Sift, see <a href="https://github.com/huajh/sift/blob/master/Distinctive%20image%20features%20from%20scale-invariant%20keypoints%20-%20Lowe%20-%20ijcv04.pdf">this paper</a>.</p>
<p><strong>ORB</strong> is an unpatented alternative to SIFT. See <a href="https://docs.opencv.org/4.x/d1/d89/tutorial_py_orb.html">here</a> for more information.</p>

<a id="4.4"></a><h2>Water Level</h2>
<p>Feature coming soon.</p>

<br><p><a href="#start-of-content">Back to Top</a></p>
