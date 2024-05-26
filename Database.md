# Database

## Introduction

The purpose of this wiki is to capture the structure of the Clayton TV database, at this stage the database is not firmly defined. 


## Data Tables

Currently the following data tables are planned.

### Videos

* Title : Str
* Summary : Str
* Date Created : Datefield
* Topic : **Topic**[1..*]
* Speaker : **Speaker**[0..*]
* Channel : **Channel**[1]
* Series : **Series**[0..*]
* NumInSeries : Int
* Embedding_URL : str
* LivestreamDate : Date
* Bible_Book : str

### Topic

* Name : str
* Videos : Video[1..*]
* Series : Series[1..*]

### Speaker

### Channel

### Series