# GISPR Module 10 - Remote Sensing with STAC and Cloud-Optimized GeoTIFFs

Finding the clearest summer Sentinel-2 scene over Seattle with a STAC search, then streaming just the city's pixels from Cloud-Optimized GeoTIFFs to map NDVI, in both Python (pystac-client + rasterio) and R (rstac + terra), with an ArcGIS Pro version alongside.

**View the full notebook with outputs:** https://jdoit0611.github.io/gispr-module10/GISPR_Module10_RemoteSensingSTAC.html

## Highlights
- Streamed 6 of 121 COG tiles (about 10 MB of a 208 MB band) to get Seattle's NDVI, with no full scene download
- Found that these Sentinel-2 files already had the -0.1 reflectance offset removed, and fixed it so NDVI matches across Python, R and ArcGIS Pro
- Ran the same pipeline on my final project area and split valley NDVI by height above the river using my 2020 LiDAR REM

## Seattle NDVI in ArcGIS Pro (streamed COG from Python)
![Seattle NDVI in ArcGIS Pro](EC3/Module%2010%20EC3/ec3_pro_ndvi.png)

## Puyallup valley NDVI by height above the river
![Puyallup NDVI by REM](outputs/module10/puyallup_ndvi_by_rem.png)
