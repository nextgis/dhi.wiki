All scripts are run from OSGeo4W (https://trac.osgeo.org/osgeo4w/) shell or other environment where GDAL utilities are available.

##Download data
Script: download_modis_data.py
This accesses USGS Data Pool where MODIS data are available directly and downloads all HDFs tile by tile.

Example:
```bash
python download_modis_data.py 2003 46 http://e4ftl01.cr.usgs.gov/MOTA/MCD15A2.005/ c:\temp\dhi\
```

##Prepare main data
Script: prepare_data.py

Example:

```bash
python prepare_data.py -o MOD_Grid_MOD15A2:Fpar_1km x:\MCD15A2\2003\hdf\ x:\MCD15A2\2003\tif-fpar\ -e SIN
```

This script is a wrapper for three steps:

1. Convert HDF to TIFs tile by tile (separate script)
1. Merge all TIF tiles into one VRT (separate script)
1. Translate VRT to a single global TIF with or without reprojection (pure GDAL command)

More details for first two steps you'd like to use them separately.
###Convert from HDF to TIF
Script: hdf2tif.py
    
Example:

```bash
python hdf2tif.py MOD_Grid_MOD15A2:Fpar_1km y:\source\MOD44B\2000.03.05\hdf\
```

###Merge tiles into one tile
Script: merge_all.py

Example:

```bash
python
```

##Prepare QA data
Script: prepare_data.py

Example:

```bash
python prepare_data.py -o MOD_Grid_MOD15A2:Fpar_1km x:\MCD15A2\2003\hdf\ x:\MCD15A2\2003\tif-fpar\ -e SIN
```
    
##Patch missing northern latitudes in main data
Script: patch_raster.py

Example:

```bash
python 
```

##Patch missing northern latitudes in QA
Script: patch_raster.py

Example:
    
```bash
python 
```

##Get rid on fill values
Script: calc_all.py

Example:
    
```bash
python 
```
    
##Apply QA to data of interest
Script: qa_all.py

Example:

```bash
python 
```
