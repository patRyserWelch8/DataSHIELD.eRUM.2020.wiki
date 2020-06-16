![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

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

```R
print("-------------- Start servers  and connect to servers -------------------")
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

# Disclosive analysis

The analysis below uses a variety of servers call and client function call.

```
print("--- factors ---")
print(ds.factor(connections,"GreatReadScore", combined =TRUE))
print(ds.factor(connections,"GreatReadScore", combined =FALSE))
```
The results of the virtually-joint and server-level analysis brings some interesting list of values.

``` 
$combined
 [1] 3.39 3.53 3.55 3.57 3.58 3.59 3.60 3.61 3.63 3.65 3.66 3.68 3.69 3.71 3.72 3.73
[17] 3.75 3.76 3.77 3.78 3.79 3.80 3.81 3.82 3.83 3.84 3.85 3.87 3.89 3.91 3.92 3.93
[33] 3.94 3.95 3.96 3.97 3.98 3.99 4.02 4.04 4.06 4.07 4.08 4.09 4.10 4.17 4.18 4.19
[49] 4.27

$London
 [1] 3.76 3.77 3.78 3.79 3.80 3.81 3.82 3.83 3.84 3.85 3.87 3.89 3.91 3.92 3.93 3.94
[17] 3.95 3.96 3.97 3.98 3.99 4.02 4.04 4.06 4.07 4.08 4.09 4.10 4.17 4.18 4.19 4.27

$Newcastle
 [1] 3.39 3.53 3.55 3.57 3.58 3.59 3.60 3.61 3.63 3.65 3.66 3.68 3.69 3.71 3.72 3.73

$Edinburgh
[1] 3.73 3.75 3.76
```

Now let's find more information about these datasets....

```
print("---Disclosive analysis---")
print("---length London---")
print(connections$get_server("London")$server.length())
print("---length Newcastle---")
print(connections$get_server("Newcastle")$server.length())
print("---length Edinburgh---")
print(connections$get_server("Edinburgh")$server.length())

print("---min London---")
print(connections$get_server("London")$server.min("GreatReadScore"))
print("---min Newcastle---")
print(connections$get_server("Newcastle")$server.min("GreatReadScore"))
print("---min  Edinburgh---")
print(connections$get_server("Edinburgh")$server.min("GreatReadScore"))

print("---max London---")
print(connections$get_server("London")$server.max("GreatReadScore"))
print("---max Newcastle---")
print(connections$get_server("Newcastle")$server.max("GreatReadScore"))
print("---max  Edinburgh---")
print(connections$get_server("Edinburgh")$server.max("GreatReadScore"))
print("---std London---")
print(connections$get_server("London")$server.sd("GreatReadScore"))
print("---std Newcastle---")
print(connections$get_server("Newcastle")$server.sd("GreatReadScore"))
print("---std  Edinburgh---")
print(connections$get_server("Edinburgh")$server.sd("GreatReadScore"))

print ("-- mean edinburgh ---")
print(ds.mean(connections,"GreatReadScore", combined =FALSE))

```
The outcome of these additional analysis are provided below.

```
[1] "---Disclosive analysis---"
[1] "---length London---"
[1] 66
[1] "---length Newcastle---"
[1] 30
[1] "---length Edinburgh---"
[1] 5
[1] "---min London---"
[1] 3.76
[1] "---min Newcastle---"
[1] 3.39
[1] "---min  Edinburgh---"
[1] 3.73
[1] "---max London---"
[1] 4.27
[1] "---max Newcastle---"
[1] 3.73
[1] "---max  Edinburgh---"
[1] 3.76
[1] "---std London---"
[1] 0.127919
[1] "---std Newcastle---"
[1] 0.07558203
[1] "---std  Edinburgh---"
[1] 0.01341641
1] "-- mean  ---"
$London
[1] 3.917576

$Newcastle
[1] 3.643333

$Edinburgh
[1] 3.744

```

# Let's play Sherlock Holmes ...

Have you considered to execute this code in your R console and compare against this [file](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialClientFunction/data/fully_anonymised_classic_3.csv). You may be alarmed by your findings ....

```
print("--- let's reconstruct some data ---")
print(mean(c(3.73,3.75,3.75,3.76,3.76)))
print(mean(c(3.73,3.75,3,75,3.76,3.76)))
print(mean(c(3.73,3.73,3.75,3.75,3.76)))
print(sd(c(3.73,3.73,3.75,3.75,3.76)))
```