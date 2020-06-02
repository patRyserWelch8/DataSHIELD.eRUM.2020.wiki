# Useful Readings

* [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation)
* [Anonymisation and synthetic Datta](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Anonymisation-and-synthetic-data)

# Purpose
The code and examples show how the use of a parser can prevent disclosive access to the data. 

**Resources:** [Tutorial Parser](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/tree/master/TutorialParser)

# Keeping safe the data
Some changes have been made to the definition of our datasets and servers. With the use of encapsulation, we demonstrate the data and the meta data have been limited. Both of elements are now private to the class. In the server, the datasets have also been defined as private, but not as active field. The access to the data can only been achieved through some public methods. The latter represents the **parser**.

So, the code below limits the users to complete the following task:

* **upload** some data
* **server_ls** lists the datasets available on a server
* **set_data** sets the dataset to be used for some analysis
* **server_dim** lists the name of fields available in the selected datasets
* **server_mean** and **server_sd** calculates the arithmetical mean and the standard deviation for a given statistical variable

 

```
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
             }
           )
)
```