This version is a **BETA RELEASE**. The official version will be released at a later date.

If you already have data stored on NERSC Cori or acme1 (or your own computer), you can use that data, but it might be worth testing out VCDAT using the following sample data.

## Sample data

To download the sample data, enter the code below within a cell in a Jupyter notebook (any notebook will do) and run the cell (shift-enter):

```
  import pkg_resources, vcs, cdat_info
  vcs_egg_path = pkg_resources.resource_filename(pkg_resources.Requirement.parse("vcs"), "share/vcs")
  path = vcs_egg_path+'/sample_files.txt'
  cdat_info.download_sample_data_files(path,"sample_data")
```
The data will be stored in the same location from which you launched your login script to acme1 or Cori. If you launched the JupyterLab instance from your computer, the sample files will be located in the same directory where you were located when you launched JupyterLab.


## Load the Data

The data files need to be in the directory from which you either logged in to acme1 or Cori or from which you launched the JupyterLab instance on your own computer. Once either your own data files or the sample data files provided above are in this directory, they should show up in the JupyterLab browser window. If you do not see them immediately, refresh the browser.

The next step is to [load variables](Load-variables) from a data file.