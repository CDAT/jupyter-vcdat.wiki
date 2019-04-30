Welcome to the jupyter-vcdat wiki!

This version is a **BETA RELEASE**. The official version will be released at a later date.

The VCDAT development team created VCDAT 2.0 as a [JupyterLab extension](https://www.youtube.com/watch?v=ctOM-Gza04Y) so it makes use of all the generic features available via the JupyterLab interface, but adds additional functionality needed to perform [CDAT](https://cdat.llnl.gov) functions like selecting a subset of data from a netCDF file and plotting that subset of data.

***WARNING***

Jupyter lab file browser allows to double click on a file to open it. Unfortunately in a browser this means loading the whole file into the browser. For netcdf files this is not practictal (these files can be several Gb), so we kill the transfer and take over. Unfortunately this brings up the following error message. Please ***ignore safely*** the error message and move on. Jupyterlab is aware of this and is implementing a solution for big files.

![File Loading Message In VCDAT](https://cdat.llnl.gov/cdat/vcdat/images/file_load_error_vcdat.png)

* [Getting Started](Getting-Started)
* Launch JupyterLab interface from [your computer or a local network](Deploy)
* [Connect](Connecting) to and launch JupyterLab interface on NERSC's Cori machine, LLNL's ACME1 or LLNL's crunchy
