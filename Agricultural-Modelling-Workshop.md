**Presented by University of Southern Queensland (UniSQ) and the Agricultural Research Federation (AgReFed)**

# Introduction
If you are familiar with Python this workshop is straightforward for you. However, you can also learn Python through this workshop. 

**Join the virtual AgReFed Python environment by clicking the button below and signing in with AAF:**

[AgReFed Python Environment](https://jupyterhub.rc.nectar.org.au/hub/login?next=%2Fhub%2F)

# Pre-Workshop Setup 

## Jupyter Hub Python environment
We will be using an online "Jupyter Hub" python environment for the workshop. This environment contains all the required libraries and packages pre-configured to run the developed "notebooks" or your own notebooks on-demand with a "Jupyter Lab" ide. 

Navigate your browser to https://jupyterhub.rc.nectar.org.au/ 

Click the _Sign in with AAF_ button.  

![NectarJupyterService](https://user-images.githubusercontent.com/47757097/233511966-44684650-9ead-40b8-8f86-57ddcc7dc6f7.JPG)

Go through your institutional sign-in process then you can see the server options.

![ServerOptions](https://user-images.githubusercontent.com/47757097/233513251-6152f68b-16b8-45c6-9481-91db04081a72.JPG)

Select the _AgReFed Python environment_ option and then click _START_. The environment has all required packages to run the developed Ag Modelling notebooks. 

You should now be in a "Jupyter Lab" interface. Select the _Notebook>Python3(ipykernel)_ to get started!

![JuputerLab](https://user-images.githubusercontent.com/47757097/233523940-c6fb2c03-9277-4667-a49b-cb0bb49ce6e3.JPG)

You are now ready to try the Ag Modelling notebooks!

## SILO data
You must provide a valid email address when requesting point datasets via SILO [website](https://www.longpaddock.qld.gov.au/silo/point-data/) or [API](https://www.longpaddock.qld.gov.au/silo/api-documentation/). 

## Crop modelling data
The frosted wheat yield database is too large to include in the _github_ repository. You thus need to pull down the database file from the AgReFed data cache. This is designed to run from the AgReFed container in the National Jupyterhub Service, if running elsewhere the paths may need to be adjusted.

```python
import os
import requests
```

Base URL to the frosted wheat yield dataset
```python
base_url_of_crop_modelling_data = 'https://data.agrefed.org.au/crop_modelling/'
```

Filename of the Frosted Wheat yield dataset
```python
filename_of_crop_modelling_data = 'fiFrostImpactYearly_n.csv.gz'
```

Path to local storage
```python
local_path_to_crop_modelling_data = os.path.join(os.sep, 'home', 'jovyan', 'crop_modelling_data')
```

Complete filename with path
```python
local_filename_crop_modelling_data = os.path.join(local_path_to_crop_modelling_data, filename_of_crop_modelling_data) 
```

Create the local storage directory
```python
if not os.path.exists(local_path_to_crop_modelling_data):
    os.mkdir(local_path_to_crop_modelling_data)
```

Download and save data file
```python
if not os.path.isfile(local_filename_crop_modelling_data):
    with requests.get(base_url_of_crop_modelling_data + filename_of_crop_modelling_data, stream=True) as r:
        r.raise_for_status()
        with open(local_filename_crop_modelling_data, 'wb') as f:
            for chunk in r.iter_content(chunk_size=8192):
                f.write(chunk)
```
Now, you can click on the _crop_modelling_data_ folder in your workspace to see the database file needed to work with.

![CropModellingData](https://user-images.githubusercontent.com/47757097/236078748-b9d68776-2f98-4f26-87c9-b04596a8b49a.JPG)
## Other data
We also need other data for running notebooks of today's workshop. Let's use a _git_ command to put it onto our server:
```python
!git clone https://github.com/AgReFed/crop-modelling-notebooks.git && cd crop-modelling-notebooks && git checkout data
```
# Notebook 1: Optimising sowing date

* **Compatibility:** We use _matplotlib.pyplot.subplots_ with cartopy projection for mapping. The attribute _.set_extent_ doesn't work here so we use the attributes _.set_xlim_ and _.set_ylim_ instead.
* **Products used:** GRDC + CSIRO + UniSQ + UQ's calibrated wheat yield simulation database with frost and heat impacts ([An-Vo _et al._ 2018, Ecological Economics](https://www.sciencedirect.com/science/article/pii/S0921800916314203)). This dataset is stored in the file _fiFrostImpactYearly_n.csv_. We also need information of the studied sites being stored in _station.csv_ as well as the shape file for Australia state boundaries _STE_2021_AUST_GDA2020.shp_ and _STE_2021_AUST_GDA2020.shx_.  

## Background
Wheat is the main winter crop sown along the coast or close to the coast from the East to the West of Australia (wheatbelt).
While growers' sowing rules vary among the wheatbelt depending on rainfall, soil water and local conditions, agricultural researchers
might want to know a better sowing window (and best sowing date) that can achieve long-term optimal wheat yield for different
growing sites. We demonstrate this application through a concept in Figure 1. 
   
![OptSow](https://user-images.githubusercontent.com/47757097/233527284-59c3d457-cef8-4fb0-a987-2753619c3d98.JPG)
**Figure 1**: Conceptual diagram for optimising sowing date.

## Description
We are going to work with a wheat yield simulation database generated by Ag Model (APSIM Wheat) simulation for 59 sites across the wheatbelt (please see **products used**). At each site, you can visualise wheat yield distribution (57 years from 1957 to 2013) for each sowing date and across the current sowing window. You can then determine the best sowing date that can give the best long-term average yield for the site. You can then built an interactive map showing the best sowing date and associated wheat yield for each site when click on it in the map.

You can learn the convenience of object oriented Python and Jupyter Lab via:
* Using nested dataframes with _pandas_ including its own visualisation power 
* Using _geopandas_ to build static maps
* Plotting with _matplotlib_
* Building interactive map with _folium_

## Getting started
Loading modules and packages

```python
import geopandas as gpd
import matplotlib
import matplotlib.pyplot as plt
import pandas as pd
import cartopy.crs as ccrs
import cartopy.feature as cfeature
from cartopy.feature import ShapelyFeature
from cartopy.io.shapereader import Reader
import numpy as np
import netCDF4
from netCDF4 import num2date, date2num, date2index  # To deal with time variables
from scipy import signal
import math
from mpl_toolkits.basemap import Basemap
from mpl_toolkits.axes_grid1 import make_axes_locatable
import mapclassify as mc  
```
## Formulating the application
Loading required data other than wheat yield data
```python
stations = r'stations.csv'                                                # Data regarding information for studied sites
# Loading the data
dfS = pd.read_csv(stations, sep = r'\s*,\s*', engine = 'python')
dfS
```
Using _geopandas_ to convert _long_ and _lat_ to points
```python
dfG = gpd.GeoDataFrame(dfS, geometry = gpd.points_from_xy(
dfS.Longitude, dfS.Latitude))
dfG
```
Loading shapefile for Australia states
```python
states_path = 'STE_2021_AUST_GDA2020.shp'                                 # Shapefile for Australia states
state_feature = ShapelyFeature(Reader(states_path).geometries(),          # Get the state features for later mapping
                               crs=ccrs.PlateCarree(), 
                               edgecolor = 'black')
shapefile = gpd.read_file(states_path)
shapefile
```
Mapping the studied sites
```python
fig, ax = plt.subplots(1,1, subplot_kw=dict(projection=ccrs.PlateCarree()))
ax.set_xlim([112.5, 154])
ax.set_ylim([-39, -22])
ax.coastlines(color='black', linewidth=1, resolution='50m')
ax.set_title('Studied sites across the Australian wheatbelt')
ax.set_axis_off()
ax.add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
dfG.plot(ax = ax, color = 'b', markersize=80, zorder=2)
fig.set_size_inches(12,8)
```
The map of studied sites should appear:

![NB1_Sites](https://user-images.githubusercontent.com/47757097/233567888-f82e6603-d1dc-43c6-84ec-110ccadc5cad.JPG)

## Wheat yield database
Loading the simulated wheat yield database with frost and heat impacts
```python
dfY = pd.read_csv(local_filename_crop_modelling_data, compression='gzip', index_col = 'sites')
dfY
```
![LoadedCropData](https://user-images.githubusercontent.com/47757097/236079273-82de4c49-ffb1-48dc-897b-09b8f5f38e9f.JPG)

## Working with wheat yield data at a site
Extracting wheat yield data for a site (Carnamah)
```python
dfY_Carnamah = dfY.loc[dfS.loc[55, "Weather Station"], :]
dfY_Carnamah
```

Extracting wheat yield data for the current genotype at that site
```python
dfY0_Carnamah = dfY_Carnamah[dfY_Carnamah['post_head'] == '0']
dfY0_Carnamah
```
Extracting wheat yield data with no extra nitrogen added
```python
dfY0_n0_Carnamah = dfY0_Carnamah[dfY0_Carnamah['nitrogen'] == 0]
dfY0_n0_Carnamah
```
Showing wheat yields for one sowing date
```python
dfY0_n0_Carnamah[dfY0_n0_Carnamah['sowing_date'] == 91]
```

## Choosing sowing date that achieve the best long-term average yield
Using _boxplot_ to plot yield distributions for each sowing date across the current sowing window  
```python
fig, ax = plt.subplots(1,1)
dfY0_n0_Carnamah.boxplot(ax = ax, column='yield', by='sowing_date', rot=45, fontsize = 13, patch_artist = True, grid = False) 
ax.set_title('Wheat yield variability', fontsize=14)
ax.set_xlabel('Sowing date', fontsize=14)
ax.set_ylabel('Wheat yield (kg/ha)', fontsize=14)
fig.set_size_inches(25, 10)
```
![boxplot](https://user-images.githubusercontent.com/47757097/233788775-9555b985-a661-474a-8de1-5bc95c2fea65.JPG)

Creating a series of sowing days 
```python
sd = pd.date_range('2011-04-01', periods= 91, freq='D')
sd = pd.Series(sd, index = np.arange(91,182,1))
sd = sd.dt.strftime('%m-%d')                     # Keeping just days and months
```

Estimating average wheat yields for each sowing date at all sites
```python
dfYe_sites = pd.DataFrame({})
dfYe_sites["SowingDate"] = sd
# Iterate over the sites
OptSow = []                                                       # Optimal sowing dates for all sites
MaxY = []                                                         # Maximum yield at each site
for index, row in dfS.iterrows():
    dfY_site = dfY.loc[dfS.loc[index, "Weather Station"], :]      # Extract wheat yield dataframe at a site
    dfY0_site = dfY_site[dfY_site["post_head"] == '0']            # For current genotype
    dfY0_n0_site = dfY0_site[dfY0_site["nitrogen"] == 0]          # No added nitrogen
    mYs = []
    for i in np.arange(91,182,1):
        mY = dfY0_n0_site[dfY0_n0_site['sowing_date'] == i]['yield'].mean()/1000
        mYs.append(mY)
    # Convert a list object to a pandas series
    mYs = pd.Series(mYs, index = np.arange(91,182,1))
    OptSow.append(sd[mYs.idxmax()])
    MaxY.append(mYs.max())
    dfYe_sites[dfS.Sites[index]] = mYs
dfYe_sites
```
Plotting the sowing date achieving the best long-term average yield
```python
fig, axs = plt.subplots(4, 1)
fig.set_size_inches(25, 40)

# At Emerald (QLD Central)
axs[0].plot(sd, dfYe_sites["Emerald"], linewidth=2)
axs[0].plot(sd[dfYe_sites["Emerald"].idxmax()], dfYe_sites["Emerald"].max(), 'o', c = 'r', markersize=20)     # Marking the optimal sowing date, 
axs[0].tick_params(axis = 'x', labelrotation = 45, labelsize = 13)
axs[0].tick_params(axis = 'y', labelsize = 13)
axs[0].set_ylabel('Expected wheat yield (t/ha)', fontsize=14)
axs[0].set_xlabel('Sowing date', fontsize=13)
axs[0].set_title("Emerald (QLD Central)", fontsize=14)
print('The optimal sowing date at Emerald is:', sd[dfYe_sites["Emerald"].idxmax()])
print()

# At Dookie (NSW Vic Slopes)
axs[1].plot(sd, dfYe_sites["Dookie"], linewidth=2)
axs[1].plot(sd[dfYe_sites["Dookie"].idxmax()], dfYe_sites["Dookie"].max(), 'o', c = 'r', markersize=20)     # Marking the optimal sowing date, 
axs[1].tick_params(axis = 'x', labelrotation = 45, labelsize = 13)
axs[1].tick_params(axis = 'y', labelsize = 13)
axs[1].set_ylabel('Expected wheat yield (t/ha)', fontsize=14)
axs[1].set_xlabel('Sowing date', fontsize=13)
axs[1].set_title("Dookie (NSW Vic Slopes)", fontsize=14)
print('The optimal sowing date at Dookie is:', sd[dfYe_sites["Dookie"].idxmax()])
print()

# At Roseworthy (SA Midnorth-Lower Yorke Eyre)
axs[2].plot(sd, dfYe_sites["Roseworthy"], linewidth=2)
axs[2].plot(sd[dfYe_sites["Roseworthy"].idxmax()], dfYe_sites["Roseworthy"].max(), 'o', c = 'r', markersize=20)     # Marking the optimal sowing date, 
axs[2].tick_params(axis = 'x', labelrotation = 45, labelsize = 13)
axs[2].tick_params(axis = 'y', labelsize = 13)
axs[2].set_ylabel('Expected wheat yield (t/ha)', fontsize=14)
axs[2].set_xlabel('Sowing date', fontsize=13)
axs[2].set_title("Roseworthy (SA Midnorth-Lower Yorke Eyre)", fontsize=14)
print('The optimal sowing date at Roseworthy is:', sd[dfYe_sites["Roseworthy"].idxmax()])
print()

# At Carnamah (WA Northern)
axs[3].plot(sd, dfYe_sites["Carnamah"], linewidth=2)
axs[3].plot(sd[dfYe_sites["Carnamah"].idxmax()], dfYe_sites["Carnamah"].max(), 'o', c = 'r', markersize=20)     # Marking the optimal sowing date, 
axs[3].tick_params(axis = 'x', labelrotation = 45, labelsize = 13)
axs[3].tick_params(axis = 'y', labelsize = 13)
axs[3].set_ylabel('Expected wheat yield (t/ha)', fontsize=14)
axs[3].set_xlabel('Sowing date', fontsize=13)
axs[3].set_title("Carnamah (WA Northern)", fontsize=14)
#axs[0].set_xlim(sd[91], sd[181])
print('The optimal sowing date at Carnamah is:', sd[dfYe_sites["Carnamah"].idxmax()])
print()
```

## Interactive map
Adding the optimal sowing date and maximum yield at each site to the _GeoDataframe_
```python
OptSow = pd.Series(OptSow)
MaxY = pd.Series(MaxY)
dfG["OptimalSow"] = OptSow
dfG["MaxYield"] = MaxY
dfG
```  
Creating a map pin point to Australia
```python
import folium
my_map = folium.Map(
    location = [-30.98, 135.92],
    zoom_start = 4.5
)
```
Creating interactive markers for all studied sites
```python
for _, site in dfG.iterrows():
    folium.Marker(
        location=[site['Latitude'], site['Longitude']],
        popup=site['MaxYield'],
        tooltip=site['OptimalSow']
    ).add_to(my_map)

my_map
```
![sowingmap](https://user-images.githubusercontent.com/47757097/233790055-4700ccd6-35b1-48a9-8dd4-893fe47699cb.JPG)

Saving the map in html file to put in the web
```python
my_map.save('planting_map.html')
```

# Notebook 2: Sowing by seasonal climate forecast 
* **Compatibility:** We use _matplotlib.pyplot.subplots_ with cartopy projection for mapping. The attribute _.set_extent_ doesn't work here so we use the attributes _.set_xlim_ and _.set_ylim_ instead. The conventional series indexing i.e. _series[i:j]_ might not work properly here and in future versions of pandas or numpy, we thus use _series.iloc[i:j]_ instead.
* **Products used:** GRDC + CSIRO + UniSQ + UQ's calibrated wheat yield simulation database with frost and heat impacts ([An-Vo _et al._ 2018, Ecological Economics](https://www.sciencedirect.com/science/article/pii/S0921800916314203)). We also used the ENSO phases forecasting system including uncertainty parameterisation developed in [An-Vo _et al._ (2019), European Journal of Agronomy](https://www.sciencedirect.com/science/article/pii/S1161030118301990).  

## Background
While farmers' sowing opportunities of winter wheat depend on rainfall at sowing period, soil moisture and local conditions, crop development after sowing also depends on the un-foreseen seasonal climate condition. There is thus a potential benefit of using skilful seasonal climate forecasting for supporting sowing decision across the Australian wheatbelt. However, seasonal climate forecasts are always imperfect involving associated uncertainty, posing challenges for communication, use, and uptake on farm. Parameterisation schemes were developed in [An-Vo _et al._ (2019)](https://www.sciencedirect.com/science/article/pii/S1161030118301990) and [An-Vo _et al._ (2021)](https://www.sciencedirect.com/science/article/pii/S2405880721000224), allowing accounting forecast uncertainty in forecast use model development and thus the use of imperfect forecasts in decision making. For example, parameterisation for the seasonal forecasting systems of seasonal precipitation tercile is given in Table 1.

Table 1: Parameterisation of forecast systems with predictors and outcomes of seasonal precipitation terciles in terms of forecast quality $q_1$, $q_2$ and $q_3$
|Forecast\Outcome  | Wet  | Normal  | Dry  |
|----   |-----   |----    |----- |           
|Wet    | $q_1$  | $1-q_1 \over 2$ | $1-q_1 \over 2$ |   
|Normal | $1-q_2 \over 2$    | $q_2$  | $1-q_2 \over 2$|
|Dry    | $1-q_3 \over 2$    | $1-q_3 \over 2$  | $q_3$ |      

Agricultural researchers might want to know the sowing date of winter wheat that achieves the best profit (gross margin) if the coming seasonal conditions are wet, normal or dry. We are developing an application (Figure 2) supporting this.

![SowForcast](https://user-images.githubusercontent.com/47757097/233876859-c72c4ad6-e382-49a8-9b7f-af9955de6e28.JPG)
**Figure 2**: Conceptual diagram for sowing using seasonal climate forecasts.

## Description
We are going to work with a wheat yield simulation database generated by Ag Model (APSIM Wheat) simulation for 59 sites across the wheatbelt (please see **products used**). At each site, you can visualise expected wheat yield in wet, normal or dry seasonal climate conditions based on wheat yield distribution (57 years from 1957 to 2013) for each sowing date and across the current sowing window. Using the provided prices and costs data for each site, you can estimate and visualise the gross margin distribution at each sowing date and across the sowing window for different seasonal climate conditions. You can then determine the best sowing date that can give the best long-term average profit for the site in different climate conditions. You can then identify the best sowing data being conditioned on the imperfect seasonal climate forecasts.

We can learn:
* How to use API to access a data source (e.g. SILO) by its _url_.
* How to use masks to identify different climatic conditions.
* How to use bracket loop for grouping a list of text objects in _yticklabels_.

## Getting started
Loading modules and packages
```python
import geopandas as gpd
import matplotlib
import matplotlib.pyplot as plt
import pandas as pd
import cartopy.crs as ccrs
import cartopy.feature as cfeature
from cartopy.feature import ShapelyFeature
from cartopy.io.shapereader import Reader
import numpy as np
import netCDF4
from netCDF4 import num2date, date2num, date2index  # To deal with time variables
from scipy import signal
import math
from mpl_toolkits.basemap import Basemap
from mpl_toolkits.axes_grid1 import make_axes_locatable
import mapclassify as mc
from datetime import datetime
import urllib.request                               # To work with SILO url
import urllib.parse                                 # To work with SILO url
import io                                           # To instantiate the file-like object of data in byte type with API access     
```

## Formulating the application
Loading the required data other than wheat yield data: 

Loading the sites' information
```python
stations = r'stations.csv'                                                # Data regarding information for studied sites
dfS = pd.read_csv(stations, sep = r'\s*,\s*', engine = 'python') 
```
Using _geopandas_ to convert _long_ and _lat_ to points
```python
dfG = gpd.GeoDataFrame(dfS, geometry = gpd.points_from_xy(
dfS.Longitude, dfS.Latitude))
```
Loading shapfile for Australian states
```python
states_path = 'STE_2021_AUST_GDA2020.shp'                                 # Shapefile for Australia states
state_feature = ShapelyFeature(Reader(states_path).geometries(),          # Get the state features for later mapping
                               crs=ccrs.PlateCarree(), 
                               edgecolor = 'black')
shapefile = gpd.read_file(states_path)
```
Mapping the studied sites
```python
fig, ax = plt.subplots(1,1, subplot_kw=dict(projection=ccrs.PlateCarree()))
#ax.set_extent([112.5, 154, -37, -22])    # The attribute ".set_exent" does not work here
ax.set_xlim([112.5, 154])
ax.set_ylim([-39, -22])
ax.coastlines(color='black', linewidth=1, resolution='50m')
ax.set_title('Studied sites across the Australian wheatbelt')
ax.set_axis_off()
ax.add_feature(state_feature, 
                     facecolor="floralwhite", 
                     zorder=1)
dfG.plot(ax = ax, color = 'b', markersize=80, zorder=2)
fig.set_size_inches(12,8)
```
## Wheat yield database
Loading the simulated wheat yield database with frost and heat impacts
```python
dfY = pd.read_csv(local_filename_crop_modelling_data, compression='gzip', index_col = 'sites')
dfY
```
## Working with data at a site
```python
# Extract wheat yield data for a site  
dfY_Dubbo = dfY.loc[dfS.loc[7, "Weather Station"], :]          # At Dubbo
# Extract wheat yield data for current genotype at the site
dfY0_Dubbo = dfY_Dubbo[dfY_Dubbo['post_head'] == '0']
# Extract wheat yield data with no extra nitrogen added
dfY0_n0_Dubbo = dfY0_Dubbo[dfY0_Dubbo['nitrogen'] == 0]
dfY0_n0_Dubbo.head(91)
```
Setting years as the row index
```python
dfY_Site = dfY0_n0_Dubbo.set_index('Year')
dfY_Site.head(92)
```
Constructing a dataframe of yields and current nitrogen across the sowing window for all simulated years
```python
dfYield = pd.DataFrame({})
dfN = pd.DataFrame({})
for i in np.arange(1957, 2014, 1):
    dfYield[i] = dfY_Site.loc[i, 'yield'].array                                                             # Yields
    dfN[i] = (dfY_Site.loc[i, 'nsowing'] + dfY_Site.loc[i, 'n30'] + dfY_Site.loc[i, 'n37']).array           # Nitrogen
dfYield    
```
Using API for SILO station data to get historical climate data for the studied site
```python
api_url = 'https://www.longpaddock.qld.gov.au/cgi-bin/silo'
params = {
    'format': 'csv',
    'station': '65012',
    'start': '19570101',
    'finish': '20131231',
    'username': 'your valid email',
    'comment': 'R'
}    
url = api_url + '/PatchedPointDataset.php?' + urllib.parse.urlencode(params)
with urllib.request.urlopen(url) as remote:
    data = remote.read()
datafile = io.StringIO(data.decode())       # Instantiate the file-like object
dfC = pd.read_csv(datafile)
dfC
```
Creating a dataframe for daily rainfall at the site indexing by years
```python
Year = [datetime.strptime(dfC['YYYY-MM-DD'][i],'%Y-%m-%d').year for i, _ in dfC.iterrows()]      # Create a list for years
dfR = pd.DataFrame({})
dfR['Year'] = Year
dfR['Rain'] = dfC.daily_rain
dfR = dfR.set_index('Year')
dfR
```
Constructing a seasonal rainfall dataframe based on each sowing date from 1957 to 2013
```python
SR = pd.DataFrame({})
for i in np.arange(1957, 2014, 1):
    Rain = dfR.loc[i,:]
    seasonal_Rain = []
    for j in np.arange(90, 181, 1):
        seasonal_R = Rain.iloc[j:j+150,0].sum()                           # Seasonal rainfall estimated from the sowing date to 150 days after sowing
        seasonal_Rain.append(seasonal_R)
    SR[i] = seasonal_Rain
SR
```
Constructing expected yields and gross margins in all years and in the three climatic conditions across the sowing window
```python
Ys = []        # Yields in all years
LYs = []       # Yields in dry years
NYs = []       # Yields in normal years
UYs = []       # Yields in wet years
#
GMs = []       # Gross margin in all years
GM_LYs = []    # Gross margin in dry years
GM_NYs = []    # Gross margin in normal years
GM_UYs = []    # Gross margin in wet years
for i, _ in SR.iterrows():
    Y = dfYield.loc[i,:].mean()
    GM = (dfYield.loc[i,:]*0.001*238-216.4 - dfN.loc[i,:]*564/460).mean()                        # For gross margin estimation, please refer to An-Vo et al. (2018)
    #
    LQ = np.quantile(SR.loc[i,:].array, 1/3)          # Bottom tercile
    UQ = np.quantile(SR.loc[i,:].array, 2/3)          # Top tercile
    #
    mask_L = SR.loc[i,:].lt(LQ)                       # Mask for low yields
    mask_U = SR.loc[i,:].gt(UQ)                       # Mask for high yields
    mask_N = SR.loc[i,:].ge(LQ) & SR.loc[i,:].le(UQ)  # Mask for normal yields
    #
    LY = dfYield.loc[i, mask_L].mean()                # Expected yield in dry years
    UY = dfYield.loc[i, mask_U].mean()                # Expected yield in wet years
    NY = dfYield.loc[i, mask_N].mean()                # Expected yield in normal years
    #
    GM_LY = (dfYield.loc[i, mask_L]*0.001*238-216.4 - dfN.loc[i, mask_L]*564/460).mean()
    GM_UY = (dfYield.loc[i, mask_U]*0.001*238-216.4 - dfN.loc[i, mask_U]*564/460).mean()
    GM_NY = (dfYield.loc[i, mask_N]*0.001*238-216.4 - dfN.loc[i, mask_N]*564/460).mean()
    #
    Ys.append(Y)
    LYs.append(LY)
    NYs.append(NY)
    UYs.append(UY)
    #
    GMs.append(GM)
    GM_LYs.append(GM_LY)
    GM_NYs.append(GM_NY)
    GM_UYs.append(GM_UY)
#
Ys = pd.Series(Ys)
LYs = pd.Series(LYs)
NYs = pd.Series(NYs)
UYs = pd.Series(UYs)
#
GMs = pd.Series(GMs)
GM_LYs = pd.Series(GM_LYs)
GM_NYs = pd.Series(GM_NYs)
GM_UYs = pd.Series(GM_UYs)
GMs
```
Creating a series of sowing days for visualisation
```python
sd = pd.date_range('2011-04-01', periods= 91, freq='D')
sd = pd.Series(sd, index = np.arange(91,182,1))
sd = sd.dt.strftime('%m-%d') 
sd.head(30)
```
Visualisation of the optimal sowing date based on crop yield
```python
fig, axs = plt.subplots(2,1)
fig.set_size_inches(8, 10)
# All years
axs[0].plot(sd, Ys, c = 'b', linewidth=1.5)
axs[0].plot(sd.iloc[Ys.idxmax()], Ys.max(), 'o', c = 'b', markersize=10)     # Marking the optimal sowing date, 
axs[0].legend(['Expected yield in all years', 'Max yield in all years'], fontsize=11)
axs[0].set_title("Dubbo (NSW NE/QLD SE)", fontsize=11)
axs[0].set_ylim(0, 4000)
axs[0].set_xlim(sd.loc[91], sd.loc[181])
axs[0].set_xticks(sd.loc[np.arange(91, 182, 5)])
axs[0].tick_params(axis = 'x', labelrotation = 45, labelsize = 10)
axs[0].tick_params(axis = 'y', labelsize = 10)
axs[0].set_ylabel('Expected wheat yield (kg/ha)', fontsize=11)
# Dry years
axs[1].plot(sd, LYs, c = 'r', linewidth=1.5)
axs[1].plot(sd.iloc[LYs.idxmax()], LYs.max(), 'o', c = 'r', markersize=10)     # Marking the optimal sowing date, 
# Normal years
axs[1].plot(sd, NYs, c = 'tab:blue', linewidth=1.5)
axs[1].plot(sd.iloc[NYs.idxmax()], NYs.max(), 'o', c = 'tab:blue', markersize=10)     # Marking the optimal sowing date, 
# Wet years
axs[1].plot(sd, UYs, c = 'g', linewidth=1.5)
axs[1].plot(sd.iloc[UYs.idxmax()], UYs.max(), 'o', c = 'g', markersize=10)     # Marking the optimal sowing date, 
axs[1].legend(['Expected yield in dry years', 'Max yield in dry years',
           'Expected yield in normal years', 'Max yield in normal years',
           'Expected yield in wet years', 'Max yield in wet years'], fontsize=11)
axs[1].tick_params(axis = 'x', labelrotation = 45, labelsize = 10)
axs[1].tick_params(axis = 'y', labelsize = 10)
axs[1].set_ylabel('Expected wheat yield (kg/ha)', fontsize=11)
axs[1].set_ylim(0, 4000)
axs[1].set_xlim(sd.loc[91], sd.loc[181])
axs[1].set_xticks(sd.loc[np.arange(91, 182, 5)])
axs[1].set_xlabel('Sowing date', fontsize=11)
fig.subplots_adjust(hspace=0.2)
#fig.savefig('OptSow_Dubbo_Yield.tiff')
#print('The optimal sowing date at Dubbo in all years is:', sd.iloc[Ys.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in dry years is:', sd.iloc[LYs.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in normal years is:', sd.iloc[NYs.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in wet years is:', sd.iloc[UYs.idxmax()])
#print()
```
![ExpectedYield](https://user-images.githubusercontent.com/47757097/233919368-471c5000-a1d9-4c44-adbb-0b92e3f21213.JPG)

Visualisation of the optimal sowing date based on gross margin
```python
fig, axs = plt.subplots(2,1)
fig.set_size_inches(8, 10)
# All years
axs[0].plot(sd, GMs, c = 'b', linewidth=1.5)
axs[0].plot(sd.iloc[GMs.idxmax()], GMs.max(), 'o', c = 'b', markersize=10)     # Marking the optimal sowing date, 
axs[0].legend(['Expected gross margin in all years', 'Max gross margin in all years'], fontsize=11)
axs[0].set_title("Dubbo (NSW NE/QLD SE)", fontsize=11)
axs[0].set_ylim(-300, 650)
axs[0].set_xlim(sd.loc[91], sd.loc[181])
axs[0].set_xticks(sd.loc[np.arange(91, 182, 5)])
axs[0].tick_params(axis = 'x', labelrotation = 45, labelsize = 10)
axs[0].tick_params(axis = 'y', labelsize = 10)
axs[0].set_ylabel('Expected gross margin (AUD/ha)', fontsize=11)
# Dry years
axs[1].plot(sd, GM_LYs, c = 'r', linewidth=1.5)
axs[1].plot(sd.iloc[GM_LYs.idxmax()], GM_LYs.max(), 'o', c = 'r', markersize=10)     # Marking the optimal sowing date, 
# Normal years
axs[1].plot(sd, GM_NYs, c = 'tab:blue', linewidth=1.5)
axs[1].plot(sd.iloc[GM_NYs.idxmax()], GM_NYs.max(), 'o', c = 'tab:blue', markersize=10)     # Marking the optimal sowing date, 
# Wet years
axs[1].plot(sd, GM_UYs, c = 'g', linewidth=1.5)
axs[1].plot(sd.iloc[GM_UYs.idxmax()], GM_UYs.max(), 'o', c = 'g', markersize=10)     # Marking the optimal sowing date, 
axs[1].legend(['Expected gross margin in dry years', 'Max gross margin in dry years',
           'Expected gross margin in normal years', 'Max gross margin in normal years',
           'Expected gross margin in wet years', 'Max gross margin in wet years'], fontsize=11)
axs[1].tick_params(axis = 'x', labelrotation = 45, labelsize = 10)
axs[1].tick_params(axis = 'y', labelsize = 10)
axs[1].set_ylabel('Expected gross margin (AUD/ha)', fontsize=11)
axs[1].set_ylim(-300, 650)
axs[1].set_xlim(sd.loc[91], sd.loc[181])
axs[1].set_xticks(sd.loc[np.arange(91, 182, 5)])
axs[1].set_xlabel('Sowing date', fontsize=11)
fig.subplots_adjust(hspace=0.2)
#fig.savefig('OptSow_Dubbo_GM.tiff')
#print('The optimal sowing date at Dubbo in all years is:', sd.iloc[GMs.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in dry years is:', sd.iloc[GM_LYs.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in normal years is:', sd.iloc[GM_NYs.idxmax()])
#print()
#print('The optimal sowing date at Dubbo in wet years is:', sd.iloc[GM_UYs.idxmax()])
#print()
```
## Sowing with seasonal climate forecasts
Quantifying the economic values of seasonal climate forecasting (of seasonal precipitation terciles) at the site
```python
Vf_W = []                         # Value of the wet forecast
Vf_N = []                         # Value of the normal forecast
Vf_D = []                         # Value of the dry forecast
#
OptSow_W = []                     # Optimal sowing date with a wet forecast
OptSow_N = []                     # Optimal sowing date with a normal forecast
OptSow_D = []                     # Optimal sowing date with a dry forecast
for q in np.arange(1/3, 1, 0.01):
    # Wet forecast
    GMfw = q*GM_UYs + (1-q)*GM_NYs/2 + (1-q)*GM_LYs/2        # Expected gross margin with the wet forecast 
    Vfw = GMfw.max() - GMfw.iloc[GMs.idxmax()]
    Vf_W.append(Vfw)
    #OptSow_W.append(sd.iloc[GMfw.idxmax()])                 # We cannot use this because later plot won't understand order in the date strings
    OptSow_W.append(GMfw.idxmax()+91)
    # Normal forecast
    GMfn = (1-q)*GM_UYs/2 + q*GM_NYs + (1-q)*GM_LYs/2        # Expected gross margin with the normal forecast 
    Vfn = GMfn.max() - GMfn.iloc[GMs.idxmax()]
    Vf_N.append(Vfn)
    #OptSow_N.append(sd.iloc[GMfn.idxmax()])
    OptSow_N.append(GMfn.idxmax()+91)
    # Dry forecast
    GMfd = (1-q)*GM_UYs/2 + (1-q)*GM_NYs/2 + q*GM_LYs        # Expected gross margin with the dry forecast 
    Vfd = GMfd.max() - GMfd.iloc[GMs.idxmax()]
    Vf_D.append(Vfd)
    #OptSow_D.append(sd.iloc[GMfd.idxmax()])
    OptSow_D.append(GMfd.idxmax()+91)
```
Visualisation of optimal sowing date using seasonal forecast and forecast values
```python
# Plotting forecast values
fig, axs = plt.subplots(2,1)
fig.set_size_inches(8, 10)
q = np.arange(1/3, 1, 0.01)
axs[0].plot(q, Vf_W, c = 'g', linewidth=1.5)            # Wet years
axs[0].plot(q, Vf_N, c = 'k', linewidth=1.5)            # Normal years
axs[0].plot(q, Vf_D, c = 'r', linewidth=1.5)            # Dry years
axs[0].set_title("Dubbo (NSW NE/QLD SE)", fontsize=11)
axs[0].legend(['Wet forecast', 'Normal forecast', 'Dry forecast'], fontsize=11)
axs[0].tick_params(axis = 'x', labelrotation = 45, labelsize = 11)
axs[0].tick_params(axis = 'y', labelsize = 11)
axs[0].set_ylabel('Forecast value (AUD/ha)', fontsize=11)
axs[0].set_xlabel('Forecast quality', fontsize=11)
axs[0].grid(True)
#
# Plotting optimal sowing date
axs[1].plot(q, OptSow_W, '--o', c = 'g', linewidth=1.5)                  # Wet years
#axs[1].plot(q, OptSow_N, '--o', c = 'tab:blue', linewidth=2)            # Normal years
axs[1].plot(q, OptSow_N, '--o', c = 'k', linewidth=1.5)                  # Normal years
axs[1].plot(q, OptSow_D, '--o', c = 'r', linewidth=1.5)                  # Dry years
axs[1].set_yticks(np.arange(130, 161, 5))
axs[1].set_yticklabels(sd.loc[np.arange(130, 161, 5)])
axs[1].tick_params(axis = 'x', labelrotation = 45, labelsize = 11)
axs[1].tick_params(axis = 'y', labelsize = 11)
axs[1].set_ylabel('Optimal sowing date', fontsize=11)
axs[1].set_xlabel('Forecast quality', fontsize=11)
axs[1].grid(True)
#fig.savefig('ForecastValues.tiff')
```
![ForecastValues](https://user-images.githubusercontent.com/47757097/233922552-018bacce-0e94-4f62-b5ad-2233151d1b0b.JPG)

# Notebook 3: Irrigation scheduling
* **Compatibility:** Sugarcane simulation database for a range of irrigation schedules were generated with APSIM 7.10 r4158  
* **Products used:** UniSQ CACS' calibrated sugarcane yield simulation database ([An-Vo _et al._ 2019, European Journal of Agronomy](https://www.sciencedirect.com/science/article/pii/S1161030118301990))

## Background
Sugarcane growing is an important farming business in Queensland contributing to the majority of sugar production in Australia. Cane crop is a perennial crop with a cropping cycle being 5 to 6 years. Each crop cycle includes one plant crop and 2-4 ratoon crops. Irrigation is required to guarantee economic viability of sugarcane farming in Queensland given the climate variability and change. Here we demonstrate how to use crop modelling and economic analysis to optimise irrigation schedules in plant and ratoon crops, achieving the best profit (Figure 3).   

![OptSchedule](https://user-images.githubusercontent.com/47757097/233924887-b6d9d078-c647-4742-b7fb-73e7f60348b7.JPG)

Figure 3. Conceptualisation of the sugarcane irrigation scheduling

## Description
This notebook presents the workflow to analyse the sugarcane yield simulation database generated by APSIM-Sugar. Expected yield and gross margin in each irrigation schedule is estimated and the optimal schedule is recommended for a plant crop or a ratoon crop. 

## Getting started
```python
import matplotlib
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np
from datetime import datetime
import urllib.request                               # To work with SILO url
import urllib.parse                                 # To work with SILO url
import io                                           # To instantiate the file-like object of data in byte type with API access
```
## Sugarcane irrigation data
Loading simulation data for each irrigation schedule (amount)
```python
I5mm = r'Sugar5mm_n1.csv'
dfI5 = pd.read_csv(I5mm)
dfI5
```
Climate data at the site
```python
api_url = 'https://www.longpaddock.qld.gov.au/cgi-bin/silo'
params = {
    'format': 'csv',
    'station': '033002',
    'start': '18890101',
    'finish': '20141231',
    'username': 'valid email address',
    'comment': 'R'
}    
url = api_url + '/PatchedPointDataset.php?' + urllib.parse.urlencode(params)
with urllib.request.urlopen(url) as remote:
    data = remote.read()
datafile = io.StringIO(data.decode())       # Instantiate the file-like object
dfC = pd.read_csv(datafile)
dfC
```
Creating a new dataframe combining the climate data and sugarcane simulation data and set years as the dataframe index
```python
Year = [datetime.strptime(dfI5['Date'][i],'%d/%m/%Y').year for i, _ in dfI5.iterrows()]      # Create a list for years
dfI = pd.DataFrame({})
dfI['Year'] = Year
dfI['Rain'] = dfC.daily_rain
dfI['Irrigation'] = dfI5.irrigation
dfI['Fertiliser'] = dfI5.fertiliser
dfI['CCS'] = dfI5.ccs
dfI['Canefw'] = dfI5.canefw
dfI = dfI.set_index('Year')
dfI
```
Defining a function converting a number to a string in a specific format
```python
def num2str(a):
    b = a - int(a)
    if b > 0:
        return str(int(a))+'_'+str(int(b*10))
    else:
        return str(a)
```

```python
# Initiate the dataframes
dfRaPs = pd.DataFrame({})                                          # Dataframe for total rainfall of plant crops in all irrigation schedules
dfRaR1s = pd.DataFrame({})                                         # Dataframe for total rainfall of ratoon 1 crops in all irrigation schedules
dfRaR2s = pd.DataFrame({})                                         # Dataframe for total rainfall of ratoon 2 crops in all irrigation schedules
dfRaR3s = pd.DataFrame({})                                         # Dataframe for total rainfall of ratoon 3 crops in all irrigation schedules
dfRaR4s = pd.DataFrame({})                                         # Dataframe for total rainfall of ratoon 4 crops in all irrigation schedules
#
dfNPs = pd.DataFrame({})                                           # Dataframe for total fertiliser of plant crops in all irrigation schedules
dfNR1s = pd.DataFrame({})                                          # Dataframe for total fertiliser of ratoon 1 crops in all irrigation schedules
dfNR2s = pd.DataFrame({})                                          # Dataframe for total fertiliser of ratoon 2 crops in all irrigation schedules
dfNR3s = pd.DataFrame({})                                          # Dataframe for total fertiliser of ratoon 3 crops in all irrigation schedules
dfNR4s = pd.DataFrame({})                                          # Dataframe for total fertiliser of ratoon 4 crops in all irrigation schedules
#
dfIrPs = pd.DataFrame({})                                          # Dataframe for total irrigation of plant crops in all irrigation schedules
dfIrR1s = pd.DataFrame({})                                         # Dataframe for total irrigation of ratoon 1 crops in all irrigation schedules
dfIrR2s = pd.DataFrame({})                                         # Dataframe for total irrigation of ratoon 2 crops in all irrigation schedules
dfIrR3s = pd.DataFrame({})                                         # Dataframe for total irrigation of ratoon 3 crops in all irrigation schedules
dfIrR4s = pd.DataFrame({})                                         # Dataframe for total irrigation of ratoon 4 crops in all irrigation schedules
#
dfFCPs = pd.DataFrame({})                                          # Dataframe for total fresh cane yield of plant crops in all irrigation schedules
dfFCR1s = pd.DataFrame({})                                         # Dataframe for total fresh cane yield of ratoon 1 crops in all irrigation schedules
dfFCR2s = pd.DataFrame({})                                         # Dataframe for total fresh cane yield of ratoon 2 crops in all irrigation schedules
dfFCR3s = pd.DataFrame({})                                         # Dataframe for total fresh cane yield of ratoon 3 crops in all irrigation schedules
dfFCR4s = pd.DataFrame({})                                         # Dataframe for total fresh cane yield of ratoon 4 crops in all irrigation schedules
#
dfCPs = pd.DataFrame({})                                           # Dataframe for CCS at harvest of plant crops in all irrigation schedules
dfCR1s = pd.DataFrame({})                                          # Dataframe for CCS at harvest of ratoon 1 crops in all irrigation schedules
dfCR2s = pd.DataFrame({})                                          # Dataframe for CCS at harvest of ratoon 2 crops in all irrigation schedules
dfCR3s = pd.DataFrame({})                                          # Dataframe for CCS at harvest of ratoon 3 crops in all irrigation schedules
dfCR4s = pd.DataFrame({})                                          # Dataframe for CCS at harvest of ratoon 4 crops in all irrigation schedules
# Looping among all irrigation schedules (amounts)
for a in [5, 10, 12.5, 15, 17.5, 20, 22.5, 25, 27.5, 30, 32.5, 35, 37.5, 40, 42.5, 45, 47.5, 50, 55, 60, 65, 70, 75, 80]: 
    Ia = r'Sugar'+num2str(a)+'mm_n1.csv'                                                         # Forming the filename
    dfIa = pd.read_csv(Ia)
    # Create a new dataframe combining the climate data and sugarcane simulation data and set the years as the dataframe index 
    Year = [datetime.strptime(dfIa['Date'][i],'%d/%m/%Y').year for i, _ in dfIa.iterrows()]      # Create a list for years
    dfI = pd.DataFrame({})
    dfI['Year'] = Year
    dfI['Rain'] = dfC.daily_rain
    dfI['Irrigation'] = dfIa.irrigation
    dfI['Fertiliser'] = dfIa.fertiliser
    dfI['CCS'] = dfIa.ccs
    dfI['Canefw'] = dfIa.canefw
    dfI = dfI.set_index('Year')
    #
    RaPs = []; RaR1s = []; RaR2s = []; RaR3s = []; RaR4s = []                           # Total rainfall lists in plant crop and the 4 ratoons                          
    NPs = []; NR1s = []; NR2s = []; NR3s = []; NR4s = []                                # Total fertiliser lists in plant crop and the 4 ratoons
    IrPs = []; IrR1s = []; IrR2s = []; IrR3s = []; IrR4s = [];                          # Total irrigation water lists in plant crop and the 4 ratoons
    fCPs = []; fCR1s = []; fCR2s = []; fCR3s = []; fCR4s = [];                          # Fresh cane yields (t/ha)
    CPs = []; CR1s = []; CR2s = []; CR3s = []; CR4s = [];                               # CCS (%) 
    for i in np.arange(1, 22, 1):                                                           # From 1889 to 2014 there are 21 cycles of 6 years
        # Plant crop
        Plant_Year = 1889 + (i-1)*6
        ndays = len(dfI.loc[Plant_Year, :])                                                 # Number of days in a plant crop year
        if ndays > 365:                                                                     # A bissextile year
            P_Start = 120
        else:
            P_Start = 119
        RaP = dfI.loc[Plant_Year:Plant_Year + 1, 'Rain'].iloc[P_Start:P_Start + 450].sum()             # Total rainfall for 450 days of the plant crop
        NP = dfI.loc[Plant_Year:Plant_Year + 1, 'Fertiliser'].iloc[P_Start:P_Start + 450].sum()        # Total fertiliser for 450 days of the plant crop
        IrP = dfI.loc[Plant_Year:Plant_Year + 1, 'Irrigation'].iloc[P_Start:P_Start + 450].sum()       # Total irrigation water for 450 days of the plant crop
        fCP = dfI.loc[Plant_Year:Plant_Year + 1, 'Canefw'].iloc[P_Start + 449]                         # Fresh cane yield at harvest
        CP = dfI.loc[Plant_Year:Plant_Year + 1, 'CCS'].iloc[P_Start + 449]                             # CCS at harvest
        #
        RaPs.append(RaP)
        NPs.append(NP)
        IrPs.append(IrP)
        fCPs.append(fCP)
        CPs.append(CP)
        #
        # Ratoon 1
        R1_Start = P_Start + 450 - ndays
        RaR1 = dfI.loc[Plant_Year + 1:Plant_Year + 2, 'Rain'].iloc[R1_Start:R1_Start+390].sum()        # Total rainfall for 390 days of the ratoon 1 crop
        NR1 = dfI.loc[Plant_Year + 1:Plant_Year + 2, 'Fertiliser'].iloc[R1_Start:R1_Start+390].sum()   # Total fertiliser for 390 days of the ratoon 1 crop
        IrR1 = dfI.loc[Plant_Year + 1:Plant_Year + 2, 'Irrigation'].iloc[R1_Start:R1_Start+390].sum()  # Total irrigation water for 390 days of the ratoon 1 crop
        fCR1 = dfI.loc[Plant_Year + 1:Plant_Year + 2, 'Canefw'].iloc[R1_Start+389]                     # Fresh cane yield at harvest
        CR1 = dfI.loc[Plant_Year + 1:Plant_Year + 2, 'CCS'].iloc[R1_Start+389]                         # CCS at harvest
        #
        RaR1s.append(RaR1)
        NR1s.append(NR1)
        IrR1s.append(IrR1)
        fCR1s.append(fCR1)
        CR1s.append(CR1)
        #
        # Ratoon 2
        R2_Start  = R1_Start + 390 - len(dfI.loc[Plant_Year + 1, :]) 
        RaR2 = dfI.loc[Plant_Year + 2:Plant_Year + 3, 'Rain'].iloc[R2_Start:R2_Start+390].sum()        # Total rainfall for 390 days of the ratoon 2 crop
        NR2 = dfI.loc[Plant_Year + 2:Plant_Year + 3, 'Fertiliser'].iloc[R2_Start:R2_Start+390].sum()   # Total fertiliser for 390 days of the ratoon 2 crop
        IrR2 = dfI.loc[Plant_Year + 2:Plant_Year + 3, 'Irrigation'].iloc[R2_Start:R2_Start+390].sum()  # Total irrigation water for 390 days of the ratoon 2 crop
        fCR2 = dfI.loc[Plant_Year + 2:Plant_Year + 3, 'Canefw'].iloc[R2_Start+389]                     # Fresh cane yield at harvest
        CR2 = dfI.loc[Plant_Year + 2:Plant_Year + 3, 'CCS'].iloc[R2_Start+389]                         # CCS at harvest
        #
        RaR2s.append(RaR2)
        NR2s.append(NR2)
        IrR2s.append(IrR2)
        fCR2s.append(fCR2)
        CR2s.append(CR2)
        #
        # Ratoon 3
        R3_Start  = R2_Start + 390 - len(dfI.loc[Plant_Year + 2, :]) 
        RaR3 = dfI.loc[Plant_Year + 3:Plant_Year + 4, 'Rain'].iloc[R3_Start:R3_Start+390].sum()        # Total rainfall for 390 days of the ratoon 3 crop
        NR3 = dfI.loc[Plant_Year + 3:Plant_Year + 4, 'Fertiliser'].iloc[R3_Start:R3_Start+390].sum()   # Total fertiliser for 390 days of the ratoon 3 crop
        IrR3 = dfI.loc[Plant_Year + 3:Plant_Year + 4, 'Irrigation'].iloc[R3_Start:R3_Start+390].sum()  # Total irrigation water for 390 days of the ratoon 3 crop
        fCR3 = dfI.loc[Plant_Year + 3:Plant_Year + 4, 'Canefw'].iloc[R3_Start+389]                     # Fresh cane yield at harvest
        CR3 = dfI.loc[Plant_Year + 3:Plant_Year + 4, 'CCS'].iloc[R3_Start+389]                         # CCS at harvest
        #
        RaR3s.append(RaR3)
        NR3s.append(NR3)
        IrR3s.append(IrR3)
        fCR3s.append(fCR3)
        CR3s.append(CR3)
        #
        # Ratoon 4
        R4_Start  = R3_Start + 390 - len(dfI.loc[Plant_Year + 3, :]) 
        RaR4 = dfI.loc[Plant_Year + 4:Plant_Year + 5, 'Rain'].iloc[R4_Start:R4_Start+390].sum()        # Total rainfall for 390 days of the ratoon 4 crop
        NR4 = dfI.loc[Plant_Year + 4:Plant_Year + 5, 'Fertiliser'].iloc[R4_Start:R4_Start+390].sum()   # Total fertiliser for 390 days of the ratoon 4 crop
        IrR4 = dfI.loc[Plant_Year + 4:Plant_Year + 5, 'Irrigation'].iloc[R4_Start:R4_Start+390].sum()  # Total irrigation water for 390 days of the ratoon 4 crop
        fCR4 = dfI.loc[Plant_Year + 4:Plant_Year + 5, 'Canefw'].iloc[R4_Start+389]                     # Fresh cane yield at harvest
        CR4 = dfI.loc[Plant_Year + 4:Plant_Year + 5, 'CCS'].iloc[R4_Start+389]                         # CCS at harvest
        #
        RaR4s.append(RaR4)
        NR4s.append(NR4)
        IrR4s.append(IrR4)
        fCR4s.append(fCR4)
        CR4s.append(CR4)
    # Rainfall
    dfRaPs[num2str(a)+'mm'] = RaPs
    dfRaR1s[num2str(a)+'mm'] = RaR1s
    dfRaR2s[num2str(a)+'mm'] = RaR2s
    dfRaR3s[num2str(a)+'mm'] = RaR3s
    dfRaR4s[num2str(a)+'mm'] = RaR4s
    # Fertiliser
    dfNPs[num2str(a)+'mm'] = NPs
    dfNR1s[num2str(a)+'mm'] = NR1s
    dfNR2s[num2str(a)+'mm'] = NR2s
    dfNR3s[num2str(a)+'mm'] = NR3s
    dfNR4s[num2str(a)+'mm'] = NR4s
    # Irrigation water
    dfIrPs[num2str(a)+'mm'] = IrPs
    dfIrR1s[num2str(a)+'mm'] = IrR1s
    dfIrR2s[num2str(a)+'mm'] = IrR2s
    dfIrR3s[num2str(a)+'mm'] = IrR3s
    dfIrR4s[num2str(a)+'mm'] = IrR4s
    # Fresh cane yield
    dfFCPs[num2str(a)+'mm'] = fCPs
    dfFCR1s[num2str(a)+'mm'] = fCR1s
    dfFCR2s[num2str(a)+'mm'] = fCR2s
    dfFCR3s[num2str(a)+'mm'] = fCR3s
    dfFCR4s[num2str(a)+'mm'] = fCR4s
    # CCS
    dfCPs[num2str(a)+'mm'] = CPs
    dfCR1s[num2str(a)+'mm'] = CR1s
    dfCR2s[num2str(a)+'mm'] = CR2s
    dfCR3s[num2str(a)+'mm'] = CR3s
    dfCR4s[num2str(a)+'mm'] = CR4s
```
## Fresh cane yield analysis
Using boxplots to visualise fresh cane yields according to irrigation schedules
```python
fig, ax = plt.subplots(5,1)
fig.set_size_inches(7, 28)
# Plant crop
dfFCPs.boxplot(ax = ax[0], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[0].set_title('Plant crop', fontsize=12)
ax[0].set_ylabel('Fresh cane yield (t/ha)', fontsize=12)
ax[0].set_ylim(0,220)
# Ratoon 1
dfFCR1s.boxplot(ax = ax[1], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[1].set_title('Ratoon 1 crop', fontsize=12)
ax[1].set_ylabel('Fresh cane yield (t/ha)', fontsize=12)
ax[1].set_ylim(0,220)
# Ratoon 2
dfFCR2s.boxplot(ax = ax[2], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[2].set_title('Ratoon 2 crop', fontsize=12)
ax[2].set_ylabel('Fresh cane yield (t/ha)', fontsize=12)
ax[2].set_ylim(0,220)
# Ratoon 3
dfFCR3s.boxplot(ax = ax[3], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[3].set_title('Ratoon 3 crop', fontsize=12)
ax[3].set_ylabel('Fresh cane yield (t/ha)', fontsize=12)
ax[3].set_ylim(0,220)
# Ratoon 4
dfFCR4s.boxplot(ax = ax[4], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[4].set_title('Ratoon 4 crop', fontsize=12)
ax[4].set_xlabel('Irrigation schedule', fontsize=12)
ax[4].set_ylabel('Fresh cane yield (t/ha)', fontsize=12)
ax[4].set_ylim(0,220)
fig.subplots_adjust(hspace=0.28)
```
## Gross margin analysis
Calculating gross margins
```python
# Plant crop
vcP = 2347                                                                # Variable cost (AUD ha^-1) without irrigation and fertiliser costs (see An-Vo et al.2019)
GMP = 39*dfFCPs - vcP - 30.67*dfIrPs/100 - 600*dfNPs/1000 - 7.2*dfFCPs    # Fresh cane price AUD 39/t, water price 30.67/ML, urea price AUD 600/t, harvesting cost AUD 7.2/t
# Ratoon 1
vcR1 = 1787                                                               # Variable cost (AUD ha^-1)
GMR1 = 39*dfFCR1s - vcR1 - 30.67*dfIrR1s/100 - 600*dfNR1s/1000 - 7.2*dfFCR1s
# Ratoon 2
vcR2 = 1787                                                               # Variable cost (AUD ha^-1)
GMR2 = 39*dfFCR2s - vcR2 - 30.67*dfIrR2s/100 - 600*dfNR2s/1000 - 7.2*dfFCR2s
# Ratoon 3
vcR3 = 1787                                                               # Variable cost (AUD ha^-1)
GMR3 = 39*dfFCR3s - vcR3 - 30.67*dfIrR3s/100 - 600*dfNR3s/1000 - 7.2*dfFCR3s
# Ratoon 4
vcR4 = 1787                                                               # Variable cost (AUD ha^-1)
GMR4 = 39*dfFCR4s - vcR4 - 30.67*dfIrR4s/100 - 600*dfNR4s/1000 - 7.2*dfFCR4s
```
Using boxplots to visualise gross margins in irrigation schedules
```python
fig, ax = plt.subplots(5,1)
fig.set_size_inches(7, 28)
# Plant crop
GMP.boxplot(ax = ax[0], rot=45, fontsize = 11, patch_artist = True, grid = False) 
#dfFCPs.boxplot(ax = ax, rot=45, fontsize = 13, grid = False) 
ax[0].set_title('Plant crop', fontsize=12)
ax[0].set_ylabel('Gross margin (AUD/ha)', fontsize=12)
ax[0].set_ylim(-2000,4000)
# Ratoon 1
GMR1.boxplot(ax = ax[1], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[1].set_title('Ratoon 1 crop', fontsize=12)
ax[1].set_ylabel('Gross margin (AUD/ha)', fontsize=12)
ax[1].set_ylim(-2000,4000)
# Ratoon 2
GMR2.boxplot(ax = ax[2], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[2].set_title('Ratoon 2 crop', fontsize=12)
ax[2].set_ylabel('Gross margin (AUD/ha)', fontsize=12)
ax[2].set_ylim(-2000,4000)
# Ratoon 3
GMR3.boxplot(ax = ax[3], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[3].set_title('Ratoon 3 crop', fontsize=12)
ax[3].set_ylabel('Gross margin (AUD/ha)', fontsize=12)
ax[3].set_ylim(-2000,4000)
# Ratoon 4
GMR4.boxplot(ax = ax[4], rot=45, fontsize = 11, patch_artist = True, grid = False) 
ax[4].set_title('Ratoon 4 crop', fontsize=12)
ax[4].set_xlabel('Irrigation schedule', fontsize=12)
ax[4].set_ylabel('Gross margin (AUD/ha)', fontsize=12)
ax[4].set_ylim(-2000,4000)
fig.subplots_adjust(hspace=0.28)
```
Analysing expected gross margin
```python
fig, ax = plt.subplots(1,1)
fig.set_size_inches(8, 8)
# Plant crop
ax.plot(GMP.mean(), c = 'b', linewidth=1.5)
ax.plot(GMP.mean().idxmax(), GMP.mean().max(), 'o', c = 'b', markersize=11)     # Marking the optimal schedule 
# Ratoon 1
ax.plot(GMR1.mean(), c = 'r', linewidth=1.5)
ax.plot(GMR1.mean().idxmax(), GMR1.mean().max(), 'o', c = 'r', markersize=11)     # Marking the optimal schedule 
# Ratoon 2
ax.plot(GMR2.mean(), c = 'g', linewidth=1.5)
ax.plot(GMR2.mean().idxmax(), GMR2.mean().max(), 'o', c = 'g', markersize=11)     # Marking the optimal schedule 
# Ratoon 3
ax.plot(GMR3.mean(), c = 'c', linewidth=1.5)
ax.plot(GMR3.mean().idxmax(), GMR3.mean().max(), 'o', c = 'c', markersize=11)     # Marking the optimal schedule 
# Ratoon 4
ax.plot(GMR4.mean(), c = 'y', linewidth=1.5)
ax.plot(GMR4.mean().idxmax(), GMR4.mean().max(), 'o', c = 'y', markersize=11)     # Marking the optimal schedule 
#
ax.legend(['Plant crop', 'Plant crop: optimal',
           'Ratoon 1 crop', 'Ratoon 1 crop: optimal', 
           'Ratoon 2 crop', 'Ratoon 2 crop: optimal',
           'Ratoon 3 crop', 'Ratoon 3 crop: optimal',
           'Ratoon 4 crop', 'Ratoon 4 crop: optimal'], fontsize=11)
ax.set_ylabel('Expected gross margin (AUD/ha)', fontsize=12)
ax.tick_params(axis = 'x', labelrotation = 45, labelsize = 11)
ax.tick_params(axis = 'y', labelsize = 11)
ax.grid(True)
```
![ExpectedGM](https://user-images.githubusercontent.com/47757097/234026252-aa9a4be8-ec00-4550-81cc-8e6edd593ad1.JPG)

# Building agricultural production database by APSIM
To build agricultural production database, you need to have your own APSIM file and installed APSIM next gen in your local machine. We provide here an example of an APSIM file for simulating wheat production in Warwick - a town in southeast Queensland, Australia.

[APSIM file](https://github.com/AgReFed/crop-modelling-notebooks/blob/main/warwick_wheat.apsimx) 

You also need the climate data file ([Warwick climate](https://github.com/AgReFed/crop-modelling-notebooks/blob/main/Warwick.met)) to run the APSIM file. Open the APSIM file in your local machine and set up the clock from 1/01/1900 to 31/12/2021.

![APSIMclock](https://github.com/AgReFed/crop-modelling-notebooks/assets/47757097/14d3e926-2ab5-4f84-8bee-137cbde00c4d)

You then click on "Weather" and browse to where you store the climate file.

![APSIMweather](https://github.com/AgReFed/crop-modelling-notebooks/assets/47757097/859d3988-8f71-464b-9cf7-80b5789b3020)

You then right click on "Simulations" => "Run APSIM" to run the APSIM simulation. This will give you a time series of simulated wheat yield at Warwick from 1900 to 2021.

![YieldTimeSeries](https://github.com/AgReFed/crop-modelling-notebooks/assets/47757097/c184a099-4374-4588-a5e0-9f1086ea6cf8)

Importantly, you now have all your simulation data stored in a ".db" file with the same name as the APSIM file in your local directory. So here we have the [warwick_wheat.db](https://github.com/AgReFed/crop-modelling-notebooks/blob/main/warwick_wheat.db). You then can upload this file to your AgReFed Python environment workspace in the ARDC Jupyter Hub service for further analysis.   
    