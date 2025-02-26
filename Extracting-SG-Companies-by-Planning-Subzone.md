Welcome to the SG Urban Data Analysis wiki! On this page, I will explain how you can use Python to extract data on companies located in one of Singapore's planning subzones.

## Introduction to Data Sources

We will primarily use data from Singapore's Accounting and Corporate Regulatory Authority (ACRA). ACRA maintains and publishes Singapore's corporate registry. It contains data on the names of companies registered in Singapore, their date of registration, the address of their headquarters (or some place they can be contacted at), and which economic sectors they belong to. This enables to analyse things like the sectoral make-up of a local economy.


To use this code, please download the following into one folder:
* [ACRA Data](https://data.gov.sg/collections/2/view)
* Singapore's [planning subzone boundaries](https://data.gov.sg/datasets/d_8594ae9ff96d0c708bc2af633048edfb/view), published by the Urban Redevelopment Authority (URA)
*  [road_by_subzone_cleaned.csv](https://github.com/user-attachments/files/18985070/road_by_subzone_cleaned.csv). I created this by intersecting the subzone boundaries with Singapore's [road network](https://data.gov.sg/datasets/d_717cd51c67db03f2d9c7c18c89c32df1/view), also published by the Urban Redevelopment Authority (URA), in QGIS.

The coordinates of companies, are obtained via OneMap's API.

### Credits

I have copied the geocoding function created by [Shawn Tham](https://github.com/shawnthamks/OneMap-API). His code has helped me with countless geospatial analyses.

I would also like to thank Rinat Musin and Chaewon Ahn for their advice and support. 

### Data Sources

Accounting and Corporate Regulatory Authority. (2019). ACRA Information on Corporate Entities (2025) [Dataset]. data.gov.sg. Retrieved September 2, 2024 from https://data.gov.sg/datasets/d_8575e84912df3c28995b8e6e0e05205a/view

Urban Redevelopment Authority. (2019). Master Plan 2019 Subzone Boundary (No Sea) (GEOJSON) (2024) [Dataset]. data.gov.sg. Retrieved November 11, 2024 from [https://data.gov.sg/datasets/d_8594ae9ff96d0c708bc2af633048edfb/view](https://data.gov.sg/datasets/d_8594ae9ff96d0c708bc2af633048edfb/view)

Urban Redevelopment Authority. (2020). Road Network (2024) [Dataset]. data.gov.sg. Retrieved September 25, 2024 from [https://data.gov.sg/datasets/d_717cd51c67db03f2d9c7c18c89c32df1/view](https://data.gov.sg/datasets/d_717cd51c67db03f2d9c7c18c89c32df1/view)

## Creating Functions to Extract Data

First, we import the python libraries needed to manage the data.

`import pandas as pd # for managing data frames
import geopandas as gpd # for managing our kml files like the subzone map
from shapely.geometry import Point # this deals with coordinates in csv files
import requests # to request coordinates fromOneMap API`

Second, we create a list of files needed by the functions to run.

`# Create lists of files required by functions
roads = pd.read_csv('road_by_subzone_cleaned.csv') # this file contains list of all roads in SG and the subzones they run through

geojson_file = 'ura_subzone_boundary.geojson' # download URA subzone boundaries as a geojson from data.gov.sg
geojson_gdf = gpd.read_file(geojson_file)

acra_files = ['ACRAInformationonCorporateEntitiesA.csv',
             'ACRAInformationonCorporateEntitiesB.csv',
             'ACRAInformationonCorporateEntitiesC.csv',
             'ACRAInformationonCorporateEntitiesD.csv',
             'ACRAInformationonCorporateEntitiesE.csv',
             'ACRAInformationonCorporateEntitiesF.csv',
             'ACRAInformationonCorporateEntitiesG.csv',
             'ACRAInformationonCorporateEntitiesH.csv',
             'ACRAInformationonCorporateEntitiesI.csv',
             'ACRAInformationonCorporateEntitiesJ.csv',
             'ACRAInformationonCorporateEntitiesK.csv',
             'ACRAInformationonCorporateEntitiesL.csv',
             'ACRAInformationonCorporateEntitiesM.csv',
             'ACRAInformationonCorporateEntitiesN.csv',
             'ACRAInformationonCorporateEntitiesO.csv',
             'ACRAInformationonCorporateEntitiesP.csv',
             'ACRAInformationonCorporateEntitiesQ.csv',
             'ACRAInformationonCorporateEntitiesR.csv',
             'ACRAInformationonCorporateEntitiesS.csv',
             'ACRAInformationonCorporateEntitiesT.csv',
             'ACRAInformationonCorporateEntitiesU.csv',
             'ACRAInformationonCorporateEntitiesV.csv',
             'ACRAInformationonCorporateEntitiesW.csv',
             'ACRAInformationonCorporateEntitiesX.csv',
             'ACRAInformationonCorporateEntitiesY.csv',
             'ACRAInformationonCorporateEntitiesZ.csv',
             'ACRAInformationonCorporateEntitiesOthers.csv']`

# ACRA data is big, so I pull out only columns that interest me
desired_columns =['entity_name',
                 'entity_type_description',
                 'business_constitution_description',
                 'entity_status_description',
                 'registration_incorporation_date',
                 'block',
                 'street_name',
                 'primary_ssic_code',
                 'primary_ssic_description',
                 'primary_user_described_activity',
                 'secondary_ssic_code',
                 'secondary_ssic_description',
                 'secondary_user_described_activity']`