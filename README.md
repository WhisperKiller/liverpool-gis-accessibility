Overview

This project develops a spatial accessibility model to measure neighbourhood-level proximity to:

Hospitals and GP surgeries

Bus stops

Train stations

Using OpenStreetMap data and Python-based geospatial tooling, the analysis quantifies how physically accessible key services are across the city.

Data

OpenStreetMap (healthcare and transport POIs)

Liverpool administrative boundary

(Next phase) LSOA polygons and Index of Multiple Deprivation

Methodology

Extract Liverpool boundary using OSMnx

Retrieve healthcare and transport points from OpenStreetMap

Clean and structure GeoDataFrames

Transform CRS to EPSG:27700 (British National Grid) for accurate distance calculation

Compute proximity metrics (planned stage)

Visualise outputs using interactive maps and choropleths

Tools

Python · GeoPandas · OSMnx · Shapely · PyProj · Folium

Purpose

This project demonstrates:

Open geospatial data ingestion

Coordinate system management

Spatial feature engineering

Proximity-based modelling

Geospatial visual analytics
