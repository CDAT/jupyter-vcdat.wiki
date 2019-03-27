This version is a **BETA RELEASE**. The official version will be released at a later date.

VCDAT can read data from the following file types:
* .nc ([netCDF](https://en.wikipedia.org/wiki/NetCDF))
* .nc3 (netCDF3)
* .nc4 (netCDF4)
* .ctl (grads/GRIB with control file)
* .dic (deprecated PCMDI proprietary DRS format)
* .pp ([UK Met Office meteorological data file](https://en.wikipedia.org/wiki/PP-format))
* .cdf ([Computable Document Format](https://en.wikipedia.org/wiki/Computable_Document_Format) (CDF), a document standard developed by Wolfram Research)

If you already have data stored on NERSC Cori, acme1, or your own computer, you can use that data, but it might be worth testing out VCDAT using the following sample data.

## Sample data

To download the sample data, enter the code below within a cell in a Jupyter notebook (any notebook will do) and run the cell (shift-enter):

```
import vcs
import cdms2
import cdat_info
import pkg_resources
vcs_egg_path = pkg_resources.resource_filename(pkg_resources.Requirement.parse("vcs"), "share/vcs")
path = vcs_egg_path+'/sample_files.txt'
cdat_info.download_sample_data_files(path,"sample_data")
```
The data will be stored within a subfolder called "sample_data" in the same location from which you launched your login script to acme1 or Cori. If you launched the JupyterLab instance from your computer, the sample files will be located in a "sample_data" subdirectory within the directory from which you launched JupyterLab.


## Load the Data

Ensure that your NetCDF data files are located in the same directory from which you started your instance of JupyterLab or in a subdirectory (like sample_data). Once your own data files or the sample data files provided above are in this directory, they should show up in the JupyterLab browser window. If you do not see them immediately, refresh the browser.

The next step is to [load variables](Load-variables) from a data file.