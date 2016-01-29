### UMD GLAD classifier
-------------------
Landsat time-sequential metric visualization and classification

The Landsat time-sequential metric visualization and classification module was
developed by the Global Land Analysis & Discovery (GLAD) team at the University
of Maryland, College Park, USA and the NEXTGIS R&D Company, Moscow, Russia. This
module is designed to work with tiled Landsat composite data produced by the
GLAD team.

_NOTE: Current version works with the previsious Landsat-based metrics dataset_
_(in newest Landsat metrics data used different tiles grid system and projection)_

More information about Landsat-based metrics [Hansen M.C., Potapov P. V. et al. 2013](http://glad.geog.umd.edu/publications/high-resolution-global-maps-21-st-century-forest-cover-change)

Example data [RussianFarEast](https://yadi.sk/d/nEblRq_8nwRYT)

-------------------
### Installing
In current version plugin installed via special NextGIS-QGIS installer (ver.fef6e2b-21.08.2013)

_NOTE: Plugins needs compilied GDAL (c:\NextGIS_QGIS\GDAL), MinGW (c:\NextGIS_QGIS\MinGW) and special UMD tools (c:\NextGIS_QGIS\UMD), include classification.pl and tree.exe files._

After installing plugins can be activated via Manage and install plugins.

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/images/modul.png?raw=true)
-------------------
### Getting start and Manage settings
* Create project folder (for ex. C:\UMD)

Press button “Create new project” on UMD toolbar.

* Manage settings

Type project name and select project folder and data folder (folder with tiles).

_NOTE: You can increase “parallel process for tiles” for hight speed classification, but no more then computer core count._

Change **ulxgrid** to 73095

Change **ulygrid** to 5439495

_!!NOTE: In new GLAD datasets used tiles grid system based on decimal degrees projection this parameters not needed_

Don’t change other parameters.

Press **OK**.

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Settings.jpg?raw=true)
-------------------
### Metric visualisation
Press “Create mosaic” button on UMD panel
In “Create mosaic” dialog select metric for making mosaic (for ex. you can make 2 mosaic first_* and last_* an use it for change detection maping). 

RGB mosaic will be created based on channels what you choose.

_NOTE: in current version only few metrics list used for mosaicing._

Full set of metrics include more then several hundred raster layers for each tiles. 

For classification usually full set of metrics used.

Press **OK**.

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Mosaic.jpg?raw=true)
-------------------
### Classification

* Editing target/background.shp

Add polygons to target.shp/background.shp using standart QGIS tools. Target should include features what you want to classify (for ex. forests, forest loss, water etc.) Background is other features, for ex if you whant to separate forest/nonforest or forest loss/ undisturbed area. Landsat based metrics are the multitemporal data and can be aplied for change analysis. 

* Start classification and check result


![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Class.jpg?raw=true)
