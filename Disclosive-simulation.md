# Disclosive architecture

## Useful readings

* [S6 classes documentation](https://cran.r-project.org/web/packages/R6/R6.pdf)
* [Object Oriented Programming Paradigm](https://www.tutorialspoint.com/human_computer_interface/object_oriented_programming.htm)

## Purpose
The code and examples simulate a client-server architecture. The server stores some datasets with some basic metadata. Object-oriented programming offers valuable features to present some concepts and ideas behind DataSHIELD.

## Server Simulation
We are going to represent in with R classes some data servers. We make the assumptions a server holds several datasets. The latter have each some data and a data dictionary.  This class will be latter on extended to demonstrate some of the programming techniques DataSHIELD programmers experience. No encapsulation is yet to be applied; this will be added at a later stage.

**Resources:** [TutorialDisclosive/R_Scripts_disclosive/disclosive_server.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialDisclosive/R_Scripts_disclosive/disclosive_server.R)

### DataSet class
A class DataSet simulate a basic data dictionary and the data itself. The following fields and methods:

* **Fields:** meda.data (list), data (data.frame)
* **Methods:** initialize(meta.data, data) (public)

The meta data provides the names of the columns of the data frame. The data frames simulates a a single table database (Flat database).

**Possible solution:**

```
DataSet <- R6Class("DataSet", list(
           meta.data = list(),
           data = data.frame(),
           initialize = function(meta.data, data)
           {
              stopifnot(is.list(meta.data), is.data.frame(data))
              stopifnot(length(meta.data) == ncol(data))
              
              self$meta.data      <- meta.data
              self$data           <- data
              colnames(self$data) <- self$meta.data
           }
 ))
```

### Server class
A class DataSet simulate a basic data dictionary and the data itself. The following fields and methods:

* **Fields:** data.sets(list)
* **Methods:** initialize() (public), upload(meta.data, data, name) (public) 

The datasets field represents a collection of the class Dataset. It simulates any data servers can hold none or many different datasets. Each dataset is given a unique name; the latter becomes the tag of each element of a list.

**Possible solution:**
```
Server  <- R6Class("Server", list(
           datasets = NULL, 
           initaliaze = function()
           {
             self$datasets <- list()
           },
           upload = function(meta.data, data, name)
           {
             new.dataset <- DataSet$new(meta.data, data)
             self$datasets[[name]] <- new.dataset
           }
  
))
```


## Connection simulation
In a client-server architecture, the client and the server communicate by exchanging some messages. Those are referred as _requests_ and _responses_.  A simulation of these ideas can be modelled using the memory address of a  n instantiation of a Server class as the unique address of the server.  The requests are the call made to access the fields or call a method. The responses are (loosely) modelled by the valued returned. If no value is return, then it is assumed no response is required. 

**Resources:** [TutorialDisclosive/R_Scripts_disclosive/disclosive_client.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialDisclosive/R_Scripts_disclosive/disclosive_client.R)

