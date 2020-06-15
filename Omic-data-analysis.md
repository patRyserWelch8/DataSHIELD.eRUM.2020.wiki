# Resources

Resources is a feature which allows the interaction with existing data repositories. Instead of storing the data in Opal databases, the datasets are kept in their original format and location and they are read directly from R/DataSHIELD server session managed by Opal. So, simply it is needed to declare how to access the data. 

The resources open the possibility to data analysts to access remotely to big, complex and domain-specific data structures using existing high-performance computers facilities. 

![Resources: a new DataSHIELD infrastructure](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/resources_diagram.PNG)


# Configure opal server

## Install server packages

To analyse omics data using dataSHIELD is necessary to install `dsBase`, `dOmics` and `resourcer` in the opal server through Administration site by accessing to dataSHIELD tab. 

![How to install dsBase package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_dsBase.PNG)
![How to install dsOmics package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_dsOmics.PNG)
![How to install resourcer package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_resourcer.PNG)

## Obtaining the data for the tutorial and declaring the resource in the server
### Data collection 
The data we are going to use in this tutorial is in [ISGlobal server](https://brge.isglobal.org/category/downloads/) which is in Barcelona. The data was collected by Estonian Biobank which is a population-based biobank of the Estonian Genome Center of the University of Tartu [(EGCUT)](http://www.biomarcare.eu/the-cohorts-biomarcare/24-population-based-cohorts/34-estonian-genome-center-of-the-university-of-tartu-egcut). The dataset can be downloaded from (https://brge.isglobal.org/downloads/eSet_EGCUT_inv.Rdata). 

### Declare the resource in the server-side

To analyse the data it is necessary to decelerate the resource using `resourcer` API. For this propose access to `Explore Data` tab through `Dashboard` site and select `+Add Resource` inside `OMICS` project. 

![Declaration of a resource corresponding to a format ExpressionSet](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/declare_resource.png)

# Configuring the client-side

Before starting the data analysis the following R packages must be installed and loaded in the client-side:

```R
devtools::install_github("datashield/DSI", dependencies = TRUE) devtools::install_github("obiba/opalr", dependencies = TRUE) devtools::install_github("datashield/DSOpal", dependencies = TRUE) devtools::install_github("datashield/dsBaseClient", ref = "v6.0-dev", dependencies = TRUE) devtools::install_github("isglobal-brge/dsOmicsClient", dependencies = TRUE)
```
```R
library(DSI) 
library(DSOpal) 
library(dsBaseClient) 
library(dsOmicsClient)
```






