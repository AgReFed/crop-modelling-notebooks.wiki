_Presented by University of Southern Queensland and the Agricultural Research Federation (AgReFed)_

# Introduction
If you are familiar with Python this workshop is straightforward for you. However, you can also learn Python through this workshop. 

**Join the virtual AgReFed Python environment by clicking the button below and signing in with AAF:**

[AgReFed Python Environment](https://jupyterhub.rc.nectar.org.au/hub/login?next=%2Fhub%2F)

# Setting up Python environment

## Jupyter Hub
We will be using an online "Jupyter Hub" python environment for the workshop. This environment contains all the required libraries and packages pre-configured to run the developed "notebooks" or your own notebooks on-demand with a "Jupyter Lab" ide. 


`import netCDF4`

# Optimising sowing date

* **Compatibility:** We use matplotlib.pyplot.subplots with cartopy projection for mapping. The attribute ".set_extent" doesn't work here so we use the attributes ".set_xlim" and ".set_ylim" instead.
* **Products used:** GRDC + CSIRO + UniSQ + UQ's calibrated wheat yield simulation database with frost and heat impacts ([An-Vo et al. 2018, Ecological Economics](https://www.sciencedirect.com/science/article/pii/S0921800916314203)). This dataset is stored in the file "fiFrostImpactYearly_n.csv". We also need information of the studied sites being stored in "station.csv" as well as the shape file for Australia state boundaries "STE_2021_AUST_GDA2020.shp" and "STE_2021_AUST_GDA2020.shx".  

## Background

![image.png](attachment:ac6d7a09-ac7c-4ab2-b888-0962d9d9a012.png)

## Description