<p><em>Below are the tools associated with model building in GRIME AI:</em></p>

<ul>
<li><a href="#5.1">Train Model</a></li>
</ul>

<a id="5.1"></a><h2>Train Model</h2>
<p>The <strong>Train Model</strong> tab allows for the building of automatic image 
segmentation models using a ground truth annotation file (in COCO format) and 
original images listed in the annotation file. Open the Deep Learning tab by clicking the <img src="graphics/GRIME-AI_Green_Brain_Nav_Thumb.png" width="3%"> symbol on the navigation bar. 
The ML image Processing page will open. </p>

<img src="graphics/GRIME-AI-ML-Image-Processing-Train-Model-Screenshot.png" width="100%">

<h3>1. Select the Dataset Directory</h3>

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
<li>The detected datasets will appear under Available Image Folders. The desired dataset(s) can then be moved to the Selected Image Folders panel using the <b>Move to Right</b> button. The <b>Validate</b> button may be used to verify the selected dataset before training, while <b>Reset</b> clears the current selection.</li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Selected-Image-Screenshot.png" width="70%">
</ul>

<h3>2. Select the Model Architecture</h3>
<p>
A user can select one of the available model architectures:
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Model-Selection-Screenshot.png" width="30%">

<p>
<img style="vertical-align:middle;" src="graphics/Disclaimer.png" width="4%">
<b>Note:</b> While GRIME-AI supports training SAM2, SegFormer with LoRA, and YOLOv11-seg models, only the SAM2 training workflow has been extensively tested and validated. Support for SegFormer with LoRA and YOLOv11-seg is currently considered experimental and may contain bugs or incomplete functionality.
</p>

<h3>3. Select the Label</h3>
<p>
Before running the training, it is important to use the dropdown on the Label Selection to ensure it is set to the desired category.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Label-Selection-Screenshot.png" width="30%">

<h3>4. Configure Holdout Seasons (Optional)</h3>
<p>
A user may optionally designate one or more seasons as holdout datasets to evaluate model performance under unseen seasonal conditions.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Holdout-Seasons-Selection-Screenshot.png" width="30%">

<h3>5. Configure Training Parameters</h3>
<p>
The Training Parameters section allows a user to customize how the model is trained. Before training begins, a unique <b>Site Name</b> should be provided. This name is used to identify the trained model and its associated output files. Additional settings include the learning rate, optimizer, weight decay, number of training epochs, batch size, validation frequency, model save frequency, early stopping, patience, and the computing device (CPU or GPU). These parameters control the training process and can influence model performance, training time, and resource usage. For most users, the default values provide a suitable starting point, while advanced users may adjust these settings to optimize training for their specific dataset.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-Parameters-Screenshot.png" width="70%">

<h3>6. Configure Additional Parameters</h3>
<p>
The <b>Additional Parameters</b> section provides model-specific settings that can be used to further customize the training process. When training a <b>SegFormer with LoRA</b> model, users can configure LoRA hyperparameters such as the rank, alpha, dropout, bias, and target modules. These parameters control how the LoRA adapters are applied during fine-tuning and are primarily intended for advanced users. In addition, the <b>Blob Filter</b> can be used to remove small segmented regions or noise from the training masks by specifying a filtering radius manually or allowing GRIME-AI to compute an appropriate value automatically. For most users, the default settings are recommended unless a specific training workflow requires further customization.
</p>
<div style="display:flex; justify-content:space-between; gap:20px;">

<div style="text-align:center; width:48%;">
<b>Blob Filter</b><br><br>
<img src="graphics/GRIME-AI-ML-Image-Processing-Blob-Filter-Screenshot.png" width="30%">
</div>

<div style="text-align:center; width:48%;">
<b>LoRA Hyperparameters</b><br><br>
<img src="graphics/GRIME-AI-ML-Image-Processing-LoRA-Hyperparameters-Screenshot.png" width="30%">
</div>

</div>

<h3>7. Configure the Training Split</h3>

<p>
The Training Splits section allows a user to specify the percentage of the dataset allocated for training and validation. When the <b>Link</b> option is enabled, adjusting one percentage automatically updates the other so that the total always equals 100%. If the <b>Unlink</b> option is selected, the training and validation percentages can be adjusted independently, allowing the combined total to differ from 100%. In most cases, it is recommended to keep the values linked to ensure the entire dataset is allocated appropriately for model training and validation.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-Splits-Screenshot.png" width="30%">

<h3>8. Train the Model</h3>
<p>
Once all training settings have been configured, a user can select the <b>Train</b> button, located beneath the <b>Holdout Seasons</b> section, to begin the model training process.
</p>

<p>
A <b>Training in Progress</b> window will appear, displaying the current training status and percentage completion. The total training time will vary depending on the selected model architecture, dataset size, and available computing resources.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-In-Progress-Screenshot.png" width="30%">

<p>
Upon successful completion, the trained model and its associated metadata are automatically saved within the Models directory of the GRIME-AI installation. Models are organized into architecture-specific subdirectories based on the selected training model. For example, newly trained SAM2models are saved in the "Models/sam2" folder.
</p>
<img src="graphics/GRIME-AI-ML-New-Model-location-Screenshot.png" width="75%">

To begin using these new models see <a href="https://github.com/JohnStranzl/GRIME-AI/wiki/6-Model-Deployment"> GRIME-AI Model Deployment </a> 


<br><p><a href="#start-of-content">Back to Top</a></p>

