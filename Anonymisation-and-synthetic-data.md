![DataSHIELD and Newcastle university logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo.png)
![eRum 2020 logo](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/logo_website.png)

# Useful readings
* [Functional anonymisation: personal data and the data environment](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/B.%20TutorialAnonymised/Functional_Anonymisation_and_the_Data_Environment_Final.pdf)

* [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation)


# Purpose
The code and examples demonstrate the limitations of anonymisation of data. 

**Resources:** [TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R)

# Disclosure of data
In this example, we are using a list of classic books. For the purpose of the example, we are assuming that finding an author names is not appropriate. So, the code below is a _client_ script. It uploads some data into some servers (i.e., Newcastle, London and Edinburgh). Some data are retrieved directly from the server to exposed the names of the author listed in our datasets.

```R
print("-------------- Start servers  and connect to servers -------------------")
connections <- Connection$new()
London <- connections$start.server()
Newcastle <- connections$start.server()
Edinburgh <- connections$start.server()

connections$connect("London",London)
connections$connect("Newcastle",Newcastle)
connections$connect("Edinburgh", Edinburgh)

print("-------------- upload the classic datasets -------------------")
print("Newcastle has upload classic 1 datasets")
path.to.data <- "data/classic_1.csv"
meta.data <- list("Title", "Author","GreatReadScore","Words","YearPub")
connections$upload("Newcastle",path.to.data,meta.data,"classic")

print("London has upload classic 1 datasets")
path.to.data <- "data/classic_2.csv"
meta.data <- list("Title", "Author","GreatReadScore","Words","YearPub")
connections$upload("Newcastle",path.to.data,meta.data,"classic")

print("Edinbugh has upload classic 1 datasets")
path.to.data <- "data/classic_3.csv"
meta.data <- list("Title", "Author","GreatReadScore","Words","YearPub")
connections$upload("Edinburgh",path.to.data,meta.data,"classic")

print("----  retrieve some of the data from the servers and display them -----")
print(connections$servers[["Newcastle"]]$datasets[["classic"]]$data)
filter <- c("Author","Title","Words")
print(connections$servers[["London"]]$datasets[["classic"]]$data[,filter])
filter <- c("Author","Title","Words")
print(connections$servers[["Edinburgh"]]$datasets[["classic"]]$data[,filter])
```

## Practice
Using the **TutorialAnonymised** scripts available in the repository, retrieve more data from the data stored in the servers. 

# Reduction of disclosure
This second example uses a dataset with no author names. The data analyst or scientist can still obtain some useful information to infer the name of the author; the year of publication and the title can be informative to identify the name of the author. From the first 10 rows, we can find out that _William Golding_ is the author of the ``Lord of the Flies". If we lack of classic literature knowledge, a Google search, a library search, or merging another datasets on the title and publication year could help identifying all these authors to a certain level of accuracy.

```
   YearPub Title              
     <dbl> <chr>              
 1    1899 Heart of Darkness  
 2    1966 Wide Sargasso Sea  
 3    1945 Loving             
 4    1907 The Secret Agent   
 5    1911 Zuleika Dobson     
 6    1916 A Portait of the A…
 7    1913 Sons and Lovers    
 8    1900 Lord Jim           
 9    1903 The Way of All Fle…
10    1954 Lord of the Flies  
```


```
print("-------------- Start servers  and connect to servers -------------------")
connections <- Connection$new()
London.less.disclosive <- connections$start.server()
Newcastle.less.disclosive <- connections$start.server()
Edinburgh.less.disclosive <- connections$start.server()

connections$connect("London",London.less.disclosive)
connections$connect("Newcastle",Newcastle.less.disclosive)
connections$connect("Edinburgh",Edinburgh.less.disclosive)

print("-------------- upload the classic datasets -------------------")
print("Newcastle has upload classic 1 datasets")
path.to.data <- "data/anonymised_classic_1.csv"
meta.data <- list("Title","GreatReadScore","Words","YearPub")
connections$upload("Newcastle",path.to.data,meta.data,"classic")

print("London has upload classic 1 datasets")
path.to.data <- "data/anonymised_classic_2.csv"
meta.data <- list("Title","GreatReadScore","Words","YearPub")
connections$upload("London",path.to.data,meta.data,"classic")

print("Edinbugh has upload classic 1 datasets")
path.to.data <- "data/anonymised_classic_3.csv"
meta.data <- list("Title","GreatReadScore","Words","YearPub")
connections$upload("Edinburgh",path.to.data,meta.data,"classic")

print("----  retrieve some of the data from the servers and display them -----")
print(connections$servers[["Newcastle"]]$datasets[["classic"]]$data[,c("YearPub","Title")])
print(connections$servers[["London"]]$datasets[["classic"]]$data[,c("YearPub","Title","Words")])
print(connections$servers[["Edinburgh"]]$datasets[["classic"]]$data[,c("YearPub","Title")])
```

