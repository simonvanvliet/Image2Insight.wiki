# Install software and packages

To get started quickly during the course, we ask you to prepare a few things before the start of the course.

We will use the following software:

- Ilastik
- BACMMAN
- Conda (Python)

Please install these following the instructions below.  
Whenever possible, please install the exact software versions we indicate below to avoid unexpected problems.

## Ilastik

Ilastik is a flexible GUI based application that offers several machine learning based workflow for image analysis.
We will use it for supervised pixel segmentation.

- We will use Ilastik beta version 1.4.0b21 (or newer) in the course
- Download [here](https://www.ilastik.org/download.html#beta)
- Expend the archive and move the Ilastik application to your application folder

---

## Bacmman

BACMMAN (BACteria in Mother Machine Analyzer) is a ImageJ plugin that offers a fully automated workflow to analyze mother machine data.

### Install Fiji

- Download [here](https://fiji.sc) 
- On Mac/Linux: copy Fiji app to application folder (or other folder of choice)
  - Note: OSX will give a security warning, please go into settings to give permission to launch Fiji
- On Windows: copy Fiji app to a folder in your user space e.g. `C:\Users\[your name]\ImageJ.app`
  
### Already have Fiji installed?

Please install a fresh copy of Fiji nonetheless! You can have multiple copies of Fiji on your computer, simply rename the new copy of Fiji to e.g. Fiji_Bacmman.

### Update Fiji

- Start Fiji
- Update Fiji with default update sites (ImageJ / Fiji / Java 8)
  - Go to `Help` -> `Update`
  - In ImageJ Updater window click on `Apply Changes`
- Restart Fiji
- Repeat until message 'Your ImageJ is up to date!' message appears 

### Install Bacmman

- Go to `Help` -> `Update`
- In ImageJ Updater window  click on `Manage update sites`
- In the list select (add a tick to tick box) the following extra update sites:
  - BACMMAN (`https://sites.imagej.net/BACMMAN/`)
  - BACMMAN-DL (`https://sites.imagej.net/BACMMAN-DL/`)
  - ImageScience (`https://sites.imagej.net/ImageScience/`)
- Click `Close`
- In ImageJ Updater window click on `Apply Changes`
- Restart Fiji
  
---

## Install Conda (Python)

Note: all our code has been tested with Conda version 4.11 and python version 3.9

### Install Conda

- Install MiniConda (minimal conda install). Follow instructions on: [https://docs.conda.io/projects/continuumio-conda/en/latest/user-guide/install/macos.html](https://docs.conda.io/projects/continuumio-conda/en/latest/user-guide/install/macos.html)
- If you already installed conda, please update to latest version using:

```zsh
conda update conda
conda update --all
```

- Optionally: you can update to latest python version (3.9), but this is not needed (we will install python 3.9 in a virtual environment below). To update use:

```zsh
conda install python=3.9
```

### Install Jupyter Labs

- In the course we will use Jupyter Labs. 
- We will install Jupyter labs in the base environment such that we can use it with all virtual environments. Install using:

```zsh
conda activate base
pip install jupyterlab
conda install -c conda-forge nb_conda_kernels
```

#### Test Installation

- You need to open Jupyter from the base environment:

```zsh
conda activate base
jupyter-lab
```

- This will open Jupyter Labs in a new tab in your default browser
- To end the session, open the terminal and press `ctr+C`, after that you can close the browser tab

### Create new Conda Environment

- For each project we will use a separate conda environment. 
- You can create a new conda environment with the following command:

```zsh
conda create --name [environment_name] [list of packages to install]
```

- We now create the environment for the first project, using:

```zsh
conda create --name i2i_test_env python=3.9 ipykernel numpy scipy matplotlib
```

- Note: to be able to use the environment within Jupyter you need to install the `ipykernel` package

#### Test new Conda Environment

- Open Jupyter Labs as described above
- You can choose the Kernel from Menu Kernel -> Change Kernel or from the selector in the upper right corner.
  - See [here](https://doc.cocalc.com/howto/jupyter-kernel-selection.html)
- Choose the Kernel named `Python [conda env:i2i_test_env]`
  - If you cannot see this Kernel, try restarting Jupyter Labs
- Run the [test_notebook](https://github.com/simonvanvliet/Image2Insight/blob/ff107b19233f96223ef290fb8baac39cb8baecab/Setup/test_notebook.ipynb) provided in the "Setup" folder in the repository
  - You can download the notebook code from github or clone entire repository using `git clone https://github.com/simonvanvliet/Image2Insight.git`

### Notes  

#### Trouble shooting

- If you have trouble installing Jupyter in the base environment (e.g. because you are using an older Conda installation),install Jupyter instead separately in each virtual environment, using:

```python
conda activate [environment_name]
pip install jupyterlab
```

- Then open Jupyter from within the desired environment, using:

```python
conda activate [environment_name]
jupyter-lab
```

- In case of persistent problems, try deleting your existing Conda installation and install the latest version from link above.
  - Note: make sure to backup essential conda environments before doing this!

#### Alternatives

- You can use Anaconda (conda + many pre-instaled packages) instead of miniconda: [https://docs.anaconda.com/anaconda/install/index.html](https://docs.anaconda.com/anaconda/install/index.html)

- You can use Jupyter Notebook instead of Jupyter Lab
  - Both have same functionality, but Jupyter Lab has a bit nicer interface
  - To install: replace `jupyterlab` with `notebook`
  - To open: replace `jupyter-lab` with `jupyter notebook`

- [Visual Studio Code (VS Code)](https://code.visualstudio.com) is a cross-platform app that you can use to run Jupyter Notebooks. Ih has some added advantage compared to Jupyter Notebook / Jupyter Lab:
  - VS Code has a nice and fully customizable interface
  - VS Code has a great build-in debugger
  - VS Code offers several useful extensions such as:
    - Jupyter (required to Jupyter notebooks)
    - Markdown All in One (Markdown support)
    - Python
    - Gitlens (full Git integration)
    - Code Spell Checker (intelligent spell checking)
    - and many others
