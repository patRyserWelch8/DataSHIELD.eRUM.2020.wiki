# Useful reading

* [Limiting access to the data](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Limiting-access-to-the-data)
* [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation)

# Purpose
This part of the tutorial focuses on the client-side coding of non-disclosive federated analysis. It demonstrates how some client functions can provide the tools for data analysts and scientists to complete two types of analysis; _virutally-joined analysis_ and _server-level analysis_. 

A _virtually-joined_ analysis generates the same results as if the data from all sources were physically transferred to a central warehouse and analysed jointly. The use of mathematical properties is applied to achieve this purpose.  For example, the _.combined.mean()_ function (see below) compute the means using some servers functions referred as _server.length_ and _server.sum_.  The results obtained from the servers are then added together to compute the overall sum of the values and the total number of observations.  

```
.combined.mean <-function(connections, variable.name)
{
  no.servers       <- connections$get_no_servers()
  server.names     <- connections$get_server_names()
  outcome          <- list()
  totals           <- c(rep(0,no.servers))
  no.observations  <- c(rep(0,no.servers))
  for(server in 1:no.servers)
  {
    server.name             <- server.names[server]
    totals[server]          <- connections$get_server(server.name)$server.sum(variable.name)
    no.observations[server] <- connections$get_server(connections$get_server_names()[server])$server.length()
  }
  
  outcome[["combined"]]  <- sum(totals)/sum(no.observations)
  return(outcome)
}
```
A _server-level_ analysis compute the analysis on each server. The outcomes shows the statistical results for each server. In the example below, the mean is computed for each server and returned individually.

```
.split.mean <- function(connections, variable.name)
{
  no.servers    <- connections$get_no_servers()
  server.names <- connections$get_server_names()
  outcome       <- list()
  for(server in 1:no.servers)
  {
    server.name          <- server.names[server]
    outcome[server.name] <- connections$get_server(server.name)$server.mean(variable.name)
  }
  return(outcome)
}
```

***Resources:*** [TutorialClientFunction](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/TutorialClientFunction/R_Scripts_clientFunction)

# Client-server architecture 
So far, we have called the server functions from a R script. To provide statistical and analytical functions, some _client functions_ have been written. The latter allows both types of analysis, from one function. So the _ds.mean_ function calls one of the aforementioned function. It would depends from the type of analysis specified in an argument referred as _combined_. 

```
ds.mean <- function(connections = NULL, variable.name = NULL, combined = FALSE)
{
  stopifnot("Connection" %in% class(connections))
  stopifnot(is.character(variable.name))
  stopifnot(is.logical(combined))
  
  if(combined)
  {
    return(.combined.mean(connections,variable.name))
  }
  else
  {
    return(.split.mean(connections,variable.name))
  }
  
}
```
Some examples of such functions can be found in:

* [ds.mean](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialClientFunction/R_Scripts_clientFunction/ds.mean.R)
* [ds.factor](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialClientFunction/R_Scripts_clientFunction/ds.factor.R)

These client function are likely to be part of a _client package_.  The latter is install on the computer executing the analysis and making the remote call. The server functions part of a _server package_. The latter is deployed by on data server. It is important to differentiate these two types of functions. 

# Analysing the data has become easier

```print("-------------- Start servers  and connect to servers -------------------")
connections <- Connection$new()
London. <- connections$start.server()
Newcastle. <- connections$start.server()
Edinburgh. <- connections$start.server()

connections$connect("London",London.)
connections$connect("Newcastle",Newcastle.)
connections$connect("Edinburgh",Edinburgh.)

print("-------------- upload the classic datasets -------------------")
print("Newcastle has upload classic 1 datasets")
path.to.data <- "data/synth_classic_1.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("Newcastle",path.to.data,meta.data,"synth_classic")
path.to.data <- "data/fully_anonymised_classic_1.csv"
connections$upload("Newcastle",path.to.data,meta.data,"classic")


print("London has upload classic 2 datasets")
path.to.data <- "data/synth_classic_2.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("London",path.to.data,meta.data,"synth_classic")
path.to.data <- "data/fully_anonymised_classic_2.csv"
connections$upload("London",path.to.data,meta.data,"classic")

print("Edinbugh has upload classic 3 datasets")
path.to.data <- "data/synth_classic_3.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("Edinburgh",path.to.data,meta.data,"synth_classic")
path.to.data <- "data/fully_anonymised_classic_3.csv"
connections$upload("Edinburgh",path.to.data,meta.data,"classic")

connections$get_server("Newcastle")$set_dataset("classic")
connections$get_server("London")$set_dataset("classic")
connections$get_server("Edinburgh")$set_dataset("classic")

print("--- mean year publication---")
print(ds.mean(connections,"YearPub", combined =TRUE))
print(ds.mean(connections,"YearPub", combined =FALSE))
```
The results of our analysis can be obtained for both virtually-joint and server-level analysis

***Virtually-joint analysis***
```
[1] 195596
$combined
[1] 1936.594
```
***Server-level analysis***
```
$London
[1] 1940.682

$Newcastle
[1] 1927.7

$Edinburgh
[1] 1936
```
The whole code can be found in this [file](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialClientFunction/R_Scripts_clientFunction/main_clientFunction.R) 

## Practice
Using the R project [TutorialClientFunction](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/TutorialClientFunction/R_Scripts_clientFunction), can you write your own server and client function. Can you attempt to find the standard deviation?
