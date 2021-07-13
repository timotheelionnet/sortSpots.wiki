Welcome to the sortSpots wiki!

see Readme.md for installation instructions

# What sortSpots does
Starting from files holding spot coordinates (e.g. from a single-molecule FISH experiment), and masks for regions of interest (cells, nuclei, etc), sortSpots assigns each spot to its corresponding ROI and saves the data in tables. 

sortSpots can process a set of spots corresponding to a single image, or process multiple spots/masks sets in a folder in batch mode.

## input formats:

You can find example files with correct formats in the examples subfolder.

spot coordinate files should be formatted as tab delimited text as follows:
### in 2D:
x_in_pix  	y_in_pix	< + arbitrary number of extra columns>
### in 3D:
x_in_pix	y_in_pix	z_in_pix	< + arbitrary number of extra columns>

The coordinates of the spot positions should be in units of pixels (voxels in 3D).
**Spot coordinate files can contain a header line with column names, in which case the extension of the file should be .loc4** - See the examples folder for formatted files.
There can be an arbitrary number of spot coordinates channels corresponding to the same mask image.

Masks should be tiff files (extension .tif or .tiff). They can be 2D or 3D. If the mask is a 2D image and the spot coordinates are in 3D, the spots will be assigned an ROI based on their {x,y} projection, ignoring the z coordinate.

### File naming:
In batch mode, spot coordinates and mask images are matched with each other automatically based on their names. This works best when files follow simple rules like:

C1-cell1.loc4    _(file holding the coordinates of channel 1 spots for cell 1)_

C2-cell1.loc4    _(file holding the coordinates of channel 2 spots for cell 1)_

C3-cell1.loc4    _(file holding the coordinates of channel 3 spots for cell 1)_

cell1Mask.tiff    _(file holding the mask for cell 1)_

C1-cell2.loc4    _(file holding the coordinates of channel 1 spots for cell 2)_

C2-cell2.loc4    _(file holding the coordinates of channel 2 spots for cell 2)_

C3-cell2.loc4    _(file holding the coordinates of channel 3 spots for cell 2)_

cell2Mask.tiff    _(file holding the mask for cell 2)_

There can be an arbitrary number of spot coordinates channel for each mask image.

# How to use sortSpots, based on the included examples



