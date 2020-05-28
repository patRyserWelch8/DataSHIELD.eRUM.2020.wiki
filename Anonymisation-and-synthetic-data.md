# Useful readings

Before completing this part of the tutorial, the [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation).

# Purpose
The code and examples demonstrate the limitations of anonymisation of data. 

**Resources:** [TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R)

# Disclosure of data
In this example, we are using a list of classic books. For the purpose of the example, we are assuming that finding an author names is not appropriate. So, the code below is a _client_ script. It uploads some data into some servers (i.e., Newcastle, London and Edinburgh). Some data are retrieved directly from the server to exposed the names of the author listed in our datasets.

```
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
print(connections$servers[["Newcastle"]]$datasets[["classic"]]$data[,c("Author","Title")])
print(connections$servers[["London"]]$datasets[["classic"]]$data[,c("Author","Title","Words")])

```

## Practice
Using the **TutorialAnonymised**  scripts available in the repository, retrieve more data from the data stored in the servers. 

# Reduction of disclosure
This second example uses a dataset with no author names. The data analyst or scientist can still obtained some useful information to infer the name of the author; the year of publication and the title can be informative to identify the name of the author. From the first 10 rows, we can find out that _William Golding_ is the author of the ``Lord of the Flies". If we lack of classic literature knowledge, a Google search, a library search, or merging another datasets on the title and publication year could help identifying all these authors to a certain level of accuracy.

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
Using the **TutorialAnonymised**  scripts available in the repository, retrieve more anonymised data from the data stored in the servers. You could try to find more authors name or use again the classic datasets to find all the authors.

# Prevention of disclosure
This third example uses a less disclosure dataset. To prevent all the indiscretions we have discovered so far, we have now reduced our datasets to the year of publication, number of words and great read score. It has become more challenging to infer the name of the author. It has yet to prevent merging this information with another dataset. Then we could discover the author name and the title. 



```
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
The authors would need to accept how their own data can be used. A data controller would feel more comfortable to generate to make available some synthetic datasets instead. So we generated a normal distribution with the mean and standard deviation of the original dataset. 

```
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
```

The generation of appropriate synthetic data can be a challenging task. Our choice of using a normal distribution to generate some synthetic data may bring some issues. To overcome these issues is an own area of research and set of skills beyond this tutorial.  Nonetheless, the quality of the synthetic data may not be accurate.

**"Dataset 1"**
Original data:

 Summary | YearPub  |       Words   |     GreatReadScore 
--------------------------------------------------------
 Minimum | 100 | 92 |3.390 
-------------------------------------------------------- 
 1st Qu.:1901   1st Qu.: 56921   1st Qu.:3.592  
 Median :1916   Median : 87076   Median :3.650  
 Mean   :1689   Mean   : 86316   Mean   :3.643  
 3rd Qu.:1937   3rd Qu.:117600   3rd Qu.:3.705  
 Max.   :1969   Max.   :196200   Max.   :3.730  
[1] "Synthetic data:"
    YearPub         Words        GreatReadScore 
 Min.   : 267   Min.   :    83   Min.   :3.465  
 1st Qu.:1520   1st Qu.: 34448   1st Qu.:3.612  
 Median :1714   Median : 63612   Median :3.653  
 Mean   :1658   Mean   : 67971   Mean   :3.656  
 3rd Qu.:2006   3rd Qu.: 94116   3rd Qu.:3.680  
 Max.   :2506   Max.   :157087   Max.   :3.856
