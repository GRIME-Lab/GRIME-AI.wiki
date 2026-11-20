<p><h1>Deciding on a GRIME AI Version</h1>

<p>GRIME AI is available as a Conda package, as described below. GRIME AI development 
is active and ongoing, so there are two versions to consider: stable build or nightly build. 

<p><b>NOTE: The nightly version is recommended to access the latest GRIME AI features,</b> 
given the rapid development of GRIME AI at this time.

<p>The stable build can be installed using the detailed <a href="#2.3">Installing GRIME AI</a> instructions.

<p>The nightly version is the development build, which is an untested version of GRIME AI. 
Users may wish to use the development build to access or test new features. 
The nightly version can be installed using <a href="#2.6">Installing GRIME AI Development Version</a> instructions.

<p> For University of Nebraska affiliates using virtual resources, see 
<a href="https://hcc.unl.edu/docs/applications/app_specific/running_grimeai/">
instructions for accessing GRIME AI on high performance computing resources.</a>.

<p><h1>GRIME AI Installation</h1></p>
<ul>
<li><a href="#2.1">Hardware Requirements</a></li>
<li><a href="#2.2">Preparing for Installation</a></li>
<li><a href="#2.3">Installing GRIME AI</a></li>
<li><a href="#2.4">Launching GRIME AI</a></li>
<li><a href="#2.5">Updating GRIME AI</a></li>
<li><a href="#2.6">Installing GRIME AI Development Version</a></li>
<li><a href="#2.7">Troubleshooting</a></li>

</ul>

<a id='2.1'></a><h2>Hardware Requirements</h2>
<p>Taking full advantage of AI capabilities of GRIME AI requires a GPU 
with at least 8GB of VRAM, <b>preferrably 16 GB VRAM</b> (dedicated GPU RAM on Windows).
Mac systems have shared RAM and likely require 24-32 GB of total RAM. 
On Macs with Apple Silicon (M1 or later), GRIME AI uses the built-in GPU through 
Apple's Metal Performance Shaders (MPS). Intel Macs run GRIME AI on the CPU only. 
Note that we have not tested GRIME AI extensively on Mac at this time.

<a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/09-FAQ#8.0">
Instructions for checking the amount of VRAM on Windows are included in our FAQ page</a>.

Data downloads and other basic GRIME AI functions can be completed with 
lower-powered GPUs, but the process may be slow and AI-related tasks 
like tuning segmentation models may not work or will take a prohibitively 
long time.</p>

<a id='2.2'></a><h2>Preparing for Installation</h2>
<p>The latest versions of GRIME AI are available as a Conda package:

https://anaconda.org/channels/GRIMELab/packages/grime-ai/overview 

GRIME AI installation requires Anaconda.

If you do not have Anaconda, you will need to install Miniconda or 
the full Anaconda version before installing GRIME AI. We recommend 
installing the full version unless you are already using Miniconda.

You can download Miniconda or Anaconda Distribution here: 
https://www.anaconda.com/download/success. 

For simplicity, we will assume you have access to an Anaconda Prompt 
after installing Anaconda. In Windows, this can be found by searching 
Programs for “Anaconda prompt.” For OS X, you may need to use 
the OS X terminal if Anaconda prompt is not available.

Then, use the Anaconda Prompt and the instructions below to install 
the GRIME AI package. 
</p>

<a id='2.3'></a><h2>Installing GRIME AI</h2>
<p>GRIME AI can be installed on Windows, Mac or Linux. As a free, open-source
product, not all hardware configurations and processors are supported.

NOTE: Some of the steps below could take <b>several minutes to complete.</b>

1. Open the Anaconda prompt and paste in the following commands.
These commands set configurations, create an environment 
(with the name of your choice), and installs the GRIME AI Conda package.

```
conda config --add channels conda-forge
conda config --add channels grimelab
conda create -n Insert_Desired_Environment_Name_Here grime-ai
```
While the process may start slowly, you should see the following activity in the terminal.

<img src="graphics/conda-install-terminal-01.png" width="40%">
<img src="graphics/conda-install-terminal-02.png" width="40%">

Select "y" to continue.

<img src="graphics/conda-install-terminal-03.png" width="80%">
<img src="graphics/conda-install-terminal-05.png" width="80%">

2. Following the instructions on the screen, first activate your environment:

```
conda activate Insert_Desired_Environment_Name_Here
```

3. With the GRIME AI environment activated, run the command to install checkpoints, as described in the terminal:

```
download-sam2-checkpoints
```

4. After SAM2 installation checkpoints are completed, you can launch GRIME AI
using Anaconda Prompt or using shortcuts installed on your desktop.

</p>

<a id='2.4'></a><h2>Launching GRIME AI</h2>
<p>
To launch GRIME AI in Anaconda Prompt, use the following:

