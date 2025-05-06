# WARNING: THIS PAGE IS WORK IN PROGRESS

Welcome to the SG Urban Data Analysis wiki! On this page, I explain how you can use Python to create grids with cells of different sizes and calculate the land use diversity and sector diversity in each cell. The code:

1. Creates a grid with cells of the desired size (e.g. 200m by 200m cells)
2. Intersects the grid with my datasets
3. Calculates the sector diversity and land use diversity in each cell and tabulates the data
4. Collects the mean and standard deviation of the calculated values for each grid

I created this code to help me understand how the size of the grid's cells affects my analyses of diversity and identify relationships between land use diversity and sector diversity.

## Shannon-Weaver Diversity Index

How does one calculate or represent diversity of firms and/or land use? There are many different indices for diversity such as the Gini-coefficient or the Hirschmann-Herfindahl index. I find that the Shannon-Weaver Index works best for the data available to me.

The Shannon-Weaver Index is typically used to measure biodiversity in ecosystem. The higher the value, the greater the biodiversity. In our case, we are using it to compare the diversity of companies from different sectors across regions. The index is calculated as follows:

```math
H = -\sum_{i=1}^R p_i*ln(p_i)
```
Where:

$p_i$ is the proportion of the total population belonging to sector $i$ so $0\leq p_i \leq 1$ 

The Shannon-Weaver equitability index, which measures how evenly distributed a population is amongst different sectors is just:

```math
E = H/ln(S)
```
Where:

$H$ is the diversity index of an area
$S$ is the total number of species/sectors in an area

We can use the same equations on land use diversity by measuring the proportion of land under different zoning types.

## Introduction to the Data

For land use diversity, we will use the Singapore Urban Redevelopment Authority's (URA) 2019 Masterplan. URA draws up Masterplan's to guide Singapore's land use and zoning policies for the next 5 to 10 years. It provides information on what economic activities an owner/tenant can do on each parcel of land, the maximum allowable floor area a developer can build on their parcel,  

For sector diversity, we will use data from Singapore's Accounting and Corporate Regulatory Authority (ACRA). ACRA maintains and publishes Singapore's corporate registry. It contains data on the names of companies registered in Singapore, their date of registration, the address of their headquarters (or some place they can be contacted at), and (importantly for us!) which economic sectors they belong to. 

