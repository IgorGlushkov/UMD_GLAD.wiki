### 1.Read settings from settings.ini (created on the first stage)

```ini
[general]
projectname = Test #name
projpath = c:\test #path to the project directory
metricspath = c:\test\metrics #path to the directory contains metrics in tiles subfolders 
cpp = C:\NextGIS_QGIS\MinGW\bin\x86_64-w64-mingw32-g++.exe #path to compilier
treeJ=C:\NextGIS_QGIS\UMD\tree.exe #path to tree builder
threads = 1 # number of parallel processes (depends of processers number)
treethreads = 7 # number of parallel processes for trees (depends of processers number)
memsize = 1600000000 #memory allocation
sampling = 20 #sampling rate (in %) for each tree
maxtrees = 7 #maximum number of trees
ulxgrid = 73095 #upper left corner x (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
ulygrid = 5439495 #upper left corner y (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
tileside = 2000 #tile size in pixels !!!IN LAST VERSION 4000
tilebuffer = 2 #tile buffer 
pixelsize = 30 #pixel size !!!IN LAST VERSION in decimal degree units (0.00025)
ignore pf flags = 13,14,15 #[optional] ignore water/permanent snow and some other mask
tiles = c:\test\metrics\001_002 #[optional] select special tiles
metrics = av90max_b5,av90max_b4,av90max_b3 #[optional] select special list of used metrics 
maskfile = c:\test\mask #[optional] mask file
resultfile = c:\test\out.vrt #[optional] result .vrt files 
maskclass = 2 #[optional] mask value
```
