![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful reading
* [Introduction to gene differential analysis](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/G.%20Omics%20data/Intro2RNAseq.pdf)
* [Gene expression analysis in R](https://gist.github.com/ahmedmoustafa/5520526)
* [Limma for Differential Expression Analysis (DEA)](https://academic.oup.com/nar/article/43/7/e47/2414268)
* [DataSHIELD installation and training](https://data2knowledge.atlassian.net/wiki/spaces/DSDEV/pages/931069953/Installation+Training+Hub-+DataSHIELD+v6)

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

## Obtaining the data for the tutorial and declaring the resource in the opal server
### Data collection 

For this tutorial, we are going to use transcriptomic data which is in [ISGlobal](https://brge.isglobal.org/category/downloads/) server that is in Barcelona. The data was collected by [Estonian Biobank](https://genomics.ut.ee/en/access-biobank) which is a population-based biobank of the [Estonian Genome Center of the University of Tartu (EGCUT)](http://www.biomarcare.eu/the-cohorts-biomarcare/24-population-based-cohorts/34-estonian-genome-center-of-the-university-of-tartu-egcut). The dataset can be downloaded through this link: https://brge.isglobal.org/downloads/eSet_EGCUT_inv.Rdata. Note that it is not necessary to download the data for this tutorial.

Whole-Genome gene-expression levels from whole blood RNA were obtained by Illumina HT12v3 arrays according to manufacture’s protocols. All probes with primer polymorphisms were discarded, leaving 48,803 probes. Raw gene expression data was Log-Quantile normalized using [MixupMapper](https://academic.oup.com/bioinformatics/article/27/15/2104/400933) software and gene expression represents the residuals after removing unwanted variability using the first 40 principal components. 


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
In this tutorial, we are going to illustrate how to perform a differential gene expression (DGE) analysis having data in a single repository (e.g. one study). 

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
Then, we need to coerce the resource to an `ExpressionSet` which is the object class that is available in the dataset of   [ISGlobal] (https://brge.isglobal.org/category/downloads/) server: 

```R
datashield.assign.expr(conns = conns, 
                       symbol = "rse",
                       expr = quote(as.resource.object(res)))
ds.class(x = "rse", datasources = conns)
```
```R
$study1
[1] "ExpressionSet"
attr(,"package")
[1] "Biobase"
```
[ExpressionSet](https://www.bioconductor.org/packages/release/bioc/vignettes/Biobase/inst/doc/ExpressionSetIntroduction.pdf) is a Biocnductor’s data class that combines several different sources of information into a single convenient structure. It contains expression data from microarray experiments, meta-data describing samples in the experiment, annotations and meta-data related with the features on the chip or technology used for the experiment, information about the protocol used for processing each sample experiment description. Taking into account that DataSHIELD is non-disclosive we cannot obtain all this information. The next steps illustrate the information that we can obtain from this type of datasets. 

The number of features and samples can be calculated using `ds.dim()` function: 

```R
ds.dim(x = "rse", type = "split", datasources = conns)
```
```R
$`dimensions of rse in study1`
Features  Samples 
   48803      978 
```
The datasets contain 48803 probes and 978 samples. For those who do not have experience with omics data, we can say that these are normal dimensions of this type of dataset. 

The names of the features can be inspected by `ds.featureNames()`. Taking into account that the dataset has a large number of features only the first five are going to be visualized using `head()`:

```R
feature.names<-ds.featureNames(object = "rse", datasources = conns)
lapply(X = feature.names,  FUN = head)
```
```R
$study1
[1] "5900364" "1710221" "2480717" "1300239" "4480719" "6020725"
```
Also, the covariate names can be obtained by `ds.varLabels()`: 

```R
ds.varLabels(object = "rse", datasources = conns)
```
```R
$study1
[1] "age"     "gender"  "inv8p23"

attr(,"class")
[1] "dsvarLabels" "list"
```
Taking into account that it is non-disclosive, this means that we cannot visualize each record in the data. But we can calculate the mean and variance and plot a histogram of numerical data. Also, we can create a table with the number of observations in each level of a factor variable.  

To explore age covariate we are going to plot a histogram  and calculate the mean, variance and standard deviation: 

```R
ds.histogram(x = "rse$age", datasources = conns)
```

![Age covariate histogram](https://github.com/LeireAbarrategui/DataSHIELD.eRUM.2020/blob/master/Images/histogram.png)

```R
ds.mean(x = "rse$age", datasources = conns)
```
```R
$Mean.by.Study
       EstimatedMean Nmissing Nvalid Ntotal
study1      37.57362        0    978    978

$Nstudies
[1] 1

$ValidityMessage
       ValidityMessage 
study1 "VALID ANALYSIS"
```
```R
(variance<-ds.var(x = "rse$age", datasources = conns))
```
```R
$Variance.by.Study
       EstimatedVar Nmissing Nvalid Ntotal
study1     253.6041        0    978    978

$Nstudies
[1] 1

$ValidityMessage
       ValidityMessage 
study1 "VALID ANALYSIS"
```

```R
sqrt(variance[[1]][1])
```
```R
[1] 15.92495
```
In the above results, we can see that the maximum age of the participants is 84 years and the minimum 18 years. Also, the mean age of the participants is 37.6 years with a standard deviation of 15.9 years, so we can say that the age of the participants spread out from the mean. 

We can inspect the gender variable by visualizing a table with the number of participants at each level of the variable: 

```R
gender.table<-ds.table( "rse$gender", datasources = conns)
gender.table$output.list$TABLE_rvar.by.study_counts
```
```R
          study
rse$gender   1
         1 490
         2 488
```
As it is illustrated in the above table the number of females and males participants in the study is similar.

Finally, in order to compare the expression between female and male (`gender` covariate) we are going to perform a differential expression analysis using `ds.limma()` function: 

```R
(results<-ds.limma(model =  ~ gender, Set = "rse"))
```
```R
   id    logFC   CI.L  CI.R AveExpr     t  P.Value adj.P.Val     B
   <chr> <dbl>  <dbl> <dbl>   <dbl> <dbl>    <dbl>     <dbl> <dbl>
 1 4150~ -4.43 -4.96  -3.90 -0.126  -16.4 1.11e-53  5.42e-49 107. 
 2 6100~ -6.05 -6.79  -5.30 -0.161  -16.0 1.92e-51  4.68e-47 102. 
 3 6860~ -1.75 -1.97  -1.53 -0.0456 -15.5 1.28e-48  2.08e-44  96.3
 4 5870~ -1.68 -1.90  -1.46 -0.0520 -15.0 4.58e-46  5.58e-42  90.7
 5 4390~ -1.62 -1.85  -1.39 -0.0455 -14.0 1.65e-40  1.61e-36  78.6
 6 2970~  1.75  1.47   2.03  0.0424  12.2 5.52e-32  4.49e-28  60.1
 7 7150~  1.67  1.40   1.94  0.0426  12.1 1.30e-31  9.09e-28  59.2
 8 1690~  1.10  0.923  1.28  0.0327  12.1 1.76e-31  1.07e-27  59.0
 9 2480~  1.73  1.45   2.01  0.0424  12.1 2.70e-31  1.46e-27  58.6
10 6020~ -1.64 -1.91  -1.37 -0.0638 -12.0 3.82e-31  1.87e-27  58.2
# ... with 48,793 more rows, and 1 more variable: SE <dbl>
```
To inspect the obtained results in the differential gene expression analysis it is not necessary to use DataSHIELD functions due to this information is in the client-side, so we can use R native functions. 

For the identification of differentially expressed genes, we are going to use the `logFC` and `adj.P.Val` columns. For those with are not familiar with this type of analysis, log fold change (logFC) describes the log difference in expression level between experimental conditions ([logFC visual explanation](http://rstudio-pubs-static.s3.amazonaws.com/13988_bb11d85b79b2436280de434988558140.html)). 

First, we identify the statistically significant genes using a 0.01 significance level: 

```R
keep.sta.sig<-which(results$study1$adj.P.Val < 0.01)
results.sta.sig<-results$study1[keep.sta.sig,] 
```
Then, we apply a fold-change cut-off, classifying genes with a logFC greater than 1 logFC as over-expressed and genes with a log FC lower than -1 as under-expressed: 

```R
#Up regulated genes
keep.up.reg.genes<-which(results.sta.sig$logFC > 1)
(up.reg.genes<-results.sta.sig[keep.up.reg.genes,])
```
```R
# A tibble: 7 x 10
  id      logFC  CI.L  CI.R  AveExpr     t  P.Value adj.P.Val     B     SE
  <chr>   <dbl> <dbl> <dbl>    <dbl> <dbl>    <dbl>     <dbl> <dbl>  <dbl>
1 2970747  1.75 1.47   2.03 0.0424    12.2 5.52e-32  4.49e-28  60.1 0.0335
2 7150170  1.67 1.40   1.94 0.0426    12.1 1.30e-31  9.09e-28  59.2 0.0357
3 1690440  1.10 0.923  1.28 0.0327    12.1 1.76e-31  1.07e-27  59.0 0.0383
4 2480600  1.73 1.45   2.01 0.0424    12.1 2.70e-31  1.46e-27  58.6 0.0291
5 870477   1.66 1.38   1.94 0.000138  11.8 4.56e-30  2.03e-26  55.9 0.0356
6 4540239  1.65 1.36   1.95 0.0451    11.0 1.69e-26  6.35e-23  48.1 0.0539
7 770400   1.41 1.16   1.67 0.000671  10.7 1.87e-25  6.52e-22  45.8 0.0358
```

```R
#Down regulated genes
keep.down.reg.genes<-which(results.sta.sig$logFC < (-1))
(down.reg.genes<-results.sta.sig[keep.down.reg.genes,])
```
```R
# A tibble: 11 x 10
   id      logFC  CI.L   CI.R AveExpr      t  P.Value adj.P.Val      B     SE
   <chr>   <dbl> <dbl>  <dbl>   <dbl>  <dbl>    <dbl>     <dbl>  <dbl>  <dbl>
 1 4150600 -4.43 -4.96 -3.90  -0.126  -16.4  1.11e-53  5.42e-49 107.   0.0350
 2 6100687 -6.05 -6.79 -5.30  -0.161  -16.0  1.92e-51  4.68e-47 102.   0.0353
 3 6860102 -1.75 -1.97 -1.53  -0.0456 -15.5  1.28e-48  2.08e-44  96.3  0.0456
 4 5870739 -1.68 -1.90 -1.46  -0.0520 -15.0  4.58e-46  5.58e-42  90.7  0.0541
 5 4390070 -1.62 -1.85 -1.39  -0.0455 -14.0  1.65e-40  1.61e-36  78.6  0.0385
 6 6020273 -1.64 -1.91 -1.37  -0.0638 -12.0  3.82e-31  1.87e-27  58.2  0.0586
 7 3360343 -1.10 -1.33 -0.866 -0.0266  -9.32 7.28e-20  1.78e-16  33.7  0.0364
 8 1500280 -1.05 -1.28 -0.813 -0.0117  -8.75 9.45e-18  1.92e-14  29.1  0.0416
 9 3870338 -1.01 -1.25 -0.766 -0.0181  -8.12 1.37e-15  2.09e-12  24.4  0.0489
10 2000148 -1.19 -1.49 -0.893 -0.0316  -7.84 1.15e-14  1.61e-11  22.4  0.0410
11 3990170 -1.25 -1.76 -0.740 -0.0776  -4.80 1.83e- 6  5.76e- 4   4.74 0.0322
```
Considering the above, a total of 18 genes are differentially expressed, 7 of which over-
expressed and 11 genes under-expressed.

Once the data analysis is finished,  we need to clear the Datashield R sessions and logout from the server: 
```R
DSI::datashield.logout(conns)
```
Here you can find more examples of [omic data analysis with DataSHIELD and Bioconductor](https://htmlpreview.github.io/?https://github.com/isglobal-brge/dsOmicsClient/blob/master/vignettes/dsOmics.html#3_transcriptomic_and_epigenomic_data_analysis) 