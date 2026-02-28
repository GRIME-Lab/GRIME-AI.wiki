<p><em>Below are the tools associated with model deployment in GRIME AI:</em></p>
<ul>
<li><a href="#6.0">Segment Images</a></li>
<li><a href="#6.1">COCO Generation</a></li>
</ul>

<a id="6.0"></a><h2><img style='vertical-align:middle;' src='graphics/GRIME-AI_Green_Brain_Nav_Thumb.png' width="4%">Segment Images</h2>

<p>The <strong>Segment Images</strong> tab allows for automatic segmentation of images using locally stored machine learning models. Currently two model related file formats are supported: <em>.torch</em> and <em>.pth</em></p>

<img src="graphics/GRIME-AI-ML-Image-Processing-Segment-Images.jpeg" width="70%">

<h3>1) Choose a Model</h3>
<ul>
  <li>Under <b>Select Model</b>, click <b>Browse</b> and select a trained model file (e.g., a <code>.torch</code> file).</li>
  <li>The selected file path will appear in the <b>Select Model</b> field.</li>
</ul>

<h3>2) Select a Folder of Images</h3>
<ul>
  <li>Under <b>Select Folder with Images</b>, click <b>Browse</b> and select the folder containing images you want to segment.</li>
  <li>Select the <b>folder</b>, not individual images.</li>
</ul>

<h3>3) Select the Target Label</h3>
<ul>
  <li>In the <b>Labels</b> panel (right side), choose the label/class you want to segment (e.g., <code>water</code>, <code>staff</code>).</li>
  <li>The selected label determines which class the model will generate masks for.</li>
</ul>

<h3>4) Configure Output Options (Optional)</h3>
<p>Under <b>Output Options</b>, choose what to save during inference:</p>
<ul>
  <li><b>Save Predicted Masks</b> - saves the generated masks for each image.</li>
  <li><b>Save Probability Maps</b> - saves probability/confidence outputs (if available for the model).</li>
  <li><b>Copy Original Images</b> - copies the original images alongside outputs for easier packaging/review.</li>
</ul>

<h3>5) Run Segmentation</h3>
<ul>
  <li>Click <b>Segment Images</b> to start processing the selected folder.</li>
</ul>

<h3>Model Metadata</h3>
<p>
  The <b>Model Metadata</b> panel (bottom-right) displays helpful information about the selected model, such as:
</p>
<ul>
  <li>available categories/labels,</li>
  <li>training settings (e.g., learning rate, epochs),</li>
  <li>validation metrics (e.g., val loss, accuracy, mIoU),</li>
  <li>target category name and base model.</li>
</ul>

<a id="6.1"></a><h2>COCO Generation</h2>

<p>
  The <b>COCO 1.0 Generator</b> tab allows users to generate COCO-format annotation files 
  from existing images and mask files. These COCO files can then be used for model training 
  within GRIME-AI or external deep learning frameworks.
</p>

<img src="graphics/GRIME-AI-ML-Image-Processing-COCO-Generator.png" width="70%">

<h3>1) Select Image Folder</h3>
<ul>
  <li>Click <b>Browse</b> next to <i>Enter folder path for images (and masks)...</i>.</li>
  <li>Select the folder containing the images to be annotated.</li>
  <li>If masks are stored within the same directory, they may be detected automatically.</li>
</ul>

<h3>2) Select Mask File or Folder</h3>
<ul>
  <li>Click <b>Browse</b> next to <i>Enter mask file path...</i>.</li>
  <li>Select the corresponding mask file or mask directory.</li>
</ul>

<h3>3) Use Single Mask File (Optional)</h3>
<ul>
  <li>Enable <b>Use Single Mask File</b> if all annotations are stored within one combined mask file.</li>
  <li>Leave unchecked if each image has its own corresponding mask file.</li>
</ul>

<h3>4) Generate COCO Annotations</h3>
<ul>
  <li>Click <b>Generate COCO Annotations</b> to create the COCO <code>.json</code> annotation file.</li>
  <li>The generated file can be used in the <b>Train Model</b> tab or exported for use in other machine learning workflows.</li>
</ul>

<h3>Notes</h3>
<ul>
  <li>Ensure image filenames match their corresponding mask filenames.</li>
  <li>Binary masks should follow consistent labeling conventions before generating COCO files.</li>
  <li>COCO output follows the standard COCO dataset structure (images, annotations, categories).</li>
</ul>

<br><p><a href="#start-of-content">Back to Top</a></p>
