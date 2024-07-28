# Database

## Introduction

The purpose of this wiki is to capture the structure of the Clayton TV database, at this stage the database is not firmly defined. 

This wiki is based on the original discussion captured in reference 1. 

## References

1. [UML_claytonDB](https://docs.google.com/presentation/d/1rchfotEtxwrNWhZ361O7VdPJLFt2AgHBkKpz9gZ8QPs/edit#slide=id.g2c6acac7f67_7_1)

## Viewing the database

The database can be viewed and edited from the django admin portal. To do this you first need to set up a superuser account for yourself (note, this will only let you view and edit your local instance of the database at the moment, so don't worry about breaking things). To create a superuser, in a terminal navigate to the repository main folder and type `python manage.py createsuperuser`, this should prompt you to create a username, email and password. 
Once you have created this you can log into the admin portal. To do this, run the server (`python manage.py runserver` and `npm run dev`) then navigate to the localhost page and add '/admin' on the end:  e.g. http://127.0.0.1:8000/admin. 


## Data Tables

Currently the following high level data tables are planned.

Bold entries are links to other tables.
Italic entries are optional inputs. 




### Videos

* _Demographic_ : **Demographic**[0..*]
* URL : str
* ID Number : str
* Labels : **Labels**[1]
* Ministry : **Ministry**[0..*]
* _Series_ : **Series**[0,1]
* NumbInSeries : int 
* Name : str
* _Description_ : str
* _Speaker/Artist_ : **Speaker/Artist**[0***]
* _Bible Book_ : **Bible Books**[0..*]
* _DateRecorded_ : Date
* _DateCreated_ : Date
* _DateModified_ : Date
* IsLivestream: Bool
* Channel : **Channel**[1]
* Topic : _**Topic**_[0..*]

### Labels

* Series : str 
* Subseries : str
* Episodes : str

### Topic

* Name : str
* _Summary_ : str
* Category: str
* _Videos_ : Video[1..*]
* _Series_ : Series[0..*]


### Speaker/Artist

* Name : str
* _Bio_ : str
* _Videos_ : **Video[0,1]**
* _Series_ : **Series[0,1]**
* Thumbnail : str (file location or url)
 

### Channel

* Name : str
* Summary : str
* Type : enum
* Channel URL : url
* Trusted : Bool
* _Ministry_ : **Ministry[0,*]**
* _Videos_ : **Video**[0..*]
* _Series_ : **Series**[0..*]


### Series

* Title : str
* _Summary_ : str
* _Topic_ : Topic[0..*]
* _Speaker_ : Speaker[0..*]
* Ministry : Ministry[1]
* _Videos_ : **Video**[0..*]
* _Bible Book_ : **Bible Book**[0..*]
* _Year Start_ : int
* _Year End_ : int


### Bible Book

* ID: int
* Name : enum
* Summary : str
* [Type](https://github.com/Clayton-TV/claytontv/wiki/Bible-Book-Type#bible-book-type): enum


### Ministry

(e.g. Keswick, JPC)

* Name : str
* _Summary_: str
* _Videos_ : **Video**[0..*]
* _Series_ : **Series**[0..*] 
* _Channel_ : Channel[0..*]
*_ Weblink_: URL
* Thumbnail : str (file location or url)


### Demographic 
(e.g. kids, youth, international, seekers)
* Name : str
* _Summary_ : str
* Series : Series[0..*]
* Topics : Topic[0..*]
* Videos : Videos[0..*]
* Thumbnail : str (file location or url)