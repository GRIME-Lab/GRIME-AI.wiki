<p><em>Below are links to frequently asked questions (FAQs) and answers.</em></p>
<ul>
<li><a href="#8.1">Is a dedicated GPU required for machine learning in GRIME AI?</a></li>
<li><a href="#8.0">How do I check GPU VRAM on Windows?</a></li>
<li><a href="#8.2">Can I run GRIME AI without a GPU?</a></li>
<li><a href="#8.3">What are the VRAM requirements, and how do I fix &quot;CUDA out of memory&quot;?</a></li>
<li><a href="#8.4">How do I train or run segmentation on a server / HPC with no display?</a></li>
<li><a href="#8.5">Which imagery networks does GRIME AI support?</a></li>
<li><a href="#8.6">Do I need API keys or tokens?</a></li>
<li><a href="#8.7">What image and annotation formats are supported?</a></li>
<li><a href="#8.8">Where are my settings and site configuration stored?</a></li>
</ul>

<a id="8.1"></a><h2>Is a dedicated GPU required for machine learning in GRIME AI?</h2>
Yes. All machine-learning tasks in GRIME AI require a CUDA-capable NVIDIA GPU with <em>dedicated</em> video memory (VRAM). This includes:
<ul>
<li>Training and fine-tuning models (SAM2 or SegFormer).</li>
<li>Running semantic segmentation / inference on imagery.</li>
</ul>
These operations are not practical on a CPU alone. Non-ML features — retrieving imagery, image triage, slicing and compositing, greenness/feature extraction, and browsing — do not require a GPU. To confirm your card has dedicated memory, see <a href="#8.0">How do I check GPU VRAM on Windows?</a>
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.0"></a><h2>How do I check GPU VRAM on Windows?</h2>
1. In Windows, find Task Manager. <br>
<img src="graphics/GPU-check_find_task_manager.png" width="60%"> <br>
2. Open Task Manager and select Performance view.<br>
<img src="graphics/GPU-check_select_performance.png" width="60%"> <br>
3. Click on a GPU in the list on the left. Then check the amount of *dedicated RAM*, if any.<br>
<img src="graphics/GPU-check_dedicated_RAM.png" width="70%"> <br>
4. If GPU(s) on Windows show only *shared* RAM, then you do not have sufficient resources for computationally demanding tasks in GRIME AI.<br>
<img src="graphics/GPU-check_shared_RAM.png" width="70%"> <br>
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.2"></a><h2>Can I run GRIME AI without a GPU?</h2>
Yes, with limits. The application launches and its non-ML workflows run on a CPU-only machine: retrieving imagery (NEON, PhenoCam, USGS HIVIS), image triage, slicing and compositing, feature and greenness extraction, and viewing results. Only the machine-learning steps — training/fine-tuning and segmentation/inference — require a dedicated GPU.
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.3"></a><h2>What are the VRAM requirements, and how do I fix &quot;CUDA out of memory&quot;?</h2>
GRIME AI's segmentation backbones (SAM2-Large and SegFormer) are memory-intensive, so more dedicated VRAM allows larger images and larger batch sizes. A card that reports only <em>shared</em> memory (no dedicated VRAM) is not suitable for ML tasks.<br><br>
If you see a <strong>CUDA out of memory</strong> error during training or segmentation, the model plus the current batch exceeded your GPU's VRAM. Try the following:
<ul>
<li>Reduce the batch size in the site configuration (Training tab, or the Site Config editor / <code>config</code> CLI).</li>
<li>Close other applications that use the GPU.</li>
<li>Use smaller or fewer images per batch.</li>
</ul>
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.4"></a><h2>How do I train or run segmentation on a server / HPC with no display?</h2>
Use the command-line interface (see the <em>Command Line Interface (CLI)</em> page). The <code>train</code> and <code>segment</code> commands run headless — no graphical window is required, and progress is reported on the console instead of a pop-up progress dialog. This makes them suitable for remote servers and HPC batch jobs.
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.5"></a><h2>Which imagery networks does GRIME AI support?</h2>
GRIME AI provides programmatic access to imagery from the National Ecological Observatory Network (NEON), the PhenoCam Network, and the USGS High-Volume Imagery System (HIVIS). It can also work with images stored on your own local or network drives.
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.6"></a><h2>Do I need API keys or tokens?</h2>
To retrieve NEON imagery you will need a NEON API token. A USGS API key is optional and only needed for certain USGS requests. You can enter and manage these credentials in the application under <strong>Connectivity &rarr; API Keys&hellip;</strong>. Imagery already stored on your own drive does not require any key.
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.7"></a><h2>What image and annotation formats are supported?</h2>
Input imagery is read as JPEG (<code>.jpg</code> / <code>.jpeg</code>). Segmentation masks are PNG, and annotations are stored in COCO-format JSON. These are the formats produced by the annotation and training workflows and expected by the training and segmentation commands.
<br><p><a href="#start-of-content">Back to Top</a></p>

<a id="8.8"></a><h2>Where are my settings and site configuration stored?</h2>
GRIME AI stores its settings in your Documents folder under <code>GRIME-AI\settings</code> — for example, the training/site configuration is written to <code>site_config.json</code> there. You can edit training hyperparameters (learning rate, epochs, splits, optimizer, LoRA settings, and more) through the Training tab, or through the standalone Site Config editor under <strong>Productivity &rarr; Site Config Editor&hellip;</strong> (which can also save a configuration under a different filename).
<br><p><a href="#start-of-content">Back to Top</a></p>
