***WARNING***

The JupyterLab file browser allows you to double click on a file to open it. Unfortunately this means loading the whole file into the browser. For netCDF files this is not practical (these files can be several Gb), so we kill the transfer to prevent the file from loading. Unfortunately this brings up the following error message. You can ***safely ignore*** the error message and move on. The creators of Jupyterlab are aware of the problem and are implementing a solution for big files.

![File Loading Message In VCDAT](https://cdat.llnl.gov/cdat/vcdat/images/file_load_error_vcdat.png)


To get familiar with JupyterLab please [watch this video](https://www.youtube.com/watch?v=ctOM-Gza04Y).

The following steps will help you to get started using VCDAT:
1. First connect to the instance of JupyterLab running VCDAT 2.0 by following [these instructions](Connecting)
2. Get familiar with the [user interface](User-Interface)
3. Access some data by viewing [this wiki page](Access-Data) and/or running this [Getting Started Jupyter Notebook](https://raw.githubusercontent.com/CDAT/jupyter-vcdat/master/docs/notebooks/getting_started.ipynb)
4. [Load variables](Load-Variables) from the data
5. [Plot the variables](Plot-Variables)
6. Peruse some [advanced features](Advanced-Features) or our [FAQ page](FAQ)
