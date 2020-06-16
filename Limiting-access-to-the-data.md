![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful Readings

* [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation)
* [Anonymisation and synthetic Data](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Anonymisation-and-synthetic-data)

# Purpose
The code and examples show how the use of a parser can prevent disclosive access to the data. 

**Resources:** [Tutorial Parser](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/TutorialParser)

# Keeping safe the data in a black box
Some changes have been made to the definition of our datasets and servers. With the use of encapsulation, we demonstrate the access to the data is restricted through some server function calls. Both of elements are now private to the class. In the server, the datasets have also been defined as private, but not as active field. The access to the data can only been achieved through some public methods. The latter represents the **parser**.

So, the code below limits the users to complete the following task:

* **upload** some data
* **server_ls** lists the datasets available on a server
* **set_data** sets the dataset to be used for some analysis
* **server_dim** lists the name of fields available in the selected datasets
* **server_mean**, **server_sd**, **server_max**, **server_min**, **server_factor** is a set of server functions that allows to complete some statistical analysis.
 

```R
DataSet <- R6Class("DataSet", 
          private = list
          (
            .meta.data = list(),
            .data = data.frame()
          ),
          active = list
          (
            meta.data = function(value)
            {
              if(missing(value)) 
              {
                return(unlist(private$.meta.data))
              }
              else
              {
                stop("meta.data is read only")
              }
            },
            data = function(value)
            {
              if(missing(value))
              {
                return(private$.data)
              }
              else
              {
                stop("data is read only")
              }
            }
          ),
          public = list
          (
            initialize = function(meta.data, data)
            {
                stopifnot(is.list(meta.data), is.data.frame(data))
                stopifnot(length(meta.data) == ncol(data))
             
                private$.meta.data      <- meta.data
                private$.data           <- data
                colnames(private$.data) <- private$.meta.data
          }
))

Server  <- R6Class("Server",
           private = list
           (
               .datasets = NULL,
               .current = NULL
           ),
           public = list
           (
             initialize = function()
             {
               private$.datasets <- list()
             },
             upload = function(meta.data, data, name)
             {
               new.dataset <- DataSet$new(meta.data, data)
               private$.datasets[[name]] <- new.dataset
             },
             set_dataset = function(dataset.name)
             {
               stopifnot(is.character(dataset.name))
               stopifnot(dataset.name %in% names(private$.datasets))
               private$.current = dataset.name
             },
             server.ls = function()
             {
               return(names(private$.datasets))
             },
             server.dim = function()
             {
               if (!is.null(private$.current))
               {
                 return(private$.datasets[[private$.current]]$meta.data)
               }
               else
               {
                 stop("no dataset has yet to be set.")
               }
             },
             server.mean = function(variable)
             {
                stopifnot(!is.null(private$.current)) 
                stopifnot(is.character(variable))
                stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
                return(mean(private$.datasets[[private$.current]]$data[[variable]]))
             },
             server.sd = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               return(sd(private$.datasets[[private$.current]]$data[[variable]]))
             },
,            server.min = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               return(min(private$.datasets[[private$.current]]$data[[variable]]))
             },
             server.max = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               return(max(private$.datasets[[private$.current]]$data[[variable]]))
             },
             server.factor = function(variable)
             {
               stopifnot(!is.null(private$.current)) 
               stopifnot(is.character(variable))
               stopifnot(variable %in% as.vector(private$.datasets[[private$.current]]$meta.data))
               return(factor(private$.datasets[[private$.current]]$data[[variable]]))
             }

           )
)
```

# Accessing the data becomes quite challenging
Let's imagine three data servers are based in London, Newcastle and Edinburgh. We use upload two datasets, one anonymised and one synthetic. We then attempt to directly access the data.  The outcome is much different than our previous simulations.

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

print("----  retrieve some of the data from the servers and display them -----")
print("Dataset 1")
print("Original data:")
print(summary(connections$servers[["Newcastle"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")]))
print("Synthetic data:")
print(summary(connections$servers[["Newcastle"]]$datasets[["synth_classic"]]$data[,c("YearPub","Words","GreatReadScore")]))

print("Dataset 2")
print("Original data:")
print(summary(connections$servers[["London"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")]))
print("Synthetic data:")
print(summary(connections$servers[["London"]]$datasets[["synth_classic"]]$data[,c("YearPub","Words","GreatReadScore")]))

print("Dataset 3")
print("Original data:")
print(summary(connections$servers[["Edinburgh"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")]))
print("Synthetic data:")
print(summary(connections$servers[["Edinburgh"]]$datasets[["synth_classic"]]$data[,c("YearPub","Words","GreatReadScore")]))

```
## Practice
The **TutorialParser** is made available in the repository. Using the **main_parser.R** script, find the result of these statements....

```
print(connections$servers[["Newcastle"]]$datasets[["classic"]]$data[,])
print(connections$servers[["London"]]$datasets[["synth_classic"]]$data[,])
print(connections$servers[["Edinburgh"]]$datasets[["synth_classic"]]$data[,])

```

Now the following calls provides some information about the data (i.e., meta-data) and let us calls some statistical functions that are executed on the server. 
```R
> print("----- data sets and their meta data and retrieve meta.data -----")
[1] "----- data sets and their meta data and retrieve meta.data -----"
> print(connections$get_server("Newcastle")$server.ls())
[1] "synth_classic" "classic"      
> connections$get_server("Newcastle")$set_dataset("classic")
> print(connections$get_server("Newcastle")$server.dim())
[1] "GreatReadScore" "Words"          "YearPub"       
> print(connections$get_server("Newcastle")$server.mean("Words"))
[1] 108710.5
> print(connections$get_server("Newcastle")$server.sd("Words"))
[1] 48438.31
```
