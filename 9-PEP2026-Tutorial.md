</a><h2>Access Virtual Desktop (if needed)</h2>
<p> If you are using browser-based computing resources, you can use your guest credentials and instructions at <a href="https://hcc.unl.edu/docs/Events/2026/pep2026/"> HCC OnDemand - HCC-DOCS </a> to log in and access your virtual desktop. Note that guest credentials will not use Duo authentication. Once logged in, proceed to the HCC OnDemand directions for starting up a virtual desktop. </p>

<p> When requesting your virtual desktop resources, enter the following settings:
<ul>
<li>Request RAM in GB: 16 GB</li>
<li>Partition selection = gpu</li>
<li>GRES = gpu</li>
</ul>
</p>

<img src="graphics/Disclaimer.png" width="20px" style="vertical-align:bottom; margin-right:6px;">
<strong>Note:</strong> The "Reservation = PEP2026" is not active yet, so when trying before workshop, you will not enter that info when requesting resources.
It will be available during the workshop.

<p> Once the virtual desktop is launched, open the terminal (terminal emulator) and enter the following commands:
<ul>
<li>module purge</li>
<li>module load grime-ai</li>
<li>grime-ai</li>
</ul>
After a few seconds, you should see text appearing in the terminal window. After perhaps a minute, you should see the GRIME AI interface appear.
</p>

</a><h1>Try these steps to test out GRIME AI</h1>

<ol>
<li><a href="https://github.com/JohnStranzl/GRIME-AI/wiki/2-Data-Retrieval#2.3">Try downloading images from NEON/Phenocam Sites</a>.</li>
<li><a href="https://github.com/JohnStranzl/GRIME-AI/wiki/3-Data-Preparation#3.0">Load your downloaded images in GRIME AI</a>.</li>
<li><a href="https://github.com/JohnStranzl/GRIME-AI/wiki/3-Data-Preparation#3.3">Create a Composite Slice image</a>.</li>
<li>**[Optional]** <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/5-Model-Building">Tune a SAM2 Model</a>.</li>
</ol>

<a id="9.0"></a><h2>How to tune a SAM2 model with GRIME AI</h2>

<p>First, if using a virtual desktop, look in ~/Documents/GRIME-AI/SAMPLE_DATASETS to find a sample model training dataset. Or, if on your own computer, <a href="https://gaugecam.org/wp-content/uploads/PEP2026_sample_data/NEON.D13.COMO_TRAIN_data_only.zip">
download a sample model training dataset</a>. Unzip the sample training data files, noting the location (file path) 
of the uncompressed folder.</p>

<p><img src="graphics/GRIME-AI_Green_Brain_Nav_Thumb.png" width="3%">
Click the Deep Learning ("brain") icon on the GRIME AI toolbar.</p>

<p>Use the browse button to navigate to the folder containing the uncompressed training data folder. <br>
<img src="graphics/PEP2026_demo_select_model_training_data.png" width="80%"></p>

<p>Move the training data folder into the Selected Images Folders window. 
Be sure to select "Staff" from the dropdown label selector. For the first run, we
suggest choosing <12 epochs in case model training is slow on your computer. Then, to 
train a model, click the "Train" button.<br>
<img src="graphics/PEP2026_demo_select_model_parameters.png" width="80%"></p>

<p>After a few moments, a status wheel should appear. 
Watch the debug terminal (black screen) to see the modeling process proceed. Please send us any errors you encounter!</p>

<p>Once the model is complete, you should find it in the Documents folder on your computer. 
There will also be model diagnostic plots and subfolders with example model outputs (image overlays).
Check to see if the model was successful in identifying the staff gauge in these images!
An example directory path is "C:\Users\computerusername\Documents\GRIME-AI\Models\sam2\20260121_114911_TEST_01".</p>

<p>More details about the model training and deployment can be found in <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/5-Model-Building"> GRIME-AI Model Building </a> and <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/6-Model-Deployment"> GRIME-AI Model Deployment </a>.







