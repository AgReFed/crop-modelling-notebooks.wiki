Welcome to the AgReFed AgModelling Workshop wiki!

_Presented by University of Southern Queensland and the Agricultural Research Federation (AgReFed)_

# About Us
![agrefed_logo](https://user-images.githubusercontent.com/47757097/233227479-c467041b-bdc2-4cf6-a051-0cb4f8f624ff.png)

[AgReFed](https://www.agrefed.org.au/) is a cooperative of Data Provider Communities with a shared vision to enable [Findable, Accessible, Interoperable and Reusable (FAIR)](https://www.agrefed.org.au/FAIRdata) agricultural data to accelerate innovation and increase
the profitability and sustainability of Australian agriculture, through the creation of a unifying federation
for the sharing of agricultural data amongst like-minded Data Provider Communities. 

AgReFed is committed to pursuing a shared mission to unlock the potential of agricultural data from 
Australian research organisations, government, agricultural producers and other agricultural industry
players by providing a data sharing platform enabling the use of FAIR data to increase the application
of knowledge, accelerate innovation and improve decision making.

AgReFed pursues this mission by:
* Bringing together and aligning independent organisations to make strategic and technical decisions about data sharing
* Providing a governance and data stewardship framework for collective decision making
* Providing the infrastructure, tools, and resources for Data Providers Communities to develop the capacity to make agricultural data FAIR 
* Enabling increasingly FAIR data from research organisations to be available for use by the broader agricultural research community 
* Incorporating and enabling access to complementary data important to agricultural research








AgReFed platform allows Agricultural researchers 

Join the virtual AgReFed Python environment by clicking the button below and signing in with AAF:

[AgReFed Python Environment](https://jupyterhub.rc.nectar.org.au/hub/login?next=%2Fhub%2F)

`import netCDF4`

# Optimising sowing date

* **Compatibility:** We use matplotlib.pyplot.subplots with cartopy projection for mapping. The attribute ".set_extent" doesn't work here so we use the attributes ".set_xlim" and ".set_ylim" instead.
* **Products used:** GRDC + CSIRO + UniSQ + UQ's calibrated wheat yield simulation database with frost and heat impacts ([An-Vo et al. 2018, Ecological Economics](https://www.sciencedirect.com/science/article/pii/S0921800916314203)). This dataset is stored in the file "fiFrostImpactYearly_n.csv". We also need information of the studied sites being stored in "station.csv" as well as the shape file for Australia state boundaries "STE_2021_AUST_GDA2020.shp" and "STE_2021_AUST_GDA2020.shx".  

## Background

![image.png](attachment:ac6d7a09-ac7c-4ab2-b888-0962d9d9a012.png)

## Description