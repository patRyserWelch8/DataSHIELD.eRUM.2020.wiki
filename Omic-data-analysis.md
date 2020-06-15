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

## Declare a resource

The data we are going to use in this tutorial is in [ISGlobal server] (https://brge.isglobal.org/category/downloads/) which is in Barcelona. 


