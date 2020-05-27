# Disclosive architecture

## Useful readings

* [S6 classes documentation](https://cran.r-project.org/web/packages/R6/R6.pdf)
* [Object Oriented Programming Paradigm](https://www.tutorialspoint.com/human_computer_interface/object_oriented_programming.htm)

## Purpose
The code and examples simulate a client-server architecture. The server stores some datasets with some basic metadata. Object-oriented programming offers valuable features to present some concepts and ideas behind DataSHIELD.

## Server Simulation
The first element to create is a class DataSet with the following fields and methods:

* **Fields:** meda.data (list), data (data.frame)
* **Methods:** initialize(meta.data, data) (public)

No encapsulation is yet to be applied; this will be added at a later stage.

``>DataSet <- R6Class("DataSet", list(
>           meta.data = list(),
>           data = data.frame(),
>           initialize = function(meta.data, data)
>           {
>              stopifnot(is.list(meta.data), is.data.frame(data))
>              stopifnot(length(meta.data) == ncol(data))
>              
>              self$meta.data      <- meta.data
>              self$data           <- data
>              colnames(self$data) <- self$meta.data
>           }
> ))



