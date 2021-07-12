Welcome to the sortSpots wiki!

see Readme.md for installation instructions

# What sortSpots does
Starting from files holding spot coordinates (e.g. from a single-molecule FISH experiment), and masks for regions of interest (cells, nuclei, etc), sortSpots assigns each spot to its corresponding ROI and saves the data in tables.
## input formats:
spot coordinate files should be formatted as tab delimited text as follows:
### in 2D:
x_in_pix	y_in_pix	+ arbitrary number of extra columns
### in 3D:
x_in_pix	y_in_pix	z_in_pix	+ arbitrary number of extra columns
**spot coordinate files can contain a header line with column names, in which case the extension of the file should be .loc4** - See the examples folder for formatted files

masks should be tiff files (extension .tif or .tiff)

# How to use sortSpots, based on examples



