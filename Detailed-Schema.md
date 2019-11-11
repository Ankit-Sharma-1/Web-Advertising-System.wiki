# Final Schema

Foreign Key references were corrected. As the foreign keys were referencing the attributes of tables originally having those attributes in ER diagram instead of attributes in the tables they should be referencing to after creation of Relational Model

A table uqu_website_old was added to assist in Trigger functionality. On updating the project, the previous version is saved in this table

# E/R Diagram
![](https://github.com/Ankit-Sharma-1/Web-Advertising-System/blob/master/ER_Diagram.png)

# Normalisation
All the tables are in 3NF as:
* There is no column which can be split into more than one column
* There is a primary key in all tables
* There is no group of two or more columns that are closely related and are all repeating the same attribute
* There is no group of columns which on combining gives an existing column
* There are no partial dependency based on data in the table
* There is no transitive dependency based on data in the table

# Tables
## UQUWebsite

_Table Definition_
 
UQUWebsite(URL : VARCHAR(100))

_Primary Key_

The only Candidate Key is URL, so we take it as Primary Key

_Functional Dependency_

URL is the primary key of the table.
 
Attribute URL is a foreign key in tables Webpage, Clicks, Member and Guest. 

Every Webpage will have the UQUWebsite URL. The URL address is recorded for every session a logged-in user (Member) or a Guest participates in. If a person makes a click on an advertisement the URL is recorded with it.
 
## Advertiser

_Table Definition _

Advertiser(AdvertiserID : INTEGER, Name : VARCHAR(100),Domain : VARCHAR(100))

_Primary Key_

The only Candidate Key is AdvertiserID, so we take it as Primary Key

_Constraints_

Name should not be null

_Functional Dependency_

AdvertiserID is the primary key of the table.
 
Attribute AdvertiserID is foreign key in tables Ad and Clicks.

The Entities Ad and Clicks are weak entities. Every Ad will have the AdvertiserID associated with it. The AdvertiserID is recorded when a Click is made on an Advertisement. 

## Webpage

_Table Definition _

Webpage(SlotID : INTEGER,URL  : VARCHAR(100),Subpage : INTEGER,SlotClickCost : REAL)

_Primary Key_

As Webpage is a weak entity the only Candidate Key is (SlotID, URL), so we take it as Primary Key

_Constraints_

Subpage should not be null

SlotClickCost should be more than 0

_Functional Dependency_

URL repeats for all the webpages. SlotID,URL are the foreign key for entity Ad

## Ad

_Table Definition_

Ad(AdId :INTEGER,AdvertiserID : INTEGER,SlotID: INTEGER,URL : VARCHAR(100),Title  : VARCHAR(100),Description : VARCHAR(200),AdURL : VARCHAR(100))

_Primary Key_

The only Candidate Key is (AdId, AdvertiserID), so we take it as Primary Key
The Foreign Key is SlotID, URL

_Constraints_

Title and AdURL should not be null

_Functional Dependency_

As Ad is a weak entity the Primary Key is AdId,AdvertiserID. The Entities Clicks is a weak entity and every click will have the AdID associated with it. The AdvertiserID and AdID are recorded when a Click is made on an Advertisement.
 
The Attributes SlotID,URL are the primary key of table Webpage. Ad on a webpage is identified by the website URL and the Ad Slot.

On deleting Advertiser from Advertiser table, the corresponding row is cascadingly deleted

## Clicks

_Table Definition _

Clicks(URL : VARCHAR(100),SessionID : INTEGER,ClickID : VARCHAR(50), AdId  : INTEGER,AdvertiserID : INTEGER Date : DATE,Time : TIME)

_Primary Key_

The only Candidate Key is (URL, SessionID,ClickID,AdvertiserID,AdID), so we take it as Primary Key

_Constraints_

Date and Time should not be null

_Functional Dependency_

As Click is a weak entity the Primary Key is URL, SessionID,ClickID,AdvertiserID,AdID. Every click will have Website URL, the user session, and the Advertisement details associated with it.
  
## User

_Table Definition _

User(SessionID: INTEGER,URL:VARCHAR(100))

_Primary Key_

The only Candidate Key is (SessionID, URL), so we take it as Primary Key

_Constraints_

The attributes should not be null

_Functional Dependency_

As a user is a weak entity the Primary Key is SessionID, URL. Every user session will have URL associated with it.

## Member

_Table Definition _

Member(SessionID : INTEGER, URL : VARCHAR(100),Age : INTEGER,Email : VARCHAR(100),Gender: VARCHAR(10),Address : VARCHAR(300))

_Primary Key_

The only Candidate Key is (SessionID, URL), so we take it as Primary Key

_Constraints_

The attributes Age, Email, Gender and Address should not be null

_Functional Dependency_

As Member is a weak entity the Primary Key is SessionID, URL. Every member session will have URL associated with it.

## Guest
 
_Table Definition _

Guest(SessionID : INTEGER, URL : VARCHAR(100)

_Primary Key_

The only candidate key is (SessionID, URL), so we take it as Primary Key.

_Constraints_

The attributes should not be null

_Functional Dependency_

As Guest is a weak entity the Primary Key is SessionID, URL. Every guest session will have URL associated with it.

