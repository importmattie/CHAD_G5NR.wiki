All questions can be posted on GitHub as an issue or emailed to mattie.niznik@princeton.edu

CHAD_G5NR is funded by NASA grant NNX14AR75G, PI: Brian Mapes, University of Miami<br>
We gratefully acknowledge this financial support.

**Last Edited:** 4/22/2016<br>
(Current as of Version 1.1.4)

Before you get started, quickly check the system requirements to make sure you are running a supported Operating System. Then you can jump to the "Dive Right In" section for a fast start using the recommended installation method.

# System Requirements

All requirements for [ClickHist](https://github.com/matthewniznik/ClickHist/wiki/) with the additional Python package [netcdf4](https://github.com/Unidata/netcdf4-python)<br>
Unidata's [Integrated Data Viewer](http://www.unidata.ucar.edu/downloads/idv/nightly/index.jsp) (latest nightly build if you want .zidv functionality to work)

# Dive Right In

Here we will provide additional instructions beyond those provided for [ClickHist](https://github.com/matthewniznik/ClickHist/wiki/) to get you started quickly! (If you are installing Python and the required packages in a different way, you'll only need to follow steps 2, 2.5, 5, and 6.)

(*Italics* denotes same step as ClickHist.)

*(1) Download [anaconda](https://store.continuum.io/cshop/anaconda/).*<br>

*(2) Download the notebooks, all ClickHist and ClickHistDo modules, and the additional files in this GitHub repository to your favorite directory (let's call it .../CHAD_G5NR/ for now).*<br>

(2.5) Download [IDV](http://www.unidata.ucar.edu/downloads/idv/nightly/index.jsp) (latest nightly build if you want .zidv functionality)<br>

(3) Create a CHAD environment with one the following commands. (You can change the name after the `-n` flag to something else):

**Python 2.7:** `conda create -n chad python=2.7 scipy matplotlib ipython notebook qtconsole pil basemap lxml netcdf4`<br>
*Note: Support for Python 3.x suspended until a version of PIL is compatible with Python 3...*

This command is recommended instead if you have issues with matplotlib crashing:

**Python 2.7** `conda create -n clickhist python=2.7 scipy matplotlib=1.4.3 ipython notebook qtconsole pil basemap lxml netcdf4=1.1.8`<br>

*(4) Activate the environment with (if you changed the name in (3), change it here too):*

`source activate clickhist`<br>

*(5) Run 'ipython notebook' within your .../CHAD_G5NR/ folder.*<br>

(6) From there, you can test CHAD_G5NR by simply opening one of the provided IPython notebook and running it!<br>

# Creating a CHAD Instance

See the ClickHist Wiki for information about creating a CHAD instance (really just a slightly altered ClickHist instance).

In addition to the above, CHAD also needs a functioning ClickHistDo (here in the file ClickHistDo_G5NR.py):

ClickHistDo(lons, lats, times, startDatetime, bundles, bundleTags, caseNotebookFilenameTag, **kwargs)

<b>lons</b>: an array containing the longitudes of the x and y data passed to ClickHist<br>
<b>lats</b>: an array containing the latitudes of the x and y data passed to ClickHist<br>
<b>times</b>: an array containing the times of the x and y data passed to ClickHist (as indicated in the notebooks, this should be converted from its default units to seconds for compatibility)<br>
<b>startDatetime</b>: a python datetime object that is the reference point from which the
values in <i>times</i> differ (e.g. if <i>startDatetime</i> is January 1, 2005 at 0:00, then datetime.datetime(2005,1,1,0,0,0), and the values in <i>times</i> should be 'seconds since Jan 1, 2005 0:00)<br>
<b>bundles</b>: a list of filenames with .xidv extension (but without path - this is taken care of in the code) of the template bundles that will be processed into any ClickHist output<br>
<b>bundleTags</b>: a list of short tags for the customized output bundles matching the <b>bundles</b> list
<b>caseNotebookFilenameTags</b>: a tag that will be prepended to all Case Notebooks generated in this session<br>

### **kwargs (optional keyword arguments):

<b>xVarName</b> and <b>yVarName</b>: Variable names to be used in the output IDV bundle files. Defaults are 'xVar' and 'yVar'.

<b>lonOffset</b> and <b>latOffset</b>: The distance, in degrees, from the center of the display window in IDV to any edge in the horizontal (longitude) or vertical (latitude) (e.g. lonOffset = 5.0 means the distance from screen bottom to top is 10 degrees)

<b>dtFromCenter</b>: The amount of time that precedes and follows the central time in the time controls (e.g. 2 hours means that the loop will start 2 hours before the event and end 2 hours afterwards)

<b>imageVar</b>: A list (even if only length 1) of the different images to be cropped and downloaded from the online G5NR repository

<b>openTab</b>: A boolean stating whether or not the full images requested in the imageVar list should be opened in new tabs of the browser currently hosting the Jupyter Notebook

These two pieces are assembled in the final cell of the CHAD notebook. ClickHist.setDo() takes a ClickHistDo module and stores it so that when the time comes, those instructions can be executed.

# Output

After a successful second click, CHAD should output:

(1) an .xidv bundle in the .../CHAD_G5NR/Output/GeneratedBundles/ folder<br>
(2) a .png file (ending in '_CH') with a snapshot of the CHAD in the .../CHAD_G5NR/Output/Images/ folder<br>
(3) a new IDV Case Notebook file with the snapshot from (2), the filename from (1), calls to load the bundles, and other information
(4) an .isl file for generating a movie, a still image, and a .zidv file in the .../CHAD_G5NR/Output/ImageScripts/ folder. The format for the filename is as follows:

xVar_yVar_percentileXVar_percentileYVar_degE_degN_YYYYMMDD_HHMM.xidv

<b>xVar</b>, <b>yVar</b>: The x and y variable names used in the CHAD that generated this file

<b>percentileXVar</b>, <b>percentileYVar</b>: The percentiles into which the particular x and y data fall, calculated using all data that was loaded upon that CHAD's creation multiplied by 10000 and truncated (e.g. 95.243 percentile would appear as 95243 in the filename)

<b>degE</b>, <b>degN</b>: The central location of the event (degrees West should be 360-degE while degrees South are negative)

<b>YYYYMMDD_HHMM</b>: The year, month, day, hour, and minute of the event upon which the bundle's time axis is centered

The .isl file generates the movie, still image, and .zidv bundle whose names match the .xidv bundle. While the movie and image appear in the .../ClickHist/Output/Images/ folder, the .zidv bundle appears in the .../ClickHist/Output/GeneratedBundlesZ/ folder.

(For help with Unidata's IDV and how to use .xidv and .zidv bundles as well as .isl scripts, see the [official IDV documentation](http://www.unidata.ucar.edu/software/idv/docs/userguide/toc.html#index.html).)