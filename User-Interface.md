This page highlights some key aspects of the VCDAT 2.0 user interface.

The VCDAT development team created VCDAT 2.0 as a JupyterLab extension so it makes use of all the generic features available via the [JupyterLab interface](https://jupyterlab.readthedocs.io/en/stable/user/interface.html), but adds additional functionality needed to perform VCDAT functions like selecting a subset of data from a NetCDF file and plotting that subset of data.

When you launch JupyterLab for the first time, you will likely see several Python icons in the Launcher tab of the JupyterLab interface as shown below. Depending on how you launched the JupyterLab interface (on your own computer/network or via Cori, acme1 or crunchy) you may or may not see files in the lefthand pane. The screenshot from acme1 below does not show any files in the left panel.

![](https://cdat.llnl.gov/cdat/vcdat/images/Launch_Initial_View.png)

## Open a Notebook
After installing and launching the JupyterLab interface, it is simplest to open a blank Jupyter notebook. There are two ways to do this. If your screen looks something like this (with a "Launcher" tab in the main window):
![](https://cdat.llnl.gov/cdat/vcdat/images/Launch_Initial_View.png)
Click on the first Python 3 icon which is in the "Notebook" section (as opposed to the "Console" or "Other" sections). Clicking on the Python 3 Notebook icon will open an untitled notebook that uses the Python 3 kernel.

If you don't see the "Launcher" tab, go to File > New > Notebook as shown below. 

<img src="https://cdat.llnl.gov/cdat/vcdat/images/Open_New_Notebook.png" width="600"> 

If it asks you to select a Kernel, choosing Python 3 is a good option:

<img src="https://cdat.llnl.gov/cdat/vcdat/images/Choose_Kernel.png" width="300">

## Saving and Renaming a Notebook
Once you've opened a blank notebook, you can run the commands on the [Access Data](Access-Data) page to download some sample data. The notebook is automatically saved at frequent intervals, but it is always a good idea to save it yourself by clicking on the disc icon on the notebook menubar, though you might want to rename it by right clicking on the file name in the left panel and choosing Rename OR right clicking on the Notebook Tab in the main/right panel and choosing Rename Notebook as shown here:

![](https://cdat.llnl.gov/cdat/vcdat/images/Rename_Notebook.png)

<img src="https://cdat.llnl.gov/cdat/vcdat/images/Rename_2.png" width="300">



To save, click on the disc icon:

![](https://cdat.llnl.gov/cdat/vcdat/images/Save_Notebook.png)

## Use the VCDAT tools

The CDAT logo  <img src="https://github.com/CDAT/jupyter-vcdat/blob/master/style/icons/cdat_icon_colored.png" width="20">  on the left side of your screen will open the VCDAT controls. This is where you can load and plot variables.

## Next Steps
Next you'll likely want to work with some data (see the [Access Data](Access-Data) page), [load some variables](Load-Variables), and [plot the data](Plot-Variables).

## Additional Resources
For more detailed information on the user interface, see the JupyterLab interface [documentation](https://jupyterlab.readthedocs.io/en/stable/user/interface.html).