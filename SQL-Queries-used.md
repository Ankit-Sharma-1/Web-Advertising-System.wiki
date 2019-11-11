# Selection and Projection
## Advertisers in the system
The administrator can get information about Advertisers in the system

SELECT * FROM advertiser
## Ads in the system
The administrator can get information about Ads in the system

_SELECT * FROM ad_

Advertisers can get information about their Ads

_SELECT * FROM ad WHERE AdvertiserID = 101_

## Partner Websites for Advertising
The administrator can get information about partner websites in the system

_SELECT * FROM website_

## Partner Website Changelog
The administrator can get information about partner websites associated with before change

_SELECT * FROM website_old_

This table is created to show implement trigger functionality discussed later

# Join operation
## Attributes of people clicking on Ads
The administrator can get demographic information of people clicking on the Ads. Only information about users who are members is captured.

_SELECT clicks.AdID, member.Age, member.Gender _
_FROM clicks LEFT OUTER JOIN member_
_ON clicks.SessionID = member.SessionID_
_WHERE Age is NOT NULL AND Gender is NOT NULL_

Advertisers can get demographic information of people clicking on the Ads

_SELECT clicks.AdID, member.Age, member.Gender _
_FROM clicks LEFT OUTER JOIN member_
_ON clicks.SessionID = member.SessionID_
_WHERE clicks.AdvertiserID = 101 AND  Age is NOT NULL AND Gender is NOT NULL_

## Generate Advertiser Bill 
Administrator and Advertisers can get information about the service cost based on the clicks and cost of each slot

Filter: Input Date Range

Getting Overall clicks and Total charges for a date range (Administrator Query)

_SELECT clicks.AdvertiserID, COUNT(ClickID) AS Total_Clicks,ROUND(SUM(SlotClickCost),2) AS Total_Cost, ROUND((COUNT(ClickID)/SUM(SlotClickCost)),2) AS Average_CPC_
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdvertiserID_

Getting Advertiser clicks and charges for a date range (Advertiser Query)

_SELECT COUNT(ClickID) AS Click_Count, ROUND(SUM(SlotClickCost),2) AS Total_Cost, ROUND((COUNT(ClickID)/SUM(SlotClickCost)),2) AS Average_CPC_
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON Ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' AND clicks.AdvertiserID = 101_
_GROUP BY clicks.AdvertiserID_

## Top Revenue generating Advertisers 

The administrator can get information about the top 5 revenue generating advertisers in a given time period

Filter: Input Date Range

_SELECT clicks.AdvertiserID, ROUND(SUM(SlotClickCost),2) AS Total_Cost _
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdvertiserID_
_ORDER BY Total_Cost DESC_
_LIMIT 5_

# Division operation
## Competitive Advertisers 

The administrator can have information about competitive advertisers, i.e. advertisers bidding on all slots

_SELECT AdvertiserID _
_FROM advertiser _
  _WHERE NOT EXISTS_
   _(SELECT webpage.SlotID_
    _FROM webpage _
    _WHERE NOT EXISTS_
    _(SELECT ad.SlotID_
     _FROM ad_
     _WHERE ad.SlotID = webpage.SlotID_
     _AND ad.AdvertiserID = advertiser.AdvertiserID))_

# Aggregation operation
## User gender distribution

The administrator can get information about gender distribution of people likely to click on the ads (Members only)

_SELECT Gender, COUNT(Gender) _
_FROM member _
_GROUP BY Gender_

## User age distribution by gender

The administrator can get information about age distribution of people by gender likely to click on the ads (Members only)

_SELECT Gender, MAX(Age) _
_FROM member _
_GROUP BY Gender_
_SELECT Gender, AVG(Age) _
_FROM member _
_GROUP BY Gender_
_SELECT Gender, MIN(Age) _
_FROM member _
_GROUP BY Gender_

## Age, Click and Revenue distribution across ad space

The administrator can get information about the distribution of age, clicks and revenue in ad space

_SELECT ad.SlotID, AVG(Age) AS Avg_Age, COUNT(ClickID) AS Total_Clicks, ROUND(SUM(SlotClickCost),2) AS Total_Revenue_
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID_
_LEFT OUTER JOIN member_
_ON clicks.SessionID = member. SessionID_
_GROUP BY ad. SlotID_

# Nested aggregation with group-by
## Clicks at Ad and Advertiser grain

Administrator and can get information about the number clicks/Ad and clicks/Advertiser for a date range
 
Attributes: Advertiser, AdID

Filter: Input Date Range
 
Getting information about clicks on an Ad for the current week

_CREATE VIEW ad_count_clicks(Click_Count) AS(_
_SELECT COUNT(ClickID) AS Click_Count _
_FROM clicks_
_WHERE Date >=  '2018-05-07’ AND Date <= ‘2018-05-13'_
_GROUP BY AdID)_

_SELECT AVG(Click_Count)_
_FROM ad_count_clicks_

_SELECT MAX(Click_Count)_
_FROM ad_count_clicks_

_SELECT MIN(Click_Count)_
_FROM ad_count_clicks_

Getting information about  clicks for Advertisers for the current week

_CREATE VIEW advertiser_count_clicks(Click_Count) AS(_
_SELECT COUNT(ClickID) AS Click_Count _
_FROM clicks_
_WHERE Date >=  '2018-05-07' AND Date <= '2018-05-13'_
_GROUP BY AdvertiserID)_

