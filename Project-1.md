# Segmentation and Tracking 2D Data with Delta2.0
[Delta 2.0](https://gitlab.com/dunloplab/delta) is a Deep Learning based workflow that can segment and track 1D (mother machine) and 2D (family machine and agar pads) data. It used to consecutive U-Net networks to first segment and then track cells. The pipeline is described in [this publication ](https://doi.org/10.1371/journal.pcbi.1009797). Detailed instruction can be found [here](https://delta.readthedocs.io/en/latest/index.html)

## Install Delta
Delta is now available on conda-forge. Here we will create a new environment and install delta2 and ipykernel: 


- conda install mamba -n base -c conda-forge

- Install Delta using command `conda create --name i2i_p1_env -c conda-forge ipykernel delta2`
- 