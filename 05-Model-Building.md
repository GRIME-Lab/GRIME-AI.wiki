<p><em>Below are the tools associated with model building in GRIME AI:</em></p>

<ul>
<li><a href="#5.1">Train Model</a></li>
</ul>

<a id="5.1"></a><h2>Train Model</h2>
<p>The <strong>Train Model</strong> tab trains image segmentation models from a ground truth annotation file (in COCO format) and the original images listed in that file. Click the <img src="graphics/GRIME-AI_Green_Brain_Nav_Thumb.png" width="3%"> symbol on the navigation bar to open the <strong>ML Image Processing</strong> window.</p>

<img src="graphics/GRIME-AI-ML-Image-Processing-Train-Model-Screenshot.png" width="100%">

<h3>1. Select the Dataset Directory</h3>

<ul>
<li>Enter the path to a folder at the top of the window, or click <b>Browse</b>.
The folder can hold one or more (training) image folders. The following illustrates
the recommended file structure.</li>

<img src="graphics/GRIME-AI-Train-Folder-Structure.png" width="30%">

<li>A (training) image folder must contain an annotation file and the original 
images listed in the annotation file in order to be detected by GRIME AI.</li>

<img src="graphics/GRIME-AI-Train-Model-Train-Folder.png" width="30%">

<li>GRIME AI searches the folder and its subfolders, and lists every image folder it finds under <b>Available Image Folders</b>. Expand a folder to see its image count and the labels in its annotation file. If you have selected the 
exact image folder that contains only an annotation file and images, 
a single period (".") may appear in the available image folders.</li>
<li>Move the folders you want to train on to <b>Selected Image Folders</b> with the <b>Move to Right</b> button, and back with <b>Move to Left</b>. <b>Validate</b> checks the selected folders before training. <b>Reset</b> clears the selection.</li>
<img src="graphics/GRIME-AI-ML-Image-Processing-Selected-Image-Screenshot.png" width="70%">
</ul>

<h3>2. Select the Model Architecture</h3>
<p>
Select one of the available model architectures under <b>Model Selection</b>:
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Model-Selection-Screenshot.png" width="30%">

<p>
<img style="vertical-align:middle;" src="graphics/Disclaimer.png" width="4%">
<b>Note:</b> While GRIME AI supports training SAM2, SegFormer with LoRA, and YOLOv11-seg models, only the SAM2 training workflow has been extensively tested and validated. Support for SegFormer with LoRA and YOLOv11-seg is currently considered experimental and may contain bugs or incomplete functionality.
</p>

<h3>3. Select the Label</h3>
<p>
Before running the training, use the dropdown under <b>Label Selection</b> to choose the category the model will learn to segment.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Label-Selection-Screenshot.png" width="30%">

<h3>4. Configure Holdout Seasons (Optional)</h3>
<p>
A user may optionally designate one or more seasons as holdout datasets to evaluate model performance under unseen seasonal conditions. Move a season from <b>Available</b> to <b>Hold-out</b> to hold it out.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Holdout-Seasons-Selection-Screenshot.png" width="30%">

<h3>5. Configure Training Parameters</h3>
<p>
The <b>Training Parameters</b> section has two tabs that set the same values. <b>Advanced</b> shows every setting on one page. <b>Guided</b> walks through the settings in four steps and explains each one. Changes made on the Guided tab apply immediately and appear on the Advanced tab. The Guided tab opens first when no model name has been entered yet. Model-specific settings (Backbone Size, Loss Function, Blob Filter and LoRA) are set on the Advanced tab only. For most users, the default values are a suitable starting point.
</p>
<p>Training requires a GPU. AdamW is the optimizer for all training runs.</p>

