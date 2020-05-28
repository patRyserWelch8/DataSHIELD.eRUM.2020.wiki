# Useful readings

Before completing this part of the tutorial, the [Disclosive simulation](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/wiki/Disclosive-simulation).

# Purpose
The code and examples demonstrate the limitations of anonymisation of data. 

**Resources:** [TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R](https://github.com/patRyserWelch8/DataSHIELD.eRUM.2020/blob/master/TutorialAnonymised/R_Scripts_anonymised/anonymised_client.R)

# Disclosure of data
In this example, we are using a list of classic books. For the purpose of the example, we are assuming that finding an author names is not appropriate. So, the code below is a _client_ script. It upload some data into some servers (i.e., Newcastle, London and Edinburgh). Some data are retrieved directly from the server to exposed the names of the author listed in our datasets.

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

