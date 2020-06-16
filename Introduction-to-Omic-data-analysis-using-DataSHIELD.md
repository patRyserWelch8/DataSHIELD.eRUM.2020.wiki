# Useful reading
* [Limma for Differential Expression Analysis (DEA)](https://pubmed.ncbi.nlm.nih.gov/25605792/)

# Purpose
This tutorial describes the necessary opal server and client-side configuration for omic data analysis. Also, it includes an example of the client-side coding to carry out a Differential Expression Analysis (DEA). 

The functions for omics data analysis are available in [`dsOmicsClient`](https://github.com/isglobal-brge/dsOmicsClient) client-side and [`dsOmics`](https://github.com/isglobal-brge/dsOmics) server-side R/DataSHIELD packages. 

# Introduction

[**Omics**](https://link.springer.com/chapter/10.1007/978-3-319-43033-1_1): refers to a field of study in biology that ends in the suffix *-omics*, such as genomics (genes), transcriptomics (mRNA), proteomics (proteins) and metabolomics (metabolites). 

[**Gene expression**](https://www.genome.gov/genetics-glossary/Gene-Expression): A process by which the information encoded in a gene is used in the synthesis of a functional product, such as protein. 

[**limma**](https://www.bioconductor.org/packages/release/bioc/vignettes/limma/inst/doc/usersguide.pdf): an R/Bioconductor package for the analysis of data from gene expression experiments. The data for the analysis can be obtained using microarray or RNA-seq technologies.  This package has been adapted in dataSHIELD through [`ds.limma`](https://github.com/isglobal-brge/dsOmicsClient/blob/master/R/ds.limma.R) client-side and [`limmaDS`](https://github.com/isglobal-brge/dsOmics/blob/master/R/limmaDS.R) server-side function. 

[**Microarray**](https://www.genome.gov/about-genomics/fact-sheets/DNA-Microarray-Technology): A microarray is a laboratory tool used to measure the expression levels of thousands of genes simultaneously. Samples are arranged on the array in tiny spots with defined positions, each spot containing a known DNA sequence or gene.  

[**RNA-Seq**](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2949280/): RNA-seq is a sequencing technique that examines the presence and quantity of RNA sample using next-generation sequencing (NGS). 

[**Next Generation Sequencing (NGS)**](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3841808/): DNA sequencing technology which uses the concept of massively parallel processing. This technology can sequence the entire human genome within a day.  

[**Differential Expression Analysis (DEA)**](https://www.ebi.ac.uk/training/online/course/functional-genomics-ii-common-technologies-and-data-analysis-methods/differential-gene#:~:text=Differential%20expression%20analysis%20means%20taking,expression%20levels%20between%20experimental%20groups): Statistical analysis to identify genes with significant quantitative changes in expression levels between experimental groups. 

# Resources

Resources is a feature which allows the interaction with existing data repositories. Instead of storing the data in Opal databases, the datasets are kept in their original format and location and they are read directly from R/DataSHIELD server session managed by Opal. So, simply it is needed to declare how to access the data. 

The resources open the possibility to data analysts to access remotely to big, complex and domain-specific data structures using existing high-performance computers facilities. 

![Resources: a new DataSHIELD infrastructure](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/resources_diagram.PNG)

# Configure opal server

## Install server packages

To analyse omics data using dataSHIELD is necessary to install [`dsBase`](https://github.com/LeireAbarrategui/dsBase), [`dsOmics`](https://github.com/isglobal-brge/dsOmics) and [`resourcer`](https://github.com/obiba/resourcer) in the opal server through **Administration** site by accessing to **dataSHIELD** tab. 

![How to install dsBase package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_dsBase.PNG)
![How to install dsOmics package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_dsOmics.PNG)
![How to install resourcer package  into the opal server](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/install_resourcer.PNG)

## Obtaining the data for the tutorial and declaring the resource in the server
### Data collection 
The data we are going to use in this tutorial is in [ISGlobal](https://brge.isglobal.org/category/downloads/) server which is in Barcelona. The data was collected by [Estonian Biobank](https://genomics.ut.ee/en/access-biobank) which is a population-based biobank of the Estonian Genome Center of the University of Tartu [(EGCUT)](http://www.biomarcare.eu/the-cohorts-biomarcare/24-population-based-cohorts/34-estonian-genome-center-of-the-university-of-tartu-egcut). The dataset can be downloaded through this link: https://brge.isglobal.org/downloads/eSet_EGCUT_inv.Rdata. Note that it is not necessary to download the data for this tutorial.

### Declare the resource in the server-side

To analyse the data it is necessary to decelerate the resource using **resourcer** API. For this propose access to **Explore Data** tab through **Dashboard** site and select **+Add Resource** inside **OMICS** project. 

![Declaration of a resource corresponding to a format ExpressionSet](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/declare_resource.png)

# Configuring the client-side
## Install and load client-side packages
Before starting the data analysis the following R packages must be installed and loaded in the client-side. Note that if you already are dataSHIELD user you only need to install `dsOmicsClient`:

```R
devtools::install_github("datashield/DSI", dependencies = TRUE)
devtools::install_github("obiba/opalr", dependencies = TRUE)
devtools::install_github("datashield/DSOpal", dependencies = TRUE)
devtools::install_github("datashield/dsBaseClient", ref = "v6.1-dev", dependencies = TRUE)
devtools::install_github("isglobal-brge/dsOmicsClient", dependencies = TRUE)
```
```R
library(DSI) 
library(DSOpal) 
library(dsBaseClient) 
library(dsOmicsClient)
```

# Data analysis
In this tutorial, we are going to illustrate how to perform differential gene expression (DGE) analysis having data in a single repository (e.g. one study). 

In order to perform the data analysis, first, we need to login in the opal server and assign resources to DataSHIELD: 

```R
builder <- newDSLoginBuilder()
builder$append(server = "study1", url = "http://192.168.56.100:8080/", 
               user = "administrator", password = "datashield_test&", 
               resource = "OMICS.data", driver = "OpalDriver")

logindata <- builder$build()

conns <- datashield.login(logins = logindata, assign = TRUE, 
                          symbol = "res")
```
Then, we need to coerce the resource to a `ExpressionSet` which is the type of object that is available in [ISGlobal server](https://brge.isglobal.org/category/downloads/): 

```R
datashield.assign.expr(conns = conns, 
                       symbol = "rse",
                       expr = quote(as.resource.object(res)))
ds.class(x = "rse", datasources = conns)
```
The number of features and samples can be calculated using `ds.dim()` function: 

```R
ds.dim(x = "rse", datasources = conns)
```
The names of the features can be inspected by `ds.featureNames()`. Taking into account that the dataset has a large number of features only the first five are going to be visualized using `head()`:

```R
feature.names<-ds.featureNames(object = "rse", datasources = conns)
lapply(X = feature.names,  FUN = head)
```
Also, the covariate names can be obtained by `ds.varLabels()`: 

```R
ds.varLabels(object = "rse", datasources = conns)
```

We can visualize the number of participants at each level of the variable gender: 

```R
gender.table<-ds.table( "rse$gender", datasources = conns)
gender.table$output.list$TABLE_rvar.by.study_counts
```

In order to compare the expression between female and male (`gender` covariate) we are going to perform a differential expression analysis using `ds.limma()` function: 

```R
ds.limma(model =  ~ gender, Set = "rse")
```
 
Here you can find more examples of [omic data analysis with DataSHIELD and Bioconductor](https://htmlpreview.github.io/?https://github.com/isglobal-brge/dsOmicsClient/blob/master/vignettes/dsOmics.html#3_transcriptomic_and_epigenomic_data_analysis) 