<h4>Advanced tab</h4>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-Parameters-Screenshot.png" width="60%">
<ul>
<li><b>Model Name</b>: a name for this training run. It is used to name the trained model and its output files, so you can find them later.</li>
<li><b>Learning Rates</b>: how big each adjustment to the model's weights is. Enter several values separated by commas to train one run per rate.</li>
<li><b>Weight Decay</b>: mild regularization that discourages the model from memorizing the training images. 0.01 is a common default.</li>
<li><b>Number of Epochs</b>: how many full passes are made through the training images.</li>
<li><b>Batch Size</b>: how many images are processed at once. Larger is faster but uses more GPU memory; halve it if you run out of GPU memory.</li>
<li><b>Early Stopping</b> and <b>Patience</b>: stop training when validation loss stops improving, after waiting this many epochs without improvement. An epoch counts as an improvement only when validation loss drops below its value at the last improvement by more than a set multiple of the noise, so random ups and downs do not keep training going. The noise is the scatter of validation loss around its trend, a decaying curve or a straight line, whichever fits better. The multiple is the <code>improvement_threshold_sigmas</code> setting in the site configuration. Until there are enough epochs to estimate the noise (5), any decrease counts.</li>
<li><b>Backbone Size</b> (SegFormer only): the size of the SegFormer base model, from <b>b0</b> (smallest and fastest) to <b>b5</b> (largest). Larger sizes use more GPU memory and take longer to train. The base model is downloaded the first time a size is used. The size is saved in the trained model, and segmentation uses the same size automatically.</li>
<li><b>Loss Function</b> (SegFormer only): how training measures the difference between the predicted mask and the annotation.
<ul>
<li><b>ce_dice</b> (default): cross-entropy plus Dice</li>
<li><b>ce_focal</b>: cross-entropy plus focal loss</li>
<li><b>ce_tversky</b>: cross-entropy plus Tversky loss</li>
<li><b>focal</b>, <b>tversky</b> or <b>dice</b>: that loss alone</li>
</ul>
SAM2 training always uses its own fixed loss (BCE plus Dice plus a score term), whatever this setting shows.</li>
<li><b>Validation Overlays</b>, <b>Overlay Interval (epochs)</b> and <b>Overlay Samples</b>: when overlay images (the model's predicted mask drawn on a validation image) are written, and how many. Overlay Interval is used only when Validation Overlays is set to every N epochs.</li>
<li><b>LR Scheduler</b>, <b>LR Reduction Factor</b>, <b>LR Scheduler Patience</b> and <b>Minimum LR</b>: the scheduler lowers the learning rate when validation loss stops improving. The reduction factor sets how much (0.50 cuts it in half), the patience sets how many epochs it waits first, and the minimum is the lowest rate it will set. Keep the scheduler's patience below the early-stopping patience, or training stops before the rate is ever lowered.</li>
<li><b>Best Checkpoints to Keep</b>: how many of the best-scoring model snapshots are kept. Older or worse snapshots are deleted to save disk space.</li>
</ul>

<h4>Guided tab</h4>
<p>Click a step to open it. The line beside each step's title summarizes its current settings.</p>
<table>
<tr><td align="center"><b>1. Basics</b><br><img src="graphics/GRIME-AI-ML-Image-Processing-Guided-1-Basics.png" width="100%"></td>
<td align="center"><b>2. Optimization</b><br><img src="graphics/GRIME-AI-ML-Image-Processing-Guided-2-Optimization.png" width="100%"></td></tr>
<tr><td align="center"><b>3. LR schedule &amp; early stopping</b><br><img src="graphics/GRIME-AI-ML-Image-Processing-Guided-3-LR-Schedule.png" width="100%"></td>
<td align="center"><b>4. Outputs &amp; checkpoints</b><br><img src="graphics/GRIME-AI-ML-Image-Processing-Guided-4-Outputs.png" width="100%"></td></tr>
</table>
<ul>
<li><b>1. Basics</b>: the GPU GRIME AI will use, the model name, the number of epochs and the batch size. If no GPU is found, this step says so; training requires a GPU.</li>
<li><b>2. Optimization</b>: the learning rate(s) and weight decay.</li>
<li><b>3. LR schedule &amp; early stopping</b>: the learning rate scheduler and early stopping.</li>
<li><b>4. Outputs &amp; checkpoints</b>: validation overlays and the number of checkpoints to keep.</li>
</ul>

<h4>Blob Filter</h4>
<p>
The <b>Blob Filter</b>, at the bottom of the Training Parameters section, removes segmented regions that are far from where the label appears in the training images. Select <b>Computed</b> to let GRIME AI compute the radius, or <b>Manual</b> to enter the <b>Radius</b> yourself.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Blob-Filter-Screenshot.png" width="60%">

<h3>6. Configure LoRA Hyperparameters (SegFormer)</h3>
<p>
The <b>LoRA Hyperparameters</b> section applies when training a <b>SegFormer w/LoRA</b> model, and is grayed out for SAM2. LoRA is on by default; clear <b>Use LoRA</b> to train without it. The rank, alpha, dropout, bias and target modules control how the LoRA adapters are applied during fine-tuning and are primarily intended for advanced users.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-LoRA-Hyperparameters-Screenshot.png" width="30%">

<h3>7. Configure the Training Split</h3>

<p>
The <b>Training Splits</b> section sets the percentage of the images used for training and for validation. Click the link button between the two values to link or unlink them. When they are linked, changing one percentage updates the other so the total is always 100%. When they are unlinked, each can be set on its own. In most cases, keep the values linked.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-Splits-Screenshot.png" width="30%">

<h3>8. Train the Model</h3>
<p>
Once all training settings have been configured, click the <b>Train</b> button, located beneath the <b>Holdout Seasons</b> section, to begin training.
</p>

<p>
A <b>Training in Progress</b> window will appear, displaying the current training status and percentage completion. The total training time will vary depending on the selected model architecture, dataset size, and available computing resources.
</p>
<img src="graphics/GRIME-AI-ML-Image-Processing-Training-In-Progress-Screenshot.png" width="30%">

<p>
When training finishes, the trained model, its training report and its model card are saved in the <b>models</b> folder of the active recipe. Each architecture has its own subfolder, and each training run gets its own folder named with the date and time of the run and the model name. For example, a SAM2 model named COMO is saved in <em>models/sam2/&lt;date&gt;_&lt;time&gt;_COMO</em>.
</p>
<img src="graphics/GRIME-AI-ML-New-Model-location-Screenshot.png" width="75%">

<h3>9. Review the Training Results</h3>
<p>Epochs are numbered starting at 1 in all training output. Each training run's folder holds:</p>
<ul>
<li><b>Checkpoints</b> (<em>.torch</em> files): the best-scoring models, ranked by lowest validation loss, up to the number set in <b>Best Checkpoints to Keep</b>. A checkpoint is saved every time validation loss reaches a new low, whether or not early stopping counts it as an improvement. Use the best checkpoint for segmentation.</li>
<li><b>Run configuration</b> (<em>_configuration.txt</em>): the settings used for the run.</li>
<li><b>Training report</b> (a PDF named <em>&lt;date&gt;_&lt;time&gt;_&lt;model name&gt;_Training_Report</em>, followed by the learning rate): an overall status (Good, Warning or Critical) and:
<ul>
<li>the saved best checkpoint and a summary of the final epoch</li>
<li>the dataset, model parameters and annotation categories</li>
<li><b>Findings</b>, such as overfitting, underfitting, a plateau or unstable validation results</li>
<li>whether validation loss has levelled off, or how many more epochs are needed for the next meaningful decrease. This uses the same test as early stopping.</li>
<li><b>Suggestions</b> and <b>Recommended Settings for Next Run</b></li>
<li>the training graphs</li>
</ul></li>
<li><b><em>graphs</em> folder</b>: loss and accuracy curves, a confusion matrix, precision-recall, ROC and F1 curves, IoU and Dice curves, and the per-epoch metrics as CSV files.</li>
<li><b><em>validation_overlays</em> folder</b>: the model's predictions drawn on validation images, written as set in <b>Validation Overlays</b>. Files marked <em>best_ep###</em> come from the saved model.<br><img src="graphics/GRIME-AI-ML-Validation-Overlays-Folder-Screenshot.png" width="70%"></li>
<li><b><em>diagnostics</em> folder</b>: the split manifest, which lists every training and validation image with its SHA-256 hash, and a centroid diagnostic.</li>
<li><b>Model card</b> (SAM2 models), as a Markdown file and a PDF. It records the base model, target category, training data (image counts, split, dates, months and times of day covered), training settings, validation results, limitations and the files in the model folder. The Markdown file follows the Hugging Face model card format; rename it to <em>README.md</em> to publish the model on Hugging Face. Fields the training run cannot know (who developed the model, the license of the source imagery, out-of-scope uses and the citation) are marked for the model author to complete.</li>
</ul>

To begin using these new models see <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/06-Model-Deployment"> GRIME AI Model Deployment </a> 


<br><p><a href="#start-of-content">Back to Top</a></p>
