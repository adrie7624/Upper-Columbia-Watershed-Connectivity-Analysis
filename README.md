# Upper Columbia Watershed Analysis

# Overview
This project used digital elevation data and hydrographic datasets to evaluate watershed-scale hydrologic connectivity across the Upper Columbia region in Montana.

Two complementary metrics were developed:
  1. Mean Downstream Flow Length - the average distance water would travel along modeled flow paths before reaching a watershed outlet.
  2. Total Stream Length - the cumulative length of mapped streams occurring within each watershed.

Together, these metrics provide insight into both drainage-path distance and the extent of the stream network within individual watersheds.

# Study Area
The study area consists of HU12 watersheds located within the Upper Columbia region in Montana. Watersheds were clipped to the extent of available elevation data to ensure all hydrologic calculations were performed using complete DEM coverage.

# Data Sources
1. Elevation Data
   - USGS Digital Elevation Model (DEM) tiles.
2. Hydrography Data
   - NHDPlus High Resolution
   - NHD Flowline
   - Watershed Boundary Dataset (WBD HU12)
  
# Workflow

