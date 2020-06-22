![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful readings
* [Introduction to workshop](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki)
* [Installing DataSHIELD v6.0](https://data2knowledge.atlassian.net/wiki/spaces/DSDEV/pages/931069953/Installation%2BTraining%2BHub-%2BDataSHIELD%2Bv6)

# Purpose
<!-- This tutorial shows firstly how to prepare potentially disclosive data for DataSHIELD analysis, then changes to the client-side perspective, performing an analysis where viewing the underlying data is limited.-->

This brief demonstration illustrates some currently relevant COVID-19 data pertaining to case & death numbers from around the world. It shows how a DataSHIELD analyst (or data scientist) may access the data remotely using a non-disclosive federated analysis system.

# Introduction
For this demonstration, we took publicly-available data and uploaded them to a server hosted on a virtual machine running on a PC.  The COVID19 data isn't sensitive, but for this exercise we are pretending the case and deaths values _are_ sensitive.

**Resources:** 
* [EU Open Data Portal](https://data.europa.eu/euodp/en/data/dataset/covid-19-coronavirus-data/resource/55e8f966-d5c8-438e-85bc-c7a5a26f4863). The data was downloaded on Monday 08/06/20.
* [DataSHIELD Analyst script](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/F.%20Analysing%20Covid-19%20data) to follow along with this analysis, or develop your own! It is well commented to understand each line of code and the motivations for each step.

# Installing DataSHIELD:

Newcomers to DataSHIELD (including those from the beginners workshop, 23 June) may want to follow this analysis for practise. To do so, you should download a virtual machine to practice connecting to virtually distributed servers, before using the DataSHIELD environment to analyse.

The Virtual machine (VM) with the data used for this COVID-19 analysis is available from the [github folder](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/F.%20Analysing%20Covid-19%20data). 

Installation instructions for how to install and run the VM are found on the [DataSHIELD wiki](https://data2knowledge.atlassian.net/wiki/spaces/DSDEV/pages/931069953/Installation%2BTraining%2BHub-%2BDataSHIELD%2Bv6). 

Once this is complete, and DataSHIELD is installed on the clientside by starting an R session and using the _install.packages_ commands:
```R
install.packages('DSI')
install.packages('DSOpal')
install.packages('DSLite')
install.packages('dsBaseClient', repos='http://cran.obiba.org', type='source')
```
Then, the rest of this demonstration can be followed with ease. A full R script of the demonstrated analysis is also available in the [github folder](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/F.%20Analysing%20Covid-19%20data).


# Uploading data on the server

This part of the instructions are not relevant to the 23 June Beginners workshop, however they are insightful to how data to be analysed looks in preparation for being uploaded to a server.

The .xls file provided by the EU Open Data Portal contained 20,000+ entries about countries across the world's continents. For the purposes of learning about analysing distributed servers, we cut the spreadsheet by continent, and saved it as a .csv file format.

![e-Rum_data_preparation_1](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_1.PNG)

For the Opal server, each .csv needs a data dictionary (meta-data) file, which is uploaded in .xls form. 

![e-Rum_data_preparation_2](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_2.PNG)

The first page of the spreadsheet contains the variables, while the second "categories" page holds information about any factor levels for variables that are factors. In this particular case, there are no factors to define.

Once the data has been cleaned and prepared, it can be added to the Opal server by the online portal, for a Virtual Machine this is accessed via the browser at http://192.168.56.100:8080/

![e-Rum_data_preparation_3](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_3.PNG)

Inside the Dashboard/Projects , there are several named projects including COVID-19. Had we not already put it there, the blue "Add Project" button would be used, for which a "Name", "Title, "Database Type", and "Description" would be specified.

![e-Rum_data_preparation_4](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_4.PNG)

With the project created, each metadata file can be added using "Add table from dictionary".

![e-Rum_data_preparation_5](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_5.PNG)

And the relevant .csv data file is imported to each metadata file.

![e-Rum_data_preparation_6](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_data_preparation_6.PNG)

This leaves us ready to start the analysis. 

# Client analysis 

In this demonstration, we are simulating our five DataSHIELD servers using one virtual machine. DataSHIELD Analysts are strongly encouraged to use HTTPS for securing their communication and keep the login data safely within their consortium or organisations. A driver allows to connect to a variety of storage, such as data warehouses or gene databases.

![DataSHIELD analysis server diagram](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/DataSHIELD%20analysis%20server%20diagram.png)

A data cleaning process has ensured each server uses the same meta-data (see above data dictionary). Therefore each server gets intuitively named after the data it is representing, e.g. "africa". the url, user and password are the default for the training virtual machines, where the Covid data is hosted. The symbol argument specifies name of a dataframe or tibble on each DataSHIELD server. In our code, we named it "D". Other name, can be used.

The client analysis has several steps:

1. Connecting to DataSHIELD servers
2. Exploring the data
3. Plotting the data
4. Conducting an analysis.

## Connecting to DataSHIELD server

The first stage of any DataSHIELD analysis is to connect to the data hosting server. This is done using a standard set of login commands using DataSHIELD Inteface ('DSI'). 

Firstly the required packages are loaded:
```R
library(DSI)
library(DSOpal)
library(dsBaseClient)
```
The login builder was introduced to DataSHIELD version 6, but prototyped in version 5. Each argument needs to be adapted for each server. For example, each server has been given a unique name; one for each continent. An IP address is often provided by the data governance, with a password and user id. A S6 class referred as builder appends each server information and then transform it in a format understood by login mechanism to a DataSHIELD server.


```R
builder <- DSI::newDSLoginBuilder()

builder$append(server = "africa",  url = "http://192.168.56.100:8080/",
               user = "administrator", password = "datashield_test&",
               table = "COVID19.COVID19_geographic_distribution_1_africa", driver = "OpalDriver")
builder$append(server = "america", url = "http://192.168.56.100:8080/",
               user = "administrator", password = "datashield_test&",
               table = "COVID19.COVID19_geographic_distribution_2_america", driver = "OpalDriver")
builder$append(server = "asia", url = "http://192.168.56.100:8080/",
               user = "administrator", password = "datashield_test&",
               table = "COVID19.COVID19_geographic_distribution_3_asia", driver = "OpalDriver")
builder$append(server = "europe", url = "http://192.168.56.100:8080/",
               user = "administrator", password = "datashield_test&",
               table = "COVID19.COVID19_geographic_distribution_4_europe", driver = "OpalDriver")
builder$append(server = "oceania", url = "http://192.168.56.100:8080/",
               user = "administrator", password = "datashield_test&",
               table = "COVID19.COVID19_geographic_distribution_5_oceania", driver = "OpalDriver")

logindata <- builder$build()

connections <- DSI::datashield.login(logins = logindata, assign = TRUE, symbol = "D")
```
The DSI::datashield.login() command connects the R session to the data server behind a firewall. A TCP/IP connection occurs to an Opal Server. This Opal servers starts an R session on a R Server. If the data is stored in a database (i.e., document-based or relational), then the data is uploaded as data frame or a tibble in the R Server session. Otherwise, the link to the data source is managed in a transparent manner.

## Exploring the data
We cannot directly observe the data using familiar commands such as head(). All the data are kept on a DataSHIELD server. Instead we must use only summary statistics that do not reveal individual data points. It is essential not to disclose any data, otherwise the data governance agreement is breached. 

All DataSHIELD client-side functions are prefixed with _ds_. 93 are currently available, and we are developing more related to non-parametric statistics and in the future some non-disclosive federated machine learning.  This [list](https://data2knowledge.atlassian.net/wiki/spaces/DSDEV/pages/1184825438/List+of+all+DataSHIELD+functions+v6)  provides more information.

The function _ds.dim_ provides similar functionality as the regular R command dim(). It shows to the DataSHIELD Analyst the structure of the data available on each server.

```R
> ds.dim(x = 'D')
  Aggregated (dimDS("D")) [==============================================================] 100% / 0s
$`dimensions of D in africa`
[1] 4641   11

$`dimensions of D in america`
[1] 4523   11

$`dimensions of D in asia`
[1] 5431   11

$`dimensions of D in europe`
[1] 6928   11

$`dimensions of D in oceania`
[1] 796  11

$`dimensions of D in combined studies`
[1] 22319    11
```
It takes a reasonable amount of time for DataSHIELD servers to return outputs to the analyst on the client-side. An http request has been sent to each server individually and the client-function has collected each server response to compute its outcome.

The DataSHIELD analyst has also explored further the data with ds.colnames and ds.class. These client-side functions provide the names of the columns and the classes (R data type) of each column.

## Scatter plots 
The names of the columns have indicated each continent has some observations related to the number of cases and death over time (January-June).  The DataSHIELD analyst has then created some non-disclosive scatterplots with the server function _ds.scatterplot_.

```R
ds.scatterPlot("D$day","D$cases")
```
Applying scatter plot for cases over the entire dataset yields the graph:
![e-Rum_scatterplot_1](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_scatterplot_1.png)

These initial graphical representations have indicated the data could be benefit from being split into monthly subsets. In its current format, it is challenging to see some clear patterns. So the DataSHIELD analyst use the client-side function  _ds.dataFrameSubset_ to split the data on each server. So, for example a new R object was created on the **server** and named "January.subset". The example below specifies the server-object named "D" (i.e., data frame created at login). The Boolean operator "==" compares the values of  the "month" column against the value "1" for January.  When we checked for the dimension of this new server object, a disclosure error was thrown; the dimensions are much smaller, but a subset has been created. Further subsets were created by the DataSHIELD analyst for the remaining months. 

```R
ds.dataFrameSubset(df.name="D", V1.name = "D$month", V2.name = "1", Boolean.operator = "==", newobj = "January.subset", datasources = connections)
ds.dim("January.subset")
```

The DataSHIELD analysts created some scatterplots. The client-side function  ds.scatterplot indicated the January data were too small to successfully generate a graph. The result would be too disclosive.

```R
ds.scatterPlot("January.subset$day","January.subset$cases")
```
By investigating the datashield.errors(), we can learn this is disclosive. This is not surprising, very few cases existed around the world in January. Some continents may not have any cases observed. The algorithm behind ds.scatterplot() is based on k-nearest neighbours anonymisation. Some small-cells exists and no nearest neighbours grouping can be computed. This would provide a non-disclosive method to show the pattern of the data and prevent individual identification. More explanations can be found in the [visualisation section](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/H.%20Visualisation/Visualisation.pdf).

However running on the subset "February.subset" sees success plotting some data.
![e-Rum_scatterplot_2](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_scatterplot_2.png)

It is worth noting, the very different scales on the axes for number of cases. Asia peaks in the 10s of thousands, Europe is picking up into the hundreds by the end of the month, while the numbers on the other continents are tiny.

The graph for March is also interesting.

![e-Rum_scatterplot_3](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_scatterplot_3.png)

The pandemic is sadly developing in Europe, in Oceania, and Africa. In Asia, the case numbers are more stable, but in the Americas one particular trend of case numbers are increasing sharply.


# Investigation: comparing small continents to large
The axes on these plots are not to scale. There is much talk of how well New Zealand and the rest of Oceania is doing in the news. Is it fair to compare cases on a small continent like Oceania with a large continent like Asia? Are we giving countries like New Zealand too much praise?

It may be an idea to normalise cases per million population (most data in this dataset are from country-level counts; if not then they are subnational areas).

We can do this using _ds.make()_, which is an assign type function. It creates an object that gets stored on the server-side. We cannot directly view it. But we can do some functions on it that investigate its properties, and we can use it for other things that return to the client-side like plotting.

```R
?ds.make()                      # to view the help, which arguments to use for what.
ds.make(toAssign = "(1*10^6)*D$cases/D$popData2018", newobj = "Population_scaled_cases", datasources = connections)

```
"is.object.created" and "validity.check" both come back positive, so we can progress to plotting this:

```R
ds.scatterPlot("D$day", "Population_scaled_cases")   
ds.mean(x="Population_scaled_cases")

```
We're not separating the months, instead seeing the worst cases across all months stand out.
What we can see is that Europe comes in "worst", with cases in the order of x10^3 for some case numbers in some countries. Asia, Africa, and America are all around the x10^2 magnitude. Oceania is still doing the best with none being greater than x10^1 magnitude.

## Mean , variance, and their interpretation

The final step of this demonstration is to compare the continents in terms of central tendency and spread. 

This plot is still not the best it could be. The spread of possible case numbers is clearly not evenly distributed, it is highly clustered towards the zero lower bound end and very dispersed at the upper end of case numbers.

It would be statistically incorrect to investigate the distribution of case numbers under the assumption that they were normally distributed


We will do this using the assumption that non-normally distributed data can be square root-transformed to become normally distributed. <!--"This will have a moderate effect on the distribution and usually works for data with non-constant variance. However, it is considered to be weaker than logarithmic or cube root transforms." [1]-->

```R
ds.make(toAssign = "(Population_scaled_cases)^0.5", newobj = "Population_sqrt_scaled_cases", datasources = connections)
ds.mean(x="Population_sqrt_scaled_cases", datasources= connections)
```
_ds.mean()_ checks the created values are a size we expect them to be. With this confirmation, we can proceed with plotting.

```R
ds.scatterPlot("D$day", "Population_sqrt_scaled_cases") 
```
![e-Rum_scatterplot_4](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_scatterplot_4.png)

It is very noticeable that the clustering has changed a lot. The spread is made more even (even though there is some tail). This is a better state to see if the transformed data is normally distributed.

There are DataSHIELD functions to directly calculate these two statistics:
```R
ds.mean(x="Population_sqrt_scaled_cases", datasources= connections)
ds.var(x="Population_sqrt_scaled_cases", datasources= connections)
```
The outputs of these are an interesting comparison between continents:
```R
> ds.mean(x="Population_sqrt_scaled_cases", datasources= connections)
  Aggregated (meanDS(Population_sqrt_scaled_cases)) [====================================] 100% / 0s
$Mean.by.Study
        EstimatedMean Nmissing Nvalid Ntotal
africa      0.9830229      128   4513   4641
america     2.0317078      214   4309   4523
asia        1.7405664        0   5431   5431
europe      2.8874517        7   6921   6928
oceania     0.8016230        0    796    796

$Nstudies
[1] 5

$ValidityMessage
        ValidityMessage 
africa  "VALID ANALYSIS"
america "VALID ANALYSIS"
asia    "VALID ANALYSIS"
europe  "VALID ANALYSIS"
oceania "VALID ANALYSIS"

> ds.var(x="Population_sqrt_scaled_cases", datasources= connections)
$Variance.by.Study
        EstimatedVar Nmissing Nvalid Ntotal
africa      2.913433      128   4513   4641
america     8.954753      214   4309   4523
asia       11.052543        0   5431   5431
europe     15.191859        7   6921   6928
oceania     2.391546        0    796    796

$Nstudies
[1] 5

$ValidityMessage
        ValidityMessage 
africa  "VALID ANALYSIS"
america "VALID ANALYSIS"
asia    "VALID ANALYSIS"
europe  "VALID ANALYSIS"
oceania "VALID ANALYSIS"
```
These can be used to plot locally in RStudio, by extracting individual entries of the DataSHIELD output:
```R
ds.mean(x="Population_sqrt_scaled_cases", datasources= connections)[[1]][[1,1]] 
ds.var(x="Population_sqrt_scaled_cases", datasources= connections)[[1]][[1,1]]
```
The first [[x]] isolates the first part of the output which is a table, the second [[y,z]] accesses the element of the table. Here the first row and first column refers to the mean and variance for africa, respectively. The double square brackets are necessary as DataSHIELD outputs are often in the form of a "list".

From this we can simply create a visualisation of the cases in africa over the 6 monoth period:
```R
a<-ds.mean(x="Population_sqrt_scaled_cases", datasources= connections)[[1]][[1,1]] # extracts the mean for cases in africa
b<-ds.var(x="Population_sqrt_scaled_cases", datasources= connections)[[1]][[1,1]] # extracts the variance for cases in africa
c<-sqrt(ds.var(x="Population_sqrt_scaled_cases", datasources= connections)[[1]][[1,1]]) 
par(mfrow=c(1,1))
plot(seq(-5,10,by=0.01),dnorm(seq(-5,10,by=0.01),mean=a , c), xlab="Square root-transformed number of cases in Africa",ylab="Normal density curve for mean = 0.9830229 and standard deviation = 0.706878", type="l")
?abline
abline(v=0, col="red")
abline(v=c(a,a+c,a+2*c),col="blue")

#how to create shaded area?
# source for solution: https://stackoverflow.com/questions/15975653/shading-certain-area-in-r
?polygon
install.packages("scales")
library("scales")
my_colors <-alpha(rainbow(6), alpha = 0.35)
polygon(x=c(-10,0,0,-10),y=c(-2,-2,0.3,0.3),col= my_colors)
```
The plot this yields is:
![e-Rum_plot_1](https://github.com/alexwesterberg/DataSHIELD.eRUM.2020/blob/master/Images/e-Rum_plot_1.png)
Note that where the number of cases previously appeared up the y axis, now they appear along the x axis, with the normal density plotted against them.

At this point, we can't say that our model of the distribution makes much sense. 

Either
a) our sqrt transformation didn't work well (although a sqrt transformation would never create negative values...)

or

b) the underlying dataset is not normally distributed. This is the more likely one.

# Where could we go from here?

- It would be interesting to use a different transformation such as log or cube root, instead of square rooting, to see if the case data could be modelled normally. From that point, a table of all the means and variances on each continent could be created.

- "prettify" the scatter plots: something not yet introduced in DataSHIELD, but is being considered to implement it in the future. With this, we could colour plotted points according to country to visually draw out any particularly high ones.

- could do population scaling/ transforming/ fitting to a distribution on a per-month basis, to observe the change in central tendency and spread over time between continents.

- could attempt to subset individual countries to see how they compared to the rest of their continent

- could create a scatterplot of deaths/cases ratio against time, to see if it's particularly high in any continent (with possible inferences about worse outcomes for people catching it where this statistic is higher). Again could be split into month-by-month plots.

The DataSHIELD analysis script, and software, is available should you want to try any of these things, or if you have an idea of your own!

<!--# Speaking notes
--- explain why subsets take so long

--- do the generic scatterplot- explain DataSHIELD is capable of doing it- but explain why it's no good and solution

--- emphasise in the plots how different the axes are- interpret this to our real world understanding

--- normalisation for the whole continent? Take data for whole continent, for whole month. (X-mean)/standard deviation

--- need to make sure smaller continents (oceania) not overrepresented
not fair to compare england witih new zealand. so we have to transform the data to compare like-for-like.

-- this is showing you can manipulate data on the server, from the client.


-- keep any analyses within DataSHIELD.

```R

```
# References:

[1] https://www.statisticshowto.com/transformation-statistics/#:~:text=Log%20transformation%20is%20where%20you,data%20with%20non%2Dconstant%20variance. , Accessed 19/06/20
-->