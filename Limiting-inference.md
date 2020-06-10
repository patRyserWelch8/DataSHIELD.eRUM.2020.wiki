![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful readings

* [Limiting access to the data](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Limiting-access-to-the-data)
* [Two types of analysis](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Virtually-joined-and-server-level-analysis)

# Purpose
This page demonstrates how some additional inference can be limited. We will be demonstrating how limiting some server functions can prevent inferential reconstruction of data. We also show how some threshold have been added to assess the level of disclosure of some analysis.

# Disclosure of data through analysis
In the previous tutorial, some statistical analysis revealed the following information : 

Statistis| Values
---------|-------
Factors  | 3.73,  3.75,  3.76
A minima | 3.73
A maxima | 3.76
A arithmetical mean | 3.744
A standard deviation | 0.01341641
Length | 5

Using inference, we were able to attempt a few combinations of these values to reconstruct the dataset.

```R
> print(mean(c(3.73,3.75,3.75,3.76,3.76)))
[1] 3.75
> print(mean(c(3.73,3.75,3,75,3.76,3.76)))
[1] 15.5
> print(mean(c(3.73,3.73,3.75,3.75,3.76)))
[1] 3.744
> print(sd(c(3.73,3.73,3.75,3.75,3.76)))
[1] 0.01341641
```

To prevent this type of disclosive analysis, we first removed some disclosive server functions; server.min and server.max. We also extended the Server class with the following features.

**Adding threshold parameterisation**
```R
 private = list
           (
               .datasets = NULL,
               .current = NULL,
               .thresholds = NULL
           )
```

```R
initialize = function()
             {
               private$.datasets          <- list()
               private$.thresholds        <- list()
               private$.thresholds[["min.length"]] <- 10
               private$.thresholds[["max.factor"]] <- 0.2
             }
```

**Altered the server.mean method**
A minimum number of observations prevent the calculation of some sum. It is called from ds.mean for a server-level analysis.
```R
server.mean = function(variable)
             {
                stopifnot(!is.null(private$.current)) 
                stopifnot(is.character(variable))
                #assess the disclosure of method
                if (private$.datasets[[private$.current]]$get_no_observations() >      
                    private$.thresholds$min.length)
                {
                  if (is.numeric(private$.datasets[[private$.current]]$data[[variable]]))
                  {
                    return(mean(private$.datasets[[private$.current]]$data[[variable]]))
                  }
                  else
                  {
                    stop("server error. Incorrect type")
                  }
                }
                else
                {
                  stop("server disclosure error")
                }
             }
```

**Altered server.sum method**
A minimum number of observations prevent the calculation of some sum. It is called from ds.mean for a virtually-joined analysis.

```R
 server.sum = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               if (private$.datasets[[private$.current]]$get_no_observations() > 
                   private$.thresholds$min.length)
               {
                   if(is.numeric(private$.datasets[[private$.current]]$data[[variable]]))
                   {
                      return(sum(private$.datasets[[private$.current]]$data[[variable]]))
                   }
                   else
                   {
                     stop("server error. Incorrect type")
                   }
               }
               else
               {
                 stop("server disclosure warning")
               }
             }
```

**Altered server.factor method**
A high ratio of levels against the number of observations has become undesirable. So, only low ratio will allow returning the levels to client. This is ideal for factor such as male and female.
```R
server.factor = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               
               factors   <- factor(private$.datasets[[private$.current]]$data[[variable]])
               no.factor <- length(levels(factors))
               ratio     <- no.factor/private$.datasets[[private$.current]]$get_no_observations()
               if (ratio <=  private$.thresholds$max.factor)
               {
                  return(levels(factors))
               }
               else
               {
                 stop("server disclosure error")
               }
             }
```

**Resources:** [threshold_server.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/E.%20TutorialThreshold/R_Scripts_threshold/threshold_server.R)

The client functions ds.mean and ds.factor havenow been amended to capture these errors send back by the server. The **server-level analysis** are now capturing the error and informing the analysts of some disclosure errors. 

**Server-level analysis**
```R
.split.mean <- function(connections, variable.name)
{
  no.servers    <- connections$get_no_servers()
  server.names <- connections$get_server_names()
  outcome       <- list()
  for(server in 1:no.servers)
  {
    server.name          <- server.names[server]
    outcome[[server.name]] <- "server warming: disclosive call"
    tryCatch({outcome[[server.name]] <- connections$get_server(server.name)$server.mean(variable.name)},
              error = function(error){return(0.0)}
  }
  return(outcome)
}
```

```R
.split.factor <- function(connections, variable.name)
{
  no.servers    <- connections$get_no_servers()
  server.names <- connections$get_server_names()
  outcome       <- list()
  for(server in 1:no.servers)
  {
    server.name          <- server.names[server]
    outcome[[server.name]] <- "server warming: disclosive call"
    tryCatch({outcome[[server.name]] <- connections$get_server(server.name)$server.factor(variable.name)},
             error = function(error){return(0.0)})
  }
  return(outcome)
}
```

Both client function now accommodates the disclosure handling for the virtually joined analysis.

**virtually-joined analysis**
```R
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
    tryCatch({totals[server]  <- connections$get_server(server.name)$server.sum(variable.name)},
             error = function(error){return(0.0)})
    if (totals[server] != 0)
    { 
      no.observations[server] <- connections$get_server(connections$get_server_names()[server])$server.length()
      outcome[[server.name]] <- c(paste ("total:",totals[server]), 
                                  paste("observations :", no.observations[server]))
    }
    else
    {
      outcome[[server.name]] <-  "server warming: disclosive call"
    }
  }
  
  if (sum(no.observations) > 0)
  {
    outcome[["combined"]]  <- sum(totals)/sum(no.observations)
  }
  
  return(outcome)
}
```

```R
.combined.factor <-function(connections, variable.name)
{
  no.servers       <- connections$get_no_servers()
  server.names     <- connections$get_server_names()
  outcome          <- list()
  factors          <- c()
  all.factors      <- c()
  for(server in 1:no.servers)
  {
    server.name   <- server.names[server]
    outcome[[server.name]] <- NULL
    
    tryCatch({outcome[[server.name]] <- connections$get_server(server.name)$server.factor(variable.name)},
             error = function(error){return(0.0)})
    
    if(is.null(outcome[[server.name]]))
    {
      outcome[[server.name]] <- "Server warning: disclosive call"
    }
    else
    {
      all.factors   <- c(all.factors, outcome[[server.name]])
      print(all.factors)
    }
  }
  
  if (length(all.factors) > 0)
  {
    all.factors            <- as.factor(all.factors)
    outcome[["combined"]]  <- levels(all.factors)
  }
  else
  {
    outcome[["combined"]]  <-"all server calls were disclosive"
  }
  return(outcome)
}
```

**Resources: ** [ds.factor.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/E.%20TutorialThreshold/R_Scripts_threshold/ds.factor.R) and [ds.mean.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/E.%20TutorialThreshold/R_Scripts_threshold/ds.mean.R)


# New results to some analysis
To demonstrate how the disclosure settings are affecting our simulation. We have added a new column to our data; TYPE. 

```
Parsed with column specification:
cols(
  GR = col_double(),
  WDS = col_double(),
  YEAR = col_double(),
  TYPE = col_character()
)
```
The levels for London and Newcastle have been obtained for the type. However, the factors of the great-read-score have correctly been flagged as disclosive. 

```R
[1] "--- factor ---"
> print(ds.factor(connections,"Type", combined =TRUE)
$London
[1] "Electronic" "Hardback"   "PaperBack" 

$Newcastle
[1] "Electronic" "Hardback"   "PaperBack" 

$Edinburgh
[1] "Server warning: disclosive call"

$combined
[1] "Electronic" "Hardback"   "PaperBack" 

> print(ds.factor(connections,"Type", combined =FALSE))
$London
[1] "Electronic" "Hardback"   "PaperBack" 

$Newcastle
[1] "Electronic" "Hardback"   "PaperBack" 

$Edinburgh
[1] "server warming: disclosive call"

1] "--- factor Great read score ---"
> print(ds.factor(connections,"GreatReadScore", combined =TRUE))
$London
[1] "Server warning: disclosive call"

$Newcastle
[1] "Server warning: disclosive call"

$Edinburgh
[1] "Server warning: disclosive call"

$combined
[1] "all server calls were disclosive"

> print(ds.factor(connections,"GreatReadScore", combined =FALSE))
$London
[1] "server warming: disclosive call"

$Newcastle
[1] "server warming: disclosive call"

$Edinburgh
[1] "server warming: disclosive call"

```
Only the mean for London and Newcastle have been obtained. The number of observations is not extensive enough to return a mean.

```R
> print("--- mean Great read score ---")
[1] "--- mean Great read score ---"
> print(ds.mean(connections,"GreatReadScore", combined =TRUE))
$London
[1] "total: 258.56"     "observations : 66"

$Newcastle
[1] "total: 109.3"      "observations : 30"

$Edinburgh
[1] "server warming: disclosive call"

$combined
[1] 3.831875

> print(ds.mean(connections,"GreatReadScore", combined =FALSE))
[1] "numeric"
[1] "numeric"
$London
[1] 3.917576

$Newcastle
[1] 3.643333

$Edinburgh
[1] "server warming: disclosive call"
```

**Resources: ** [main_threshold.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/E.%20TutorialThreshold/R_Scripts_threshold/main_threshold.R) 

# Practice
The R [E. TutorialThreshold](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/E.%20TutorialThreshold) contains all the code. You can download it and perhaps try to improve the standard deviation. A standard deviation of 0 would indicate all the values in the dataset are the same.