To use this code, you will need to download:
* [ACRA Data](https://data.gov.sg/collections/2/view)
* Singapore's [Master Plan](https://data.gov.sg/datasets/d_8594ae9ff96d0c708bc2af633048edfb/view), published by the Urban Redevelopment Authority (URA)
*  [road_by_subzone_cleaned.csv](https://github.com/user-attachments/files/18985070/road_by_subzone_cleaned.csv). I created this by intersecting the subzone boundaries with Singapore's [road network](https://data.gov.sg/datasets/d_717cd51c67db03f2d9c7c18c89c32df1/view), also published by the Urban Redevelopment Authority (URA), in QGIS.

The coordinates of companies, are obtained via OneMap's API.

### Credits

I have copied the geocoding function created by [Shawn Tham](https://github.com/shawnthamks/OneMap-API). His code has helped me with countless geospatial analyses.

I would also like to thank Rinat Musin and Chaewon Ahn for their advice and support. 

### Data Sources

Accounting and Corporate Regulatory Authority. (2019). ACRA Information on Corporate Entities (2025) [Dataset]. data.gov.sg. Retrieved September 2, 2024 from https://data.gov.sg/datasets/d_8575e84912df3c28995b8e6e0e05205a/view

Urban Redevelopment Authority. (2023). Master Plan 2019 Land Use layer (2024) [Dataset]. data.gov.sg. Retrieved September 3, 2024 from [https://data.gov.sg/datasets/d_90d86daa5bfaa371668b84fa5f01424f/view](https://data.gov.sg/datasets/d_90d86daa5bfaa371668b84fa5f01424f/view)



## Importing Libraries and Data

We need a lot of libraries to assist with managing data, especially geospatial data!

The key libraries are:
* geopandas - this converts files like the Masterplan that are in the geojson format into data frames in python
* pandas - this converts files in the csv format, like our geocoded companies, into data frames
* shapely - this has important functions like area() that help calculate the area of polygons in our datasets

Limited information on the remaining libraries can be found in the comments below.

```python
import pandas as pd # handles data frames
import geopandas as gpd # handles our geojson files and ensure all data uses the same coordinate system
import shapely.geometry as geom
from shapely.geometry import Polygon # shapely helps us calculate the area that different zones occupy
import statistics # helps us calculates summary statistics like mean and standard deviation
import numpy as np
import re
```
Now, we will import the key datasets we need and ensure they are converted to the SVY21 coordinate system (also known as EPSG 3414). This coordinate system is suitable for analysing Singapore data, especially when we want to measure distances and area.

Typically, many datasets online often use EPSG4326 (aka WGS84), a coordinate system that is projected on to a sphere. Many functions in GIS and geospatial packages that measure distance and area work better with a coordinate system that has projected the localised area we are studying on to a flat plane like SVY21 for Singapore. 

So, for the dataset on companies, their sectors, and coordinates:
 
```python
# import data on companies that I need for analysis and convert to gdf in SVY21
sg_companies = pd.read_csv('sg_all_companies_geocoded.csv')
sg_companies_gdf = gpd.GeoDataFrame(
    sg_companies, geometry=gpd.points_from_xy(sg_companies.Longitude, sg_companies.Latitude), crs="EPSG:4326"
)
sg_companies_svy21 = sg_companies_gdf.to_crs(epsg=3414)
sg_companies_svy21 = sg_companies_svy21.drop(['Latitude', 'Longitude'], axis = 1)
```

For the URA Masterplan, I wish to carry out the same reprojection to SVY21. I also want to extract land use information from the geojson file's description column into a separate column so:

```python
# file is URA 2019 Masterplan published by URA
masterplan = gpd.read_file('MasterPlan2019LandUselayer.geojson')

# ensure file is in SVY21 coordinates system
masterplan_svy21 = masterplan.to_crs(epsg=3414)

# Extract land use from description into separate column
def lu_extractor(desc):
    lu_desc = re.findall('<th>LU_DESC<\/th> <td>(.*)</td> </tr><tr bgcolor=""> <th>LU_TEXT</th>', desc)
    lu_desc_cleaned = lu_desc[0]
    return lu_desc_cleaned

masterplan_svy21['lu_desc'] = masterplan_svy21['Description'].apply(lu_extractor)
```

## Defining Functions to Create Grids and Calculate Diversity

I first create a function that creates a grid with the desired cell size. I want my grids to always begin from the same coordinates and have SVY21 coordinates so I align the grids to the spatial boundaries of the URA Masterplan data.

```python
# set boundaries of all my grids to the boundaries of the Masterplan
min_x, min_y, max_x, max_y = masterplan_svy21.total_bounds

# define a function to create grid with cells of desired size
# it will take cell size as input and output a geodataframe that can be used or exported
def grid_generator(cell_length):
    cell_size = cell_length
    # create a list to append cells to
    grid_cells = []
    x = min_x
    while x < max_x:
        y = min_y
        while y < max_y:
            # Create a grid cell based on desired size
            cell = Polygon([
                (x, y),
                (x + cell_size, y),
                (x + cell_size, y + cell_size),
                (x, y + cell_size),
            ])
            grid_cells.append(cell)
            y += cell_size  # Move in the y direction by the size of the grid cell
        x += cell_size  # Move in the x direction by the size of the grid cell
    # Place grid cells into geodataframe
    grid_gdf = gpd.GeoDataFrame(geometry=grid_cells)
    # Set coordinate system to SVY21
    grid_gdf.set_crs(masterplan_svy21.crs, inplace=True)
    grid_gdf['id'] = range(1, len(grid_gdf) + 1)
    grid_gdf = grid_gdf[['id', 'geometry']]
    return grid_gdf
```
### Functions to calculate land use diversity

After defining a function to create grids with different cell sizes, we then define functions that help calculate the land use diversity in each cell.

The Shannon-Weaver Index requires the use of the natural logarithm so it helps to define a function that helps us to deal with exceptions that arise from applying the natural log (e.g. $ln(0)$).

```python
# define a function that returns the natural log of a number and returns 0 if number is 0 or less
# this helps to deal with exceptions that will arise
def nat_log(x):
    if x > 0:
        result = np.log(x)
        return result
    else:
        result = 0
        return result

# define functions needed to calculate land use diversity
def lu_diversity_calculator(cell_number):
    # create data frame will all land use data about the cell
    cell_LU = LU_grid[LU_grid['id'] == cell_number]
    
    # Find the total land area of the cell
    cell_area = sum(cell_LU['area'])
    # Find area taken up by each land use
    LU_freq = cell_LU.groupby(['lu_desc'])['area'].sum().reset_index(name='area')
    LU_freq['p'] = LU_freq['area']/cell_area
    
    # Calculate shannon-weaver diversity index step-by-step
    # Start with natural log of p
    LU_freq['ln p'] = LU_freq['p'].apply(nat_log)
    LU_freq['product'] = LU_freq['p']*LU_freq['ln p']
    # return diversity index
    H = -(sum(LU_freq['product']))
    return H

def lu_equitability_calculator(index, cell_number):
    cell_LU = LU_grid[LU_grid['id'] == cell_number]
    S = len(cell_LU['lu_desc'].unique())
    if S > 0:
        lnS = np.log(S)
        if lnS == 0:
            E = 1
        else:
            E = index/lnS
    else:
        E = 1
    return E
``` 
### Functions to calculate sector diversity

These functions work similarly to the land use diversity functions but are adapted to work with our companies dataset.

```python
# define functions needed to calculate sector diversity
def sector_diversity_calculator(cell_number):
    cell_companies = company_grid[company_grid['id'] == cell_number]
    
    # Create a frequency table and convert to fraction of all companies
    cell_freq = cell_companies.groupby(['primary_ssic_code'])['entity_name'].count().reset_index(name='Count')
    total_companies = sum(cell_freq['Count'])
    cell_freq['p'] = cell_freq['Count']/total_companies
    
    # Create derivatives for Shannon-Weaver Index
    cell_freq['ln p'] = cell_freq['p'].apply(nat_log)
    cell_freq['product'] = cell_freq['p']*cell_freq['ln p']

    H = -sum(cell_freq['product'])

    return H

def sector_equitability_calculator(index, cell_number):
    cell_df = company_grid[company_grid['id'] == cell_number]
    S = len(cell_df['primary_ssic_code'].unique())
    if S > 0:
        lnS = np.log(S)
        if lnS == 0:
            E = 1
        else:
            E = index/lnS
    else:
        E = 1
    return E
```
## The Loop: Running the calculations for different grid sizes

To automatically calculate diversity for grids with different cell sizes, we need to create a loop that 1) creates each grid, 2) intersects the grid with the land use and firm location data, and 3) uses the functions we defined above to calculate diversity in each cell.

We start by generating a range of cell sizes for the grids we wish to test and some empty lists to hold summary statistics on each grid like the average land use diversity of each cell in the grid. When we analyse the summary statistics later, we will know how cell size affects diversity.

```python
# create a list of cell sizes
cell_sizes = []
for i in range(200, 2050, 50):
    cell_sizes.append(i)

# create lists for other summary statistics
sector_H_means = []
sector_E_means = []
LU_H_means = []
LU_E_means = []

sector_H_sds = []
sector_E_sds = []
LU_H_sds = []
LU_E_sds = []
```
After setting up, we run the **key loop** in this analysis.

Apart from the functions we just defined, the loop performs important steps like calculating the area of polygons in the intersection of our grid and the land use plan and assigning all companies to a grid cell (we intersect the company data with the grid). The comments should help guide you through what each step does. 

```python
for size in cell_sizes:
    # generate grid of desired size
    grid_gdf = grid_generator(size)
    
    # set up gdf for land use diversity analysis
    LU_grid = gpd.overlay(grid_gdf, masterplan_svy21, how='intersection')
    LU_grid['area'] = LU_grid.geometry.area # calculate area of the various polygons created by the intersection
    
    # create list of cell id to run through and empty lists for data on each cell
    LU_cell_ids = list(LU_grid['id'].unique())
    LU_diversity = []
    LU_equitability = []

    # create loop to run through different cells and caluclate LU diversity
    for cell in LU_cell_ids:
        # calculate land use diversity 
        LU_H = lu_diversity_calculator(cell)
        LU_diversity.append(LU_H)
        
        # calculate land use equitability
        LU_E = lu_equitability_calculator(LU_H, cell)
        LU_equitability.append(LU_E)
    
    # put land use diversity data in data frame
    dict = {'id':LU_cell_ids,
       'LU diversity':LU_diversity,
       'LU equitability':LU_equitability}

    LU_data = pd.DataFrame(dict)

    # collect summary statistics about the land use diversity of cells
    LU_H_mean = statistics.mean(LU_diversity)
    LU_H_means.append(LU_H_mean)
    LU_E_mean = statistics.mean(LU_equitability)
    LU_E_means.append(LU_E_mean)
    
    LU_H_sd = statistics.stdev(LU_diversity)
    LU_H_sds.append(LU_H_sd)
    LU_E_sd = statistics.stdev(LU_equitability)
    LU_E_sds.append(LU_E_sd)
    
    
    # set up gdf for sector diversity analysis
    company_grid = gpd.overlay(grid_gdf, sg_companies_svy21, how ='intersection', keep_geom_type=False)
    company_grid = company_grid.drop(['geometry'], axis = 1)
    company_grid = company_grid.merge(grid_gdf, how = 'left', on = 'id')
    
    # create list of cell id to run through
    cell_ids = list(company_grid['id'].unique())
    sect_diversity = []
    sect_equitability = []

    # create loop to run through different cells and calculate sector diversity
    for cell in cell_ids:
        # calculate sector diversity
        H = sector_diversity_calculator(cell)
        sect_diversity.append(H)
        
        # calculate sector equitability
        E = sector_equitability_calculator(H, cell)
        sect_equitability.append(E)
    
    # put sector diversity data in data frame
    dict = {'id':cell_ids,
       'sect diversity':sect_diversity,
       'sect equitability':sect_equitability}

    sector_data = pd.DataFrame(dict)

    # collect summaries of sector statistics
    sector_H_mean = statistics.mean(sect_diversity)
    sector_H_means.append(sector_H_mean)
    sector_E_mean = statistics.mean(sect_equitability)
    sector_E_means.append(sector_E_mean)
    
    sector_H_sd = statistics.stdev(sect_diversity)
    sector_H_sds.append(sector_H_sd)
    sector_E_sd = statistics.stdev(sect_equitability)
    sector_E_sds.append(sector_E_sd)

    # merge sector data and land use data together and export
    diversity_data = sector_data.merge(LU_data, how = 'left', on = 'id')
    diversity_gdf = grid_gdf.merge(diversity_data, how = 'left', on = 'id')
    diversity_gdf.to_file(str(size) + '_sect_LU_diversity.geojson', driver = 'GeoJSON')
```
Once the loop finishes running, combine all the summary statistics into a data frame for future analysis.

```python
# combine summary statistics for each grid size
dict = {'cell size':cell_sizes,
       'LU_H_means':LU_H_means,
       'LU_E_means':LU_E_means,
        'LU_H_sds': LU_H_sds,
        'LU_E_sds': LU_E_sds,
        'sector_H_means': sector_H_means,
        'sector_E_means': sector_E_means,
        'sector_H_sds': sector_H_sds,
        'sector_E_sds': sector_E_sds
       }

grid_size_data = pd.DataFrame(dict)
grid_size_data.to_csv('test_grid_size_effect.csv')
```
All the data has been processed, collected, and exported to csv files for future use.

## Analysing Results

In this final section, I plan to share some of the findings from the calculations. I will only discuss how cell size affects diversity measures here and leave discussions on the correlation between land use diversity and sector diversity for a separate page (it needs a lot more analysis!).

I make a line plot of mean diversity against cell size to observe the trend. I do the same with my standard deviation data.