```
grime-ai
```

As GRIME AI starts up, you should see activity in the terminal (Anaconda prompt) as 
GRIME AI loads and performs diagnostics on the public repository connections. 
Within 30 seconds to a couple minutes, you should see two splash screens appear 
sequentially, as shown below. 

<img src="graphics/Splash_007.jpg" width="40%">
<img src="graphics/GRIME-AI Logo.png" width="30%">

After the splash screens, the GRIME AI interface will appear. If activity in the terminal 
stops for several minutes and you do not see the GRIME AI interface, check whether 
the interface opened behind the terminal or on another screen.

The GRIME AI installation also includes Segmentation and Annotation for Geospatial Ecohydrology (SAGE). 
Sage can be launched using the following command:

```
sage
```
GRIME AI and SAGE shortcuts are created during the installation 
process and can be found on your desktop. 
These can also be used to launch GRIME AI and SAGE.

</p>

<a id='2.5'></a><h2>Updating GRIME AI</h2>

<p>
In the future, you may want to update to the latest stable version of GRIME AI. To do so, run the following in Anaconda prompt (within the activated custom conda environment):

```
conda update grime-ai
```

If you have not added channels (see Step 1 of installation), 
this update command may differ.

</p>

<a id='2.6'></a><h2>Installing GRIME AI Development Version</h2>

<p>
To install the nightly (development) version of GRIME AI, open the Anaconda Prompt and run the following command. 
Note that "GRIME-AI-NIGHTLY" is a virtual environment name. This name can be changed to your preferred name, but it 
should be different than the virtual environment used for the stable build of GRIME AI.

```
conda create -p GRIME-AI-NIGHTLY --override-channels -c grimelab/label/dev -c grimelab -c conda-forge grime-ai python=3.12
```

This command is the same for Windows, Linux and Mac. Conda installs the GPU 
version of PyTorch that matches your computer. If conda installs the CPU-only 
version on a Windows or Linux computer with an NVIDIA GPU, see 
<a href="#2.7">Troubleshooting</a>.

Be sure to follow the instructions to download the SAM2 checkpoint files.

With the GRIME-AI-NIGHTLY environment activated, run the command to install checkpoints, 
as described in the terminal:

```
download-sam2-checkpoints
```

Once installed, use one of the following commands to run GRIME AI or SAGE. SAGE can also
be launched from the Tools menu in GRIME AI.

```
grime-ai
```

```
sage
```

In subsequent sessions, you can run this version of GRIME AI using the following commands (substitute your virtual environment name as needed):

```
conda activate GRIME-AI-NIGHTLY
grime-ai
```

If you want to update to the latest nightly version, use the following:

```
conda activate GRIME-AI-NIGHTLY
conda update --override-channels -c grimelab/label/dev -c grimelab -c conda-forge grime-ai
```

</p>

<a id='2.7'></a><h2>Troubleshooting and FAQs</h2>
<p>
<b>Important note on GPU detection:</b>

Conda tries to detect if an environment has a GPU card or not. 
If not, it will prefer to install CPU-only versions of packages 
(i.e. PyTorch, etc.). If you need GPU support, you want to 
double-check that it’s installing the GPU-enabled versions of 
PyTorch and the related packages. Conda will print the list of 
packages it intends to install – you can verify it’s using the 
GPU versions by looking at the version string. For example:

```
pytorch conda-forge/linux-64::pytorch-2.8.0-cuda129_mkl_py312_had1c889_302
```

Notice the “cuda” in the string. That indicates GPU support. If it’s missing or says “cpu” instead then it’s the wrong version. In some cases, you may need to force conda to install the GPU variants. This can be done by using an alternate create command. Note that this exact command should work if you have run the “conda config” steps in Step 1 of installation (above).

```
CONDA_OVERRIDE_CUDA=12.9 conda create -n Insert_Desired_Environment_Name_Here grime-ai 'pytorch=*=cuda*'
```

<b>Mac users:</b> the CUDA steps above do not apply. On a Mac, the PyTorch version 
string says "cpu", for example:

```
pytorch conda-forge/osx-arm64::pytorch-2.8.0-cpu_generic_py312_h05d1414_2
```

This is the correct version. On Apple Silicon it includes GPU support through MPS. 
Do not use <code>CONDA_OVERRIDE_CUDA</code> or <code>'pytorch=*=cuda*'</code> on a Mac. 
To confirm that the Apple Silicon GPU is available, run the following with the 
GRIME AI environment activated:

```
python -c "import torch; print(torch.backends.mps.is_available())"
```

If this prints <code>True</code>, GRIME AI will use the GPU. If it prints <code>False</code>, 
GRIME AI still runs, but uses the CPU, which is much slower for AI tasks.


<br><p><a href="#start-of-content">Back to Top</a></p>
