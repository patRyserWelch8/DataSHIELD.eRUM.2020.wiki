![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful readings
* [Introduction to workshop](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki)


# Purpose
<!-- This tutorial shows firstly how to prepare potentially disclosive data for DataSHIELD analysis, then changes to the client-side perspective, performing an analysis where viewing the underlying data is limited.-->

This brief demonstration illustrates some currently relevant COVID-19 data pertaining to case & death numbers from around the world. It shows how a DataSHIELD analyst (or data scientist) may access the data remotely using a non-disclosive federated analysis system.

# Introduction

For this demonstration, we took publicly-available data and uploaded them to a server hosted on a virtual machine running on a PC.

The source of the datasets: data was accessed from https://data.europa.eu/euodp/en/data/dataset/covid-19-coronavirus-data/resource/55e8f966-d5c8-438e-85bc-c7a5a26f4863 on Monday 08/06/20 .

# Uploading data on the server

screen shots about opal server dataset spreadsheet some data

# Client analysis 
## Installing DataSHIELD:
The VM with the data used for this COVID-19 analysis is available from the github folder https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/F.%20Analysing%20Covid-19%20data

Installation instructions for how to install and run the VM are found on the DataSHIELD wiki at https://data2knowledge.atlassian.net/wiki/spaces/DSDEV/pages/931069953/Installation%2BTraining%2BHub-%2BDataSHIELD%2Bv6

Once this is complete, and DataSHIELD is installed on the clientside using
```R
install.packages('DSI')
install.packages('DSOpal')
install.packages('DSLite')
install.packages('dsBaseClient', repos='http://cran.obiba.org', type='source')
```
The rest of this demonstration can be followed with ease.

## Connecting to the server

The first stage of any DataSHIELD analysis is to connect to the data hosting server. This is done using a standard set of login commands using DataSHIELD Inteface ('DSI').
```R
install.packages('DSI')
install.packages('DSOpal')
install.packages('DSLite')
install.packages('dsBaseClient', repos='http://cran.obiba.org', type='source')

```

## scatter plots 


# Content

-- explainn why subsets take so long



--- do the generic scatterplot- explain dataSHIELD is capable of doing it- but explain why it's no good and solution

--- emphasise in the plots how different the axes are- interpret this to our real world understanding

--- normalisation for the whole continent? Take data for whole continent, for whole month. (X-mean)/standard deviation

--- need to make sure smaller continents (oceania) not overrepresented
not fair to compare england witih new zealand. so we have to transform the data to compare like-for-like.

-- this is showing you can manipulate data on the server, from the client.


-- keep any analyses within 