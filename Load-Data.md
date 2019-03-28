This version is a **BETA RELEASE**. The official version will be released at a later date.

VCDAT can read data from the following file types (which CDMS2 will also read):
* .nc ([netCDF](https://en.wikipedia.org/wiki/NetCDF))
* .cdf (netCDF)
* .nc3 (netCDF3)
* .nc4 (netCDF4)
* .ctl ([GrADS](https://en.wikipedia.org/wiki/GrADS)/GRIB with control file)
* .dic (deprecated PCMDI proprietary DRS format)
* .pp ([UK Met Office meteorological data file](https://en.wikipedia.org/wiki/PP-format))

If you already have data stored on NERSC Cori, acme1, or your own computer, you can use that data, but it might be worth testing out VCDAT using the sample data below.

## Open a Notebook
After installing and launching the JupyterLab interface, it is simplest to open a blank Jupyter notebook. In the "Launcher" tab in the main window, click on the first Python 3 icon which is in the "Notebook" section (as opposed to the "Console" or "Other" sections). Clicking on the Python 3 Notebook icon will open an untitled notebook that uses the Python 3 kernel. In this notebook, you can run the commands below to download some sample data. The notebook is automatically saved at frequent intervals, so you don't need to worry about saving it, though you might want to rename it by right clicking on the file name and choosing Rename.

## Download the Sample Data

To download some test data we've provided, enter the code below within a cell in a Jupyter notebook (like the untitled notebook you just opened) and run the cell by holding down shift and pressing enter while that cell is highlighted:

```
import vcs
import cdms2
import cdat_info
import pkg_resources
vcs_egg_path = pkg_resources.resource_filename(pkg_resources.Requirement.parse("vcs"), "share/vcs")
path = vcs_egg_path+'/sample_files.txt'
cdat_info.download_sample_data_files(path,"sample_data")
```
It might take a few moments for the commands to run.

The data will be stored within a subfolder called "sample_data" in the same location from which you launched your JupyterLab interface. If you look at the left panel, you should see a folder titled "sample_data". If you double click on the sample_data folder, you will see many test files in a variety of formats.


## Using Your Own Data

Ensure that your NetCDF data files are located in the same directory from which you launched the JupyterLab interface or in a subdirectory (like sample_data). Once your own data files or the sample data files provided above are in this directory, they should automatically show up in the JupyterLab interface and be listed in the left panel. If you do not see them immediately, refresh the browser. If you still do not see the files, click on the grey file folder in the top left corner of the interface to make sure the list of files is showing.

The next step is to [load variables](Load-variables) from a data file.