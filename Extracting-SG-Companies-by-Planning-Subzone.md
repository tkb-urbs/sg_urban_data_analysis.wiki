Welcome to the SG Urban Data Analysis wiki! On this page, I explain how you can use Python to extract data on companies located in one of Singapore's planning subzones.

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

First, I import the python libraries needed to manage the data.

```python
import pandas as pd # for managing data frames
import geopandas as gpd # for managing our geojson files like the subzone map
from shapely.geometry import Point # this deals with coordinates in csv files
import requests # to request coordinates from OneMap API
```

Next, I create a list of files needed by the functions to run and a list of the columns I want from the ACRA dataset.

```python
# Create lists of files required by functions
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
             'ACRAInformationonCorporateEntitiesOthers.csv']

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
                 'secondary_user_described_activity']
```

### Component Functions - Road Selection and Geocoding

Now, I will explain my approach to extracting companies by subzone. I created these functions as geocoding every company in the registry takes too long. OneMap only allows 250 calls per minute. This means we can only assign 250 companies to coordinates per minute so if we have over half a million companies, the entire process of geocoding will take around 1.5 days (believe me, I have done this!). 

Every company in the corporate registry lists the street they are on. If I figure out which streets are in the subzone, and I extract all the companies on those streets, I will get all the companies inside the subzone (plus a few outside as many roads extend beyond subzone boundaries).

I define a function that takes the name of a subzone in caps (e.g. "TAI SENG") as input and outputs a list of all the roads that intersect with that subzone.

```python
# define a function to select roads in subzone
def road_selector(subzone_name):
    subzone_roads = roads[roads['SUBZONE_N'] == subzone_name]
    subzone_roads = list(subzone_roads.RD_NAME.unique()) # need to do this as road dataset includes segments of the same road
    return subzone_roads
```

I then define a function to that takes the address of a company as input, searches for that address in the OneMap API, and requests for the corresponding coordinates as an output. Again, this function is the work of [Shawn Tham](https://github.com/shawnthamks/OneMap-API).

```python
# function to get coordinates from OneMap by Shawn Tham. This will not work after June 2025 as OneMap will require token authentication.
def getcoordinates(address):
    req = requests.get('https://www.onemap.gov.sg/api/common/elastic/search?searchVal='+address+'&returnGeom=Y&getAddrDetails=Y&pageNum=1')
    resultsdict = eval(req.text)
    if len(resultsdict['results'])>0:
        return resultsdict['results'][0]['LATITUDE'], resultsdict['results'][0]['LONGITUDE']
    else:
        pass
```

### Main Function - Extract Companies by Subzone

After defining the above functions, I am going to nest them within a larger function that will take the name of a subzone as input and do the following:
1. Extract a list of roads in the input subzone from [road_by_subzone_cleaned.csv](https://github.com/user-attachments/files/18985070/road_by_subzone_cleaned.csv) using the `road_selector(subzone_name)` function
2. Extract companies, and their data, from the ACRA corporate registry that locate on those roads as a data frame
3. Loop through the companies and use the `getcoordinates(address)` function to obtain their coordinates
4. Add the coordinates to the data frame with the company information and export it as a csv file

The code and loop used to verify if the function successfully extracted a company's coordinates is also the work of Shawn Tham.

```python
# define a function to select companies with address on selected roads and geocode them
def subzone_company_selector(subzone_name):
    road_list = road_selector(subzone_name)
    subzone_companies = pd.DataFrame(columns = desired_columns)
    
    for file in acra_files:
        acra_df = pd.read_csv(file, usecols = desired_columns)
        extracted_df = acra_df.loc[acra_df['street_name'].isin(road_list)]
        subzone_companies = pd.concat([subzone_companies,extracted_df])

    # Attach coordinates to companies (the loop and method are also by Shawn Tham)
    subzone_companies['address'] = subzone_companies['block']+ ' '+ subzone_companies['street_name']
    addresslist = subzone_companies['address']
    coordinateslist = []
    count = 0
    failed_count = 0

    # create loop to retrieve coordinates
    for address in addresslist:
        try:
            if len(getcoordinates(address))>0:
                count = count + 1
                print('Extracting',count,'out of',len(addresslist),'addresses')
                coordinateslist.append(getcoordinates(address))
        except:
            count = count + 1
            failed_count = failed_count + 1
            print('Failed to extract',count,'out of',len(addresslist),'addresses')
            coordinateslist.append(None)
    print('Total Number of Addresses With No Coordinates',failed_count)

    # Append coordinates to original data and export as csv
    subzone_companies.reset_index(drop=True, inplace=True)

    df_coordinates = pd.DataFrame(coordinateslist)
    df_combined = subzone_companies.join(df_coordinates)
    df_combined  = df_combined .rename(columns={0:'Latitude', 1:'Longitude'})

    file_name = subzone_name + ".csv"
    df_combined.to_csv(file_name, encoding='utf-8', index=False)
    return file_name
```
The csv file will appear in the folder with all the other files.

### Clipping Companies outside Subzone

The final step is to clip away companies that locate on parts of the streets that fall outside the subzone. The function below extracts the geometry of the boundary of the subzone and then removes companies whose coordinates do not fall within that boundary.

```python
# create a function to isolate subzone from geojson. ensure only companies within subzone get selected
def subzone_clipper(subzone_name, csv_file_name):
    
    # extract geometry of desired subzone
    column_name = 'Description'
    search_string = '<td>' + subzone_name + '<\/td>'
    
    desired_row = geojson_gdf[geojson_gdf[column_name].str.contains(search_string, na=False)]
    
    # bring in company data from csv file
    company_df = pd.read_csv(csv_file_name)
    geometry = [Point(lon, lat) for lon, lat in zip(company_df['Longitude'], company_df['Latitude'])]
    company_gdf = gpd.GeoDataFrame(company_df, geometry=geometry)
    company_gdf.set_crs("EPSG:4326", allow_override=True, inplace=True)

    # clip to subzone
    clipped_gdf = gpd.clip(company_gdf, desired_row.geometry)
    clipped_gdf.to_csv(subzone_name + ' companies.csv', index=False)
```
After defining the functions, you can run the code as follows
``` python
# run function with desired subzone in caps e.g. "TAI SENG"
file_name = subzone_company_selector("TAI SENG")
subzone_clipper("TAI SENG", file_name) # you may nest the above function as an input here instead
```
Now you have a csv file, with coordinates, of all the registered companies in a planning subzone.

### Sample Output Data

I have attached some sample csv files that I have previously extracted for my research (the naming conventions might be different):

* [joo_seng_companies.csv](https://github.com/user-attachments/files/19001245/joo_seng_companies.csv)
* [ONE NORTH.csv](https://github.com/user-attachments/files/19001248/ONE.NORTH.csv)
