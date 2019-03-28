This version is a **BETA RELEASE**. The official version will be released at a later date.

To load variables from a data file you have [already accessed](Access-Data), open the VCDAT control panel if it is not already open by clicking on the CDAT logo  - <img src="https://github.com/CDAT/jupyter-vcdat/blob/next/style/icons/cdat_icon_colored.png" width="20"> (a blue C) - on the left side of your screen.

Once the VCDAT control panel is open, click on the "Load Variables" button. Next **double click** on the data/NetCDF file in which you are interested (e.g. clt.nc). If you see an error message about the data not being UTC encoded or mime not supported, click OK. If a list of variables displays, select the variables in which you are interested. Next move the sliders to select the latitude, longitude and date range of the data you want to display.

If you see the UTC not encoded error and nothing happens, follow these steps:
1. Type '''import cdms2''' in a Jupyter notebook cell.
2. When prompted to turn on logging, type "Yes".
You may still see the error message about the data not being UTC encoded, but the tool will work despite the error message.


