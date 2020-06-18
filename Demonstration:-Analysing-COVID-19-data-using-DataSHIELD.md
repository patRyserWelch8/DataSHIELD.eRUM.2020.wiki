![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Purpose

This tutorial shows firstly how to prepare potentially disclosive data for DataSHIELD analysis, then changes to the client-side perspective, performing an analysis with limited access to viewing the underlying data.

# Introduction

DataSHIELD is a ?unique? software project which specialises in fields of analysis where individual level data disclosure is not an option, such as patient data in healthcare. This brief demonstration will use some currently relevant COVID-19 data pertaining to case & death numbers from around the world to simulate such a situation where the analyst may not directly hold the data and therefore must use techniques to learn what they can given the restrictions present.

# Content

-- explainn why subsets take so long



--- do the generic scatterplot- explain dataSHIELD is capable of doing it- but explain why it's no good and solution

--- emphasise in the plots how different the axes are- interpret this to our real world understanding

--- normalisation for the whole continent? Take data for whole continent, for whole month. (X-mean)/standard deviation

--- need to make sure smaller continents (oceania) not overrepresented
not fair to compare england witih new zealand. so we have to transform the data to compare like-for-like.

-- this is showing you can manipulate data on the server, from the client.



