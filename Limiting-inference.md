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

To prevent this type of disclosive analysis, we extended the Server class with the following features:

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
```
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
```
 server.sum = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               if (private$.datasets[[private$.current]]$get_no_observations() > private$.thresholds$min.length)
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

**Altered server.factor**
```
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