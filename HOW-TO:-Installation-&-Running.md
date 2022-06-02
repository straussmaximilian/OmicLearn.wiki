<!-- vscode-markdown-toc -->
* 1. [Online Access](#OnlineAccess)
* 2. [Local Installation](#LocalInstallation)
	* 2.1. [One-click Installation](#One-clickInstallation)
	* 2.2. [Python Installation](#PythonInstallation)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->
##  1. <a name='OnlineAccess'></a>Online Access

🟢  <a href="https://omiclearn.com" target="_blank"> OmicLearn.com </a>

This is an online version hosted by streamlit using free cloud resources, which might have limited performance. Use the local installation to run OmicLearn on your own hardware.

##  2. <a name='LocalInstallation'></a>Local Installation

###  2.1. <a name='One-clickInstallation'></a>One-click Installation

You can use the one-click installer to install OmicLearn as an application locally.
Click on one of the links below to download the latest release for:

[**Windows**](https://github.com/OmicEra/OmicLearn/releases/latest/download/omiclearn_gui_installer_windows.exe), [**macOS**](https://github.com/OmicEra/OmicLearn/releases/latest/download/omiclearn_gui_installer_macos.pkg), [**Linux**](https://github.com/OmicEra/OmicLearn/releases/latest/download/omiclearn_gui_installer_linux.deb)

###  2.2. <a name='PythonInstallation'></a>Python Installation

- It is strongly recommended to install OmicLearn in its own environment using [Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

  1. Redirect to the folder of choice and clone the repository: `git clone https://github.com/OmicEra/OmicLearn`
  2. Create a new environment for OmicLearn: `conda create --name omic_learn python=3.9`
  3. Activate the environment with  `conda activate omic_learn`
  4. Install OmicLearn with `pip install .`

- After a successful installation, type the following command to run OmicLearn:

  `python -m omiclearn`

 - After starting the streamlit server, the OmicLearn page should be automatically opened in your browser (Default link: [`http://localhost:8501`](http://localhost:8501)