## Practice
Using the **TutorialAnonymised** scripts available in the repository, retrieve more anonymised data from the data stored in the servers. You could try to find more authors name or use again the classic datasets to find all the authors.

# Prevention of disclosure
This third example uses a less disclosive dataset. To prevent all the indiscretions we have discovered so far, we have now reduced our datasets to the year of publication, number of words and great read score. It has become more challenging to infer the name of the author. It has yet to prevent merging this information with another dataset. Then we could discover the author name and the title. 



```R
connections <- Connection$new()
London.even.less.disclosive <- connections$start.server()
Newcastle.even.less.disclosive <- connections$start.server()
Edinburgh.even.less.disclosive <- connections$start.server()

connections$connect("London",London.even.less.disclosive)
connections$connect("Newcastle",Newcastle.even.less.disclosive)
connections$connect("Edinburgh",Edinburgh.even.less.disclosive)


print("-------------- upload the classic datasets -------------------")
print("Newcastle has upload classic 1 datasets")
path.to.data <- "data/fully_anonymised_classic_1.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("Newcastle",path.to.data,meta.data,"classic")

print("London has upload classic 1 datasets")
path.to.data <- "data/fully_anonymised_classic_2.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("London",path.to.data,meta.data,"classic")

print("Edinbugh has upload classic 1 datasets")
path.to.data <- "data/fully_anonymised_classic_3.csv"
meta.data <- list("GreatReadScore","Words","YearPub")
connections$upload("Edinburgh",path.to.data,meta.data,"classic")

print("----  retrieve some of the data from the servers and display them -----")
print(connections$servers[["Newcastle"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")])
print(connections$servers[["London"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")])
print(connections$servers[["Edinburgh"]]$datasets[["classic"]]$data[,c("YearPub","Words","GreatReadScore")])
```

## Practice
Using the **TutorialAnonymised**  scripts available in the repository, retrieve more fully anonymised data from the data stored in the servers. You could try to find more authors name or use again the classic datasets to find all the authors.

# Synthetic data 
In the context of our scenarios, the authors of the publication would need to agree how their own data can be used and have the change to withdraw at any time their agreement. A data controller would feel more comfortable to make available some synthetic datasets. The latter would be become more appropriate to validate some mathematical models. 

We are proposing two simple methods of generating some synthetic data. The first method find out a measure of centrality and spread (i.e., mean and standard deviation). The second method produces another sample using a multivariate normal distribution. It is hoped the latter should corrolate better the relationship between each statistical variables; the great read score, the number of words and year of publication.


```R
generate.synthetic.data <- function(dataset, name.synth.data)
{
    data       <- read_csv(dataset)
    synth.GR   <- rnorm(nrow(data),mean = mean(data$GR), sd = sd(data$GR))
    synth.GR   <- synth.GR * sign(synth.GR)
    synth.WDS  <- as.integer(rnorm(nrow(data),mean = mean(data$WDS), sd = sd(data$WDS)))
    synth.WDS   <- synth.WDS * sign(synth.WDS)
    synth.YEAR <- as.integer(rnorm(nrow(data),mean = mean(data$YEAR), sd = sd(data$YEAR)))
    synth.YEAR   <- synth.YEAR * sign(synth.YEAR)
    synth.data <- data.frame(GR = synth.GR, WDS = synth.WDS, YEAR= synth.YEAR)
    write.csv (synth.data, name.synth.data, row.names = FALSE)
}

generate.synthetic.better.data <- function(dataset, name.synth.data)
{
  data       <- read_csv(dataset)
  synth.data <- MASS::mvrnorm(n = nrow(data), mu = colMeans(data), Sigma = cov(data))
  write.csv (synth.data, name.synth.data, row.names = FALSE)
}

```

A statistical analysis suggests the observations made in our datasets may be difficult to reproduce in some synthetic datasets. It appears some characteristics have yet to be fully been produced again in the synthetic data. The range of some values and some correlation coefficient indicate some discrepancies.

![Statistical comparison of  the datasets and the synthetic data](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/stat.jpg)

![Correlation coefficient between the statistical variables](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/Images/cor.jpg)

