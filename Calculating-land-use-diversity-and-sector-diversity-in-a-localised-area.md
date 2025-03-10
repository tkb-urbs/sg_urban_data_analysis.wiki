# WARNING: THIS PAGE IS WORK IN PROGRESS

Welcome to the SG Urban Data Analysis wiki! On this page, I explain how you can use Python to create grids with cells of different sizes and calculate the land use diversity and sector diversity in each cell

## Introduction to the Data

For land use diversity, we will use the Singapore Urban Redevelopment Authority's (URA) 2019 Masterplan. URA draws up Masterplan's to guide Singapore's land use and zoning policies for the next 5 to 10 years. It provides information on what economic activities an owner/tenant can do on each parcel of land, the maximum allowable floor area a developer can build on their parcel,  

For sector diversity, we will use data from Singapore's Accounting and Corporate Regulatory Authority (ACRA). ACRA maintains and publishes Singapore's corporate registry. It contains data on the names of companies registered in Singapore, their date of registration, the address of their headquarters (or some place they can be contacted at), and (importantly for us!) which economic sectors they belong to. 

To use this code, you will need to download:

### Importing Libraries 

We need a lot of libraries to assist with managing data, especially geospatial data!
```python
import pandas as pd # handles data frames
import geopandas as gpd # handles our geojson files and ensure all data uses the same coordinate system
import shapely.geometry as geom
from shapely.geometry import Polygon # shapely helps us calculate the area that different zones occupy
import statistics # helps us calculates summary statistics like mean and standard deviation
import numpy as np
import re
```
Now, we will import the key datasets we need.
```python
# import data on companies that I need for analysis and convert to gdf in SVY21
sg_companies = pd.read_csv('sg_all_companies_geocoded.csv')
sg_companies_gdf = gpd.GeoDataFrame(
    sg_companies, geometry=gpd.points_from_xy(sg_companies.Longitude, sg_companies.Latitude), crs="EPSG:4326"
)
sg_companies_svy21 = sg_companies_gdf.to_crs(epsg=3414)
sg_companies_svy21 = sg_companies_svy21.drop(['Latitude', 'Longitude'], axis = 1)
```
## Defining Functions to Create Grids and Calculate Diversity