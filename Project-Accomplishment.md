The final accomplishment is creating a “Performance Monitoring Website” for a company UofU involved in web advertising.

## About Database

Our domain was website advertising and we thought it would be interesting to come with database design for the same.
We came up with an exhaustive E/R model to capture various stakeholders and processes involved in web advertising. It had ISA relationships, weak entities and multiple types of cardinalities and participation constraint 

Next, we translated it to Relational model and SQL tables in the process implementing key constraints, integrity constraints and Referential Integrity constraints. 
After that, we spent a significant amount of time populating tables with realistic data to get a feel and coming with queries to answer Business relevant questions.

We are proud of having two classes of users: Administrator and Advertiser. For Administrator, we created SQL queries to monitor the health of the system and empowering it to do basic housekeeping operations. The 10 Advertisers can get information about their Ads and their performance. More information about data they can get is captured in the section below.


## About Graphical interface

The website enables the Administrator to get the following information:
* Ads, Advertisers and Partner Websites in the system
* Attributes of users clicking on Ads
* Advertiser billing details
* Top revenue-generating Advertisers
* Competitive Advertisers
* Gender distribution of people likely to click on the ads
* Age distribution of people likely to click on the ads
* User age, click and revenue distribution across ad space
* Clicks at Ad and Advertiser grain
* Revenue at Ad and Advertiser grain
* Average Cost per Click across advertisers
* Slots Advertisers bid on
* Slots Advertisers perform on


Additionally, the Administrator can perform the following DML operations
* Update Member Attributes
* Delete Ads, Advertisers and Partner Website data


Advertisers can get the following information
* Their ads in the system
* Attributes of users clicking on their system
* Performance of their Ads


In conclusion, the project accomplishment was tackling a real-world problem while encapsulating the majority of the course concepts.
