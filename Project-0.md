# Manual processing using Fiji, Ilastik, and Python

## Data preprocessing with Fiji
### Update sites:
Add the following update sites:
- PTBIOP (not needed)
- Ilastik (not needed)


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
- Download HyperStackReg_.class from: https://github.com/ved-sharma/HyperStackReg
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

### Export data for segmentation
First we split the image into separate color channels

- `Image` -> `Color` -> `Split Channels`
- Save the separate image channels under the name proj0-pos0-preproc-[c].tif

In addition we need a combined image with the red and green channels.

- Use `Merge Channels` to combine the red and green channels (do not include phase!).
- Save on disk as proj0-pos0-preproc-rg.tif

## Segment with Ilastik
- Open Ilastik
- Select `Pixel Classification` workflow
- Save it in your project folder as 'proj0-ilastik'

- First read this page https://www.ilastik.org/documentation/pixelclassification/pixelclassification
- Then, follow the 'getting_started_ilastik.pdf' guide in the project0 folder of the repository.
  - **Important: when adding the input data, you might have to change the axis order: double click on the axis order (e.g. `zcyx`) and change to `tcyx`.**
- First try to segment on the red-green channel. 
- Then repeat on the phase contrast channel instead 
  - **Important: spend max 20 min on this step!** (We will use the data from the step above for the next step)
  
## Post-process with Python
- Follow the post_process_segementation notebook in the project 0 folder in the repository







##  Ignore this part

- Go to `Plugins` -> `Ilastik` -> `Run Pixel Classification Prediction`
Then



Here we will use the Linear Stack Alignment with SIFT MultiChannel plugin
- To install it, add the PTBIOP to your update sites and update Fiji.
- Got to `Plugins` -> `Registration` -> `Linear Stack Alignment with SIFT MultiChannel`
- In the window set the alignment channel to the index of the phase contrast channel (likely 3)
- Increase the maximum offset to 100
- Set initial Gaussian blur to 10pixels