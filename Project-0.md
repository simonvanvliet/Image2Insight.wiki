# Manual processing using Fiji, Ilastik, and Python

General note: this guide has been written assuming you use a Mac or Linux Command Line.

If you use Windows please use ... to create a virtual Linux environment.

## Get Code

- Create a folder on your computer for the project
  - Here we will assume it is `~/I2ICourse/` but you can use any folder (just change path variables accordingly)
- We first need to get the code for the course
  - In the command line go to your project folder. e.g. enter `cd ~/I2ICourse/'
  - Now you can obtain the project code using `git clone [repository_link]`. i.e. enter `git clone https://github.com/simonvanvliet/Image2Insight.git`
  - This will create the folder `~/I2ICourse/Image2Insight/` which contains all the Jupyter notebooks as well as the other course files

## Get Data

- First create a folder for your raw data 
  - Here we will assume you will put it in `~/I2ICourse/RawData/`

You have two options for downloading: via command line or via browser. Try via command line if you feel comfortable doing this, but if you get stuck just use the browser.

### Download via command line

Here we will download the data via the command line, you will need to do this if you e.g. work on a cluster. You can also just download the data via a Web browser and work with Finder/File Explore (see next section) in case this is too complicated/slow for now.

For this to work you need the following tools. Install them if you do not have them yet:

- **Mac OSX Only**: install OS X command line tools using: `xcode-select --install`
- Install [Homebrew](https://docs.brew.sh/Installation#4) package manager using: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  - You will be asked for your admin password!
- Install wget using: `brew install wget`

Now we can download and extract the data:

- Navigate to the data folder, e.g. `cd ~/I2ICourse/RawData/`
- Download the first data set using: `wget -O project0.zip https://drive.switch.ch/index.php/s/YF5Jt6DiMpzzZ3C/download`
- Extract the data using: `unzip project0.zip`
  - You should now have a folder `~/I2ICourse/RawData/project0/` containing 3 tif files.
- We can delete the zip-file using: `rm project0.zip`

### Download via browser

- Open this [link](https://drive.switch.ch/index.php/s/T5t9eczX7cb96FN)
- Click Download
- Unzip the compressed file inside your data folder.
  - The data should now be located in `~/I2ICourse/RawData/project0`

### Create folder for processed data

Here we assume you will place all processed data (output from all steps below) in the following folder: `~/I2ICourse/ProcessedData/project0/`

### Create new conda environment

- Navigate to the project0 folder in the repository using: `cd ~/I2ICourse/Image2Insight/Project0_Ilastik`
- Create a new conda environment using the provided requirements file using: `conda env create -f i2i_p0_env.yml`

## Data preprocessing with Fiji

We will first prepare the data in Fiji

### Merging & splitting color channels

Before pre-processing we need to merge the color channels.

- Open the individual color images (proj0-pos0-[c].tif, where c={r,g,p})
- `Image` -> `Color` -> `Merge Channels`
- Under C1 (red) select the [r] image
- Under C2 (green) select the [g] image
- Under C4 (grey) select the [p] image
- Make sure `Create composite` is selected
- Make sure `Keep source images` is deselected
- Save on disk as proj0-pos0-merged.tif
  - use your processed data folder, e.g.: `~/I2ICourse/ProcessedData/project0/`

### Registration

To compensate for stage/sample drift the images can be registered (aligned between frames).
There are different forms of registration:

- Translation: compensates for (x,y) movement only
- Rigid body: compensates for (x,y) movement and rotation
- Scaled rotation: compensates for (x,y) movement, rotation, and scaling
- Affine and other forms with even more degrees of freedom.

For most experiments translation is sufficient. It also causes the least amount of artifacts.

Do do not use Scaled rotation or other methods with many degrees of freedom if you plan to quantify cell shape!

Here we will use the HyperStackReg plugin

#### Install HyperStackReg

- Download HyperStackReg_.class from [here](https://github.com/ved-sharma/HyperStackReg)
- To install, simply copy the downloaded JAR file in the plugins folder inside the Fiji folder.
  - On Mac systems you can look inside 'Fiji.app' by right clicking and selecting 'Show Package Contents'.
- Restart Fiji

#### Use HyperStackReg

- Open proj0-pos0-merged.tif
- Got to `Plugins` -> `HyperStackReg`
- Set Transformation to `Translation`
- Select only the phase contrast channel (likely channel 3) for alignment
- Click `OK`

### Crop Image

- Make a rectangular selection around the area of interest
- Make sure that you make the area big enough to accommodate any remaining jitter.
- Go to `Image`->`Crop`
- Save image as proj0-pos0-preproc-merged.tif
  - use your processed data folder, e.g.: `~/I2ICourse/ProcessedData/project0/`

### Export data for segmentation

First we split the image into separate color channels

- `Image` -> `Color` -> `Split Channels`
- Save the separate image channels under the name proj0-pos0-preproc-[c].tif

In addition we need a combined image with the red and green channels.

- Use `Merge Channels` to combine the red and green channels (do not include phase!).
- Save on disk as proj0-pos0-preproc-rg.tif
  - use your processed data folder, e.g.: `~/I2ICourse/ProcessedData/project0/`

## Segment with Ilastik

- Open Ilastik
- Select `Pixel Classification` workflow
- Save it in processed data folder as 'proj0-ilastik'

- Follow the 'getting_started_ilastik.pdf' guide in the project0 folder of the repository.
  - **Important: when adding the input data, you might have to change the axis order: double click on the axis order (e.g. `zcyx`) and change to `tcyx`.**
- You can find more detailed instructions (and a movie) [here](https://www.ilastik.org/documentation/pixelclassification/pixelclassification)
- **Important Export in `hdf5` format!!!!**

- First try to segment on the red-green channel.
- Then repeat on the phase contrast channel instead
  - **Important: spend max 20 min on this step!** (We will use the data from the step above for the next step)



## Post-process with Python

- Follow the `post_process_segementation` notebook in the project 0 folder in the repository. Export the output to your processed data folder (`~/I2ICourse/ProcessedData/project0/`)