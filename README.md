# Upper Columbia Watershed Stream Length Analysis

# Overview
This project used digital elevation data and hydrographic datasets to evaluate watershed-scale hydrologic connectivity across the Upper Columbia region in Montana.

Two complementary metrics were developed:
  1. Mean Downstream Flow Length - the average distance water would travel along modeled flow paths before reaching a watershed outlet.
  2. Total Stream Length - the cumulative length of mapped stream segments occurring within each watershed.

Together, these metrics provide insight into both drainage-path distance and the extent of the stream network within individual watersheds.

# Study Area
The study area consists of HU12 watersheds located within the Upper Columbia region in Montana. Watersheds were clipped to the extent of available elevation data to ensure all hydrologic calculations were performed using complete DEM coverage.

# Objectives
  - Calculate mean downstream flow lengths using DEM-derived hydrologic modeling.
  - Summarize downstream flow-length statistics by HU12 watershed.
  - Calculate total mapped stream length within each watershed.
  - Compare watershed drainage characteristics through spatial analysis and mapping.
  - Practice automating hydrologic geoprocessing workflows using Python and ArcPy.

# Data Sources
1. Elevation Data
   - USGS Digital Elevation Model (DEM) tiles.
2. Hydrography Data
   - NHDPlus High Resolution
   - NHD Flowline
   - Watershed Boundary Dataset (WBD HU12)
  
# Methodology
1. Downstream Flow Length Analysis
   - Mosaicked DEM tiles and established the study area.
   - Prepared elevation data in a projected coordinate system.
   - Filled DEM depressions to support continuous flow modeling.
   - Generated a D8 flow-direction raster.
   - Calculated downstream flow lengths.
   - Applied Zonal Statistics to summarize flow-length values by HU12 watershed.
   - Joined watershed-level statistics to the corresponding polygons.
2. Total Stream Length Analysis
   - Exported NHD flowlines into a standalone feature class.
   - Projected flowlines into a coordinate system suitable for distance measurements.
   - Clipped flowlines to the DEM study extent.
   - Calculated individual stream segment lengths in kilometers.
   - Used Summarize Within to calculate cumulative stream length by watershed.
   - Joined total stream-length values to HU12 watershed polygons.
3. ArcPy Automation
   - The geoprocessing workflows were also reproduced through Python and ArcPy automation.

   - This component provides hands-on practice translating manual GIS procedures into scripted workflows for repeatable spatial analysis.

# Resulting Maps
The analysis produced two watershed-level maps illustrating the outputs of the hydrologic geoprocessing workflows.

1. Mean Downstream Flow Length
   - Calculated mean downstream flow lengths for HU12 watersheds using DEM-derived flow direction and flow length.
   - Values ranged from approximately 0.3 to 826.8 km.
   - Results were visualized using graduated colors to represent differences between watersheds.
<img width="3300" height="2550" alt="Mean Flow Length Map" src="https://github.com/user-attachments/assets/c6e8e8c2-0923-4c67-a3c3-ddf2bad7da07" />


2. Total Stream Length
   - Calculated cumulative NHD stream lengths within individual HU12 watersheds.
   - Values ranged from 0 to 655.0 km.
   - Results were mapped using graduated colors to display watershed-level differences in total stream length.
<img width="3300" height="2550" alt="TotalStreamLength" src="https://github.com/user-attachments/assets/2197518c-761a-4e24-b87c-b3cf0d24a512" />

# Software and Tools
Software
  - ArcGIS Pro
  - Python/ArcPy

Key Geoprocessing Tools
  - Mosaic To New Raster
  - Project Raster
  - Fill
  - Flow Direction
  - Flow Length
  - Zonal Statistics as Table
  - Calculate Geometry Attributes
  - Summarize Within
  - Join Field

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)

University of Oklahoma


