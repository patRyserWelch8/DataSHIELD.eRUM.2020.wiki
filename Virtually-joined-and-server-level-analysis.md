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

