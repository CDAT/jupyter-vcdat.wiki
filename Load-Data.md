

If you already have data stored on NERSC Cori or acme1 (or your own computer), you can use that data, but it might be worth testing out VCDAT using the following sample data.

## Sample data

To download the sample data, enter the code below within a cell in a Jupyter notebook (any notebook will do) and run the cell (shift-enter):

```
  import pkg_resources, vcs, cdat_info
  vcs_egg_path = pkg_resources.resource_filename(pkg_resources.Requirement.parse("vcs"), "share/vcs")
  path = vcs_egg_path+'/sample_files.txt'
  cdat_info.download_sample_data_files(path,"sample_data")
```