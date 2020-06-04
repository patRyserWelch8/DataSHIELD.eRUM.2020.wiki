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
A _server-level_ analysis compute the analysis on each server. The outcomes shows the statistical results for each server.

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
So far, we have called the server functions from a R script. To provide statistical and analytical functions, some _client functions_ have been written. The latter allows 

