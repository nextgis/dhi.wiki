All scripts are run from OSGeo4W (https://trac.osgeo.org/osgeo4w/) shell or other environment where GDAL utilities are available. Each script has detailed documentation in its code, here only some parameters are described.

##Download data
Script: [download_modis_data.py](https://github.com/nextgis/dhi/blob/master/general/download_modis_data.py)

This script runs `wget` to access USGS Data Pool where MODIS data are available directly and downloads all HDF files tile by tile. 

User inputs: 
* Data for which year needs to be downloaded
* How many time slices particular product has per year (i.e. MOD15A2 - 46, MOD13A2 - 23 etc.)
* Link where data should be downloaded from (there are two possible sources of the same data: [Data Pool Http](http://e4ftl01.cr.usgs.gov/MOTA/MCD15A2.005/) and [LADSWEB FTP](ftp://ladsweb.nascom.nasa.gov/allData/5/MCD15A2/2015/). NOTE: LADSWEB FTP has differerent structure of directories, and script <download_modis_data.py> is not yet adopted to make the right output directories automatically. 
* Path where data should be downloaded to

Example: 
```bash
download_modis_data.py 2015 46 http://e4ftl01.cr.usgs.gov/MOLT/MOD17A2.055/ x:\MOD17A2\hdf
```

##Prepare main data
Script: prepare_data.py

This script is a wrapper for three steps:

1. Convert HDF to TIFs tile by tile (separate script)
1. Merge all TIF tiles into one VRT (separate script)
1. Translate VRT to a single global TIF with or without reprojection (pure GDAL command)

User inputs: 
* Name of the subdataset (can be determined with gdalinfo input.hdf
* Where source HDFs are located
* Where resulting TIFs should be placed
* Output data CRS, use SIN to keep input CRS unchanged, i.e. sinusoidal.

Example:

```bash
python prepare_data.py -o MOD_Grid_MOD15A2:Fpar_1km x:\MCD15A2\2003\hdf\ x:\MCD15A2\2003\tif-fpar\ -e SIN
```

More details for first two steps you'd like to use them separately.
###Convert from HDF to TIF
Script: hdf2tif.py

User inputs: 
* Name of the subdataset (can be determined with gdalinfo input.hdf).
* Where resulting TIFs should be placed
  
Example:

```bash
python hdf2tif.py MOD_Grid_MOD15A2:Fpar_1km y:\source\MOD44B\2000.03.05\hdf\
```

###Merge tiles into a single raster
Script: merge_all.py

User inputs: 
* Name of the output VRT or TIF file
* Folder with input tiles
* Folder for output file

Example:

```bash
python merge_all.py 2003.vrt x:\MCD15A2\2003\hdf\2003\ x:\MCD15A2\2003\hdf\2003\
```

##Prepare QA data
Script: prepare_data.py

Prepares QA data the same way main data is prepared.

Example:
User inputs: see above

```bash
python prepare_data.py MOD_Grid_MOD15A2:FparLai_QC x:\MCD15A3\2003\hdf\ x:\MCD15A2\2003\qa\ -e SIN
```
    
##Patch missing northern latitudes in main data
Script: patch_raster.py

Reintroduces zeroes where they are present during the season, but miss during Jan, Feb and Nov, Dec. Script applies one the mid-season (summer) rasters where all pixels contain meaningful information as a mask, but it doesn't copy ANY information from this raster to the one being patched.

Note that not all rasters are being patched as many don't need patching.

User inputs: 
* List of rasters to patch
* Reference raster
* Highest meaningful value

Example:

```bash
cd /d x:\dhi2\MCD15A2\2003\tif-fpar\
python patch_raster.py -rs 2003.01.01.tif,2003.01.09.tif,2003.01.17.tif,2003.01.25.tif,2003.02.02.tif,2003.02.10.tif,2003.02.18.tif,2003.02.26.tif,2003.10.16.tif,2003.10.24.tif,2003.11.01.tif,2003.11.09.tif,2003.11.17.tif,2003.11.25.tif,2003.12.03.tif,2003.12.11.tif,2003.12.19.tif,2003.12.27.tif 2003.08.29.tif 255
```

##Patch missing northern latitudes in QA
Script: patch_raster.py

Does the same reintroduction for QA data. Note that 0 means perfect pixel so all reintroduced pixels are considered perfect, while this is not necessarily the case.

User inputs: see above

Example:
    
```bash
cd /d x:\dhi2\MCD15A2\2003\qa\
python patch_raster.py -rs 2003.01.01.tif,2003.01.09.tif,2003.01.17.tif,2003.01.25.tif,2003.02.02.tif,2003.02.10.tif,2003.02.18.tif,2003.02.26.tif,2003.10.16.tif,2003.10.24.tif,2003.11.01.tif,2003.11.09.tif,2003.11.17.tif,2003.11.25.tif,2003.12.03.tif,2003.12.11.tif,2003.12.19.tif,2003.12.27.tif 2003.08.29.tif 147
```

##Get rid of fill values
Script: calc_all.py

Apply simple calculation formula to turn all fill values to NODATA.

User inputs: 
* Input folder
* Output folder

Example:
    
```bash
calc_all2.py x:\dhi2\MCD15A2\2003\tif-fpar\ x:\dhi2\MCD15A2\2003\tif-fpar-calc\
```
    
##Apply QA to data of interest
Script: qa_all.py

Joins together main data and QA to create new dataset where pixels with bad QA are masked to NODATA. Works in two steps:
1. Creates binary mask from each QA raster (calculation rule is hardcoded).
1. 

User inputs: 
* Folder with QA rasters
* Folder with rasters to apply QA rasters to
* Output folder

Example:

```bash
qa_all.py -s x:\dhi2\MCD15A2\2003\qa\ x:\dhi2\MCD15A2\2003\tif-lai-calc\ x:\dhi2\MCD15A2\2003\tif-lai-qa\
```
