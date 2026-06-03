# Notebooks

This directory contains Jupyter notebooks for exploratory analysis and prototyping.

**Important**: The notebook `download_geopackages.ipynb` should be run first, as it downloads and prepares the necessary geopackages that other notebooks depend on.

## SIF Notebooks (3)

- **tropomi_sif_notebook.ipynb**: Downloads and visualizes TROPOMI SIF Level 2B data for a specific date over Quebec. Workflow: 
  1. Download SIF data using STAC API for a given date
  2. Filter data overlapping with Quebec boundary (requires shapefiles from download_geopackages.ipynb)
  3. Extract SIF_Corr_743, cloud fraction, and land cover mask data
  4. Create three-panel visualization showing SIF values, cloud fraction, and land cover types over Quebec

- **annual_sif_gif.ipynb**: Generates an animated GIF of weekly composite SIF data over Quebec for a full year. Workflow:
  1. Generate weekly date ranges for the selected year
  2. For each week, download all L2B SIF data overlapping Quebec
  3. Extract SIF data and create area-weighted 5km x 5km grid in CEA projection
  4. Save each week's grid as GeoTIFF and delete raw data files
  5. Load all GeoTIFFs, create plots with common color scale, and generate animated GIF

- **gridding_framework_test.ipynb**: Tests the gridding framework functionality with synthetic data. This notebook validates the area-weighted gridding approach used in annual_sif_gif.ipynb before applying it to real satellite data.

## Fire Maps Generation (1)

- **fire_contour_map.ipynb**: Analyzes and visualizes historical fire data from 1972-2022. Workflow:
  1. Load FEUX_CONT_SIMP_1972_2022.shp fire contours shapefile
  2. Allow user to specify analysis year (default: 2021)
  3. Filter fire data for the selected year
  4. Generate statistical distributions for fire attributes (cause, section, area)
  5. Create interactive folium map showing fire perimeters for the selected year
  6. Save statistical plots and interactive map to data directory

## NASA Harmonized Data (HLS) Notebook (1)

- **fire_hls_timelapse.ipynb**: Creates a timelapse of NDVI from HLS Sentinel-2 data for a specific forest fire. Workflow:
  1. Load fire contours shapefile and select fire by CLE ID
  2. Compute expanded bounding box (2x width and height) around fire perimeter
  3. Define time range (±2 months from fire start date)
  4. Search and download HLS Sentinel-2 VI products using earthaccess (NASA Earthdata login required)
  5. Extract NDVI data, apply quality filters (cloud coverage, fire coverage, valid pixels)
  6. Create timelapse animation showing NDVI changes over time
  7. Save animation as GIF to data folder

---