_SELECT AVG(Click_Count)_
_FROM advertiser_count_clicks_

_SELECT MAX(Click_Count)_
_FROM advertiser_count_clicks_

_SELECT MIN(Click_Count)_
_FROM advertiser_count_clicks_

## Revenue at Ad and Advertiser grain

The administrator can get information about the number revenue/Ad and revenue/Advertiser for a date range 

Attributes: Advertiser, AdID

Filter: Input Date Range

Getting information about revenue for an Ad for the current week

_CREATE VIEW ad_sum_revenue(Total_Cost) AS(_
_SELECT ROUND(SUM(SlotClickCost),2) AS Total_Cost _
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdID)_

_SELECT AVG(Total_Cost)_
_FROM ad_sum_revenue_

_SELECT MAX(Total_Cost)_
_FROM ad_sum_revenue_

_SELECT MIN(Total_Cost)_
_FROM ad_sum_revenue_

Getting information about  revenue for an Advertiser for the current week

_CREATE VIEW advertiser_sum_revenue(Total_Cost) AS(_
_SELECT ROUND(SUM(SlotClickCost),2) AS Total_Cost _
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdvertiserID)_

_SELECT AVG(Total_Cost)_
_FROM advertiser_sum_revenue_

_SELECT MAX(Total_Cost)_
_FROM advertiser_sum_revenue_

_SELECT MIN(Total_Cost)_
_FROM advertiser_sum_revenue_

## Average cost per click of Advertisers

The administrator can get information about the cost per click across advertisers

Attributes: Advertiser, AdID

Filter: Input Date Range 

_CREATE VIEW advertiser_cpc(CPC) AS(_
_SELECT ROUND(SUM(SlotClickCost)/COUNT(ClickID),2) AS CPC _
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdvertiserID)_

_SELECT AVG(CPC)_
_FROM advertiser_cpc_

_SELECT MAX(CPC)_
_FROM advertiser_cpc_

_SELECT MIN(CPC)_
_FROM advertiser_cpc_

## Advertiser bid across slots

The administrator can get information regarding number slots advertisers bid on

Aggregation methods: MIN, MAX, AVG

_CREATE VIEW advertiser_bid_slot(Bid_Slot)  AS(_
_SELECT COUNT(SlotID) AS Bid_Slot _
_FROM ad _
_GROUP BY ad.AdvertiserID)_

_SELECT AVG(Bid_Slot)_
_FROM advertiser_bid_slot_

_SELECT MAX(Bid_Slot)_
_FROM advertiser_bid_slot_

_SELECT MIN(Bid_Slot)_
_FROM advertiser_bid_slot_

## Advertiser performance across slots
Administrator can get information regarding number slots advertisers perform on

Aggregation methods: MIN, MAX, AVG

Filter: Input Date Range

_CREATE VIEW advertiser_performance_slot(Performing_Slot) AS(_
_SELECT COUNT(DISTINCT ad.SlotID ) AS Performing_Slot_
_FROM clicks LEFT OUTER JOIN ad _
_ON clicks.AdID = ad.AdID _
_LEFT OUTER JOIN webpage _
_ON ad.SlotID = webpage.SlotID _
_WHERE Date >= '2018-05-07' AND Date <= '2018-05-13' _
_GROUP BY clicks.AdvertiserID)_

_SELECT AVG(Performing_Slot)_
_FROM advertiser_performance_slot_

_SELECT MAX(Performing_Slot)_
_FROM advertiser_performance_slot_

_SELECT MIN(Performing_Slot)_
_FROM advertiser_performance_slot_

# Delete operation
## Delete Advertisers and Cascade
The administrator can delete Advertisers from Advertiser table. It cascades to Ad table.

_ALTER TABLE `ad`_
_ADD CONSTRAINT `ad_ibfk_3` _
_FOREIGN KEY (`AdvertiserID`) _
_REFERENCES `advertiser` (`AdvertiserID`) _
_ON DELETE CASCADE_
_DELETE FROM advertiser_
_WHERE AdvertiserID = 110_

## Delete non-performing Ads and don’t cascade
The administrator can delete Ads from Ad table. There is no cascade

_ALTER TABLE `ad`_
_ADD CONSTRAINT `ad_ibfk_3` _
_FOREIGN KEY (`AdvertiserID`) _
_REFERENCES `advertiser` (`AdvertiserID`) _
_ON DELETE CASCADE_
_DELETE FROM advertiser_
_WHERE AdvertiserID = 110_

## Delete Websites from the database after end of contract + Trigger

UofU can website urls of websites with whom advertising contract has ended
_DELETE FROM website _
_WHERE URL = ‘http://www.uq.au’_

Trigger to record the previous partnership state in website old

_CREATE TRIGGER ` recordchange ` _
_BEFORE DELETE ON `website` _
_FOR EACH ROW_
_INSERT INTO website_old(URL) _
_SELECT * FROM website _

# Update operation
## Update Member attributes

UofU would like to change gender of member

Add check constraint

_ALTER TABLE member_
_ADD CHECK (Gender IN ('M','F'));_

Update value

_UPDATE member_
_SET Gender = '$gender'_
_WHERE SessionID = '$sessionid'_

View after update

_SELECT SessionID, Gender FROM member_
