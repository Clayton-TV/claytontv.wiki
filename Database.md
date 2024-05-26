# Database

## Introduction

The purpose of this wiki is to capture the structure of the Clayton TV database, at this stage the database is not firmly defined. 

This wiki is based on the original discussion captured in reference 1. 

## References

1. [UML_claytonDB](https://docs.google.com/presentation/d/1rchfotEtxwrNWhZ361O7VdPJLFt2AgHBkKpz9gZ8QPs/edit#slide=id.g2c6acac7f67_7_1)

## Data Tables

Currently the following data tables are planned.

Bold entries are links to other tables.
Italic entries are optional inputs. 


### Videos

* _Demographic_ : str
* **URL** : str
* **ID Number** : str
* Label Series: str (Primarily for admin portal)
* Label Subseries : str (Primarily for admin portal)
* Label Episode : str (Primarily for admin portal)
* **Ministry**[0..*]
* _**Series**_[0,1]
* Name : str
* _Description_ : str
* _**Speaker**_ : str [0…*]
* _**Bible Books**_[0..*]
* _Date Recorded_ : Date
* _Date AddedtoDB_ : Date
* IsLivestream: Boul
* Livestream Date: Date
* **Channel**[1]
* **Topic**[0..*]

### Topic

* Name : str
* _Summary_ : str
* Category: str
* _Videos_ : Video[1..*]
* _Series_ : Series[0..*]


### Speaker

### Channel

### Series

### Bible Book

### Ministry

### Demographic 