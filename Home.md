Welcome to the sortSpots wiki!

see Readme.md for installation instructions

# What sortSpots does
Starting from files holding spot coordinates (e.g. from a single-molecule FISH experiment), and masks for regions of interest (cells, nuclei, etc), sortSpots assigns each spot to its corresponding ROI and saves the data in tables. 

sortSpots can process a set of spots corresponding to a single image, or process multiple spots/masks sets in a folder in batch mode.

## input formats:

You can find example files with correct formats in the examples subfolder. Spot coordinate files should tab-delimited ascii text formatted as follows:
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

0. In Matlab, navigate to the sortSpots folder (not needed if sortSpots is listed in Matlab's path).
![navigate to sortSpots folder](https://github.com/timotheelionnet/sortSpots/blob/main/doc/sortSpots_navigate.png)

1. type `sortSpots;` in the command line, hit enter.
![launch from command line](https://github.com/timotheelionnet/sortSpots/blob/main/doc/launchCommandLine.png)

2. since the example data spots coordinates are 3D (x,y,z), check the `3D` button. Since we will process multiple images that share the same naming pattern, we select the `Batch Mode` option. Uncheck the `Batch Mode` button when analyzing a single mask image.
`Discard Background spots` is the default option - it will ignore and discard the spots that fall within the the background in the mask image (background is defined as the ROI with the lowest pixel value). Check the `Retain Background spots` to list all spots/ROIs from the mask image. `Combine spots from non-background ROIs` will provide statistics for background vs. non-background.

3. Enter the location of the detection file for the first channel by navigating to the desired folder (top left commands, see green arrow), selecting the desired file name in the left panel, clicking `Add` (the file name should appear in the right panel), and then clicking `Done`.
![load channel 1](https://github.com/timotheelionnet/sortSpots/blob/main/doc/ch1.png)

4. Repeat the operation for all detection channels. There is no limit on how many channels can be used. In our example, there are four channels (files starting respectively with C2-, C3-, C4-, C5-). **For each channel, you must load the file holding the spot coordinates  corresponding to the same mask (in the example, files with `#1` in the name). **
![ch4 loading](https://github.com/timotheelionnet/sortSpots/blob/main/doc/ch4.png)

5. Once the first file from each of the detection channels has been entered, click `Done` or `Cancel` without any file name selected in the following file pop-up.
![cancel once all channels are loaded](https://github.com/timotheelionnet/sortSpots/blob/main/doc/after%20ch4.png)

6. In the next pop-up, enter the location of the image file holding the mask in a similar way. **Only the files with extensions matching the `File Filter` expression at the top left are visible in the left panel. Enter `*` in the `File Filter` at the top left to show all files.** Non-Tiff image formats have not been tested.
![load mask file](https://github.com/timotheelionnet/sortSpots/blob/main/doc/mask.png)

7. In the following pop-up, enter the location of a folder that will hold the output files.
![output folder](https://github.com/timotheelionnet/sortSpots/blob/main/doc/output%20folder.png)

8. The program will run and process each mask image identified as part of the dataset. All sets of files with names matching the pattern of the set of files entered and located in the same root folders will be processed. 
![output of the command line](https://github.com/timotheelionnet/sortSpots/blob/main/doc/commandLineOutput.png)
![files generated](https://github.com/timotheelionnet/sortSpots/blob/main/doc/files.png)

9. A detection file (`_mask_sorted.loc4`) is generated for each detection file input. All columns are identical to the input, except the last column which lists the pixel value of the ROI that contains the spot. Rows are re-ordered by increasing ROI value. A second file (`_mask.sum`) lists for each mask/detection channel combo the path of the files processed, as well as summary statistics (spots per ROI). 
![individual file spots statistics](https://github.com/timotheelionnet/sortSpots/blob/main/doc/fileOutput.png)

10. A global matrix spreadsheet lists for each ROI the number of spots in each channel. Channel names follow the format ch01_<common prefix for channel 1 filenames>_<common suffix for channel 1 filenames>. (actual names might change a bit because matlab does not like some characters in variable names). ROI_volume is the volume (or surface if the mask is 2D) in pixel units.
![global matrix](https://github.com/timotheelionnet/sortSpots/blob/main/doc/spotMatrix.png)

11. Also (redundant, legacy output) a spreadsheet lists the spot counts for each channel/mask combo, including the names of the files processed (`spot_sort_stats.txt`).
![global stats](https://github.com/timotheelionnet/sortSpots/blob/main/doc/spotStats.png)





