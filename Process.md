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
Script: [prepare_data.py](https://github.com/nextgis/dhi/blob/master/general/prepare_data.py)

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
Script: [hdf2tif.py](https://github.com/nextgis/dhi/blob/master/general/hdf2tif.py)

User inputs: 
* Name of the subdataset (can be determined with gdalinfo input.hdf).
* Where resulting TIFs should be placed
  
Example:

```bash
python hdf2tif.py MOD_Grid_MOD15A2:Fpar_1km y:\source\MOD44B\2000.03.05\hdf\
```

###Merge tiles into a single raster
Script: [merge_all.py](https://github.com/nextgis/dhi/blob/master/general/merge_all.py)

User inputs: 
* Name of the output VRT or TIF file (VRT is preferred)
* Folder with input tiles
* Folder for output file

Example:

```bash
python merge_all.py 2003.vrt x:\MCD15A2\2003\hdf\2003\ x:\MCD15A2\2003\hdf\2003\
```

##Prepare QA data
Script: [prepare_data.py](https://github.com/nextgis/dhi/blob/master/general/prepare_data.py)

Prepares QA data the same way main data is prepared.

User inputs: see above

Example:
```bash
python prepare_data.py MOD_Grid_MOD15A2:FparLai_QC x:\MCD15A3\2003\hdf\ x:\MCD15A2\2003\qa\ -e SIN
```

##Find rasters that are need to be patched (optional)
Script: [find_to_patch.py](https://github.com/nextgis/dhi/blob/master/general/find_to_patch.py)
This script may be used to determine rasters which are needed to be patched. Use <gdallocation> utility internally.

User inputs: 
* Input folder with rasters to be tested
* Output file with the list of rasters which are needed to be patched
* Test coordinates (--coor)
* Nodata value (--nodata)

Example:
```bash
python find_to_patch.py -if x:\MOD17A2\2015\tif-gpp\ -o x:\MOD17A2\2015\tif-gpp\rasters_to_patch.txt --coor 3414342.18392,7970068.87185 --nodata 32767
```
    
##Patch missing northern latitudes in main data and in QA data
Script: [patch_raster.py](https://github.com/nextgis/dhi/blob/master/general/patch_raster.py)

Reintroduces zeroes where they are present during the season, but miss during Jan, Feb and Nov, Dec. Script applies one the mid-season (summer) rasters where all pixels contain meaningful information as a mask, but it doesn't copy ANY information from this raster to the one being patched.

Note that not all rasters are being patched as many don't need patching.

User inputs: 
* Input folder and/or list of rasters to patch and/or file with the list of rasters to patch (this file may be obtained by using _find_to_patch.py_ script)
* Output folder
* Reference raster (-t)
* Highest meaningful value (-v)
* Nodata value (-n)

Example:

```bash
patch_raster.py -if x:/MOD13A2/2015/tif-evi -of x:/MOD13A2/2015/tif-evi-patch -rs 2015.01.17.tif,2015.02.02.tif -t 2015.07.12.tif -v 10000 -n -3000
```

**NOTE**: there are several modifications of this script for the certain product (e.g. [patch_raster_mod13a2.py](https://github.com/nextgis/dhi/blob/master/general/patch_raster_mod13a2.py) for MOD13A2 data)

##Patch missing northern latitudes in QA
Script: patch_raster.py

Does the same reintroduction for QA data. Note that 0 means perfect pixel so all reintroduced pixels are considered perfect, while this is not necessarily the case.

User inputs: see above

Example:
    
```bash
patch_raster.py -if x:/MOD13A2/2015/qa -of x:/MOD13A2/2015/qa-patch -rs 2015.12.03.tif,2015.12.19.tif -t 2015.07.12.tif -v 51199 -n 65535 -o 
```

##Get rid of fill values
Script: [calc_all.py](https://github.com/nextgis/dhi/blob/master/general/calc_all.py)

Apply simple calculation formula to turn all fill values to NODATA.

User inputs: 
* Input folder
* Output folder
* Value to use as a threshold (all values greater than val will be set to NODATA)
* Data type (Int32, Int16, Float64, UInt16, Byte, UInt32, Float32)

Example:
    
```bash
python calc_all.py y:\vcf\global\ y:\vcf\global\calc -v 200 -t UInt16
```

**NOTE**: there are several modifications of this script for the certain product (e.g. [calc_all_mod13a2.py](https://github.com/nextgis/dhi/blob/master/general/calc_all_mod13a2.py) for MOD13A2 data) with the hard-coded rules for this product only. 
    
##Apply QA to data of interest
Script: [qa_all.py](https://github.com/nextgis/dhi/blob/master/general/qa_all.py)

Joins together main data and QA to create new dataset where pixels with bad QA are masked to NODATA. Works in two steps:
1. Creates binary mask from each QA raster (calculation rules is hard-coded).
2. Apply mask to each raster in input folder

User inputs: 
* Folder with QA rasters
* Folder with rasters to apply QA rasters to
* Output folder

Example:

```bash
qa_all.py -s x:\dhi2\MCD15A2\2003\qa\ x:\dhi2\MCD15A2\2003\tif-lai-calc\ x:\dhi2\MCD15A2\2003\tif-lai-qa\
```

**NOTE**: there are several modifications of this script for the certain product (e.g. [qa_all_mod17a2.py](https://github.com/nextgis/dhi/blob/master/general/qa_all_mod17a2.py) for MOD17A2 data) with the hard-coded rules for this product only. 

##Mask final data with the certain mask
Script: [mask_all.py](https://github.com/nextgis/dhi/blob/master/general/mask_all.py)

Apply given binary mask to input rasters. Note: mask and rasters need to have the same dimensions. Optionaly GRASS may be used internally for the mask modifications (see source code). 

User inputs: 
* Input folder with rasters
* Output folder
* Mask (full path to the raster which will be used as a binary mask)

Example:

```bash
mask_all.py -if x:\MOD17A2\2015\tif-gpp-qa -rs 2015.01.01.tif -of x:\MOD17A2\2015\tif-gpp-qa-mask -m y:\dhi\masks\Fpar_NoData_sin_b.tif
```