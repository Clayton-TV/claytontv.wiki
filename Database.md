# Database

## Introduction

The purpose of this wiki is to capture the structure of the Clayton TV database, at this stage the database is not firmly defined. 

This wiki is based on 

## References

1. [UML_claytonDB](https://docs.google.com/presentation/d/1rchfotEtxwrNWhZ361O7VdPJLFt2AgHBkKpz9gZ8QPs/edit#slide=id.g2c6acac7f67_7_1)

## Data Tables

Currently the following data tables are planned.

### Videos

* Demographic :str
* URL: str
* ID Number: str
* Label Series: str
* Label Subseries: str
* Label Episode:str
* **Ministry**[0..*]
* **Series**[0,1]
* Name: str
* Description: str
* **Speaker**: str [0…*]
* **Bible Books**[0..*]
* Date Created: Date
* IsLivestream: Boul
* Livestream Date: Date
* **Channel**[1]
* **Topic**[0..*]

### Topic

* Name : str
* Videos : Video[1..*]
* Series : Series[1..*]

### Speaker

### Channel

### Series