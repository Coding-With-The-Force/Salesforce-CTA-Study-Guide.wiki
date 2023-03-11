### What is Sales Cloud

Sales Cloud is really Salesforce's core product, and it will absolutely be included in your CTA scenarios, so you MUST know its functionality inside and out. Its primary focus is streamlining the sales process for Sales reps as well as some functionality via the campaign object that is commonly utilized by marketing teams to track marketing events and campaigns. We will go over each object, what it's used for as well as the major OOTB config features for marketing cloud (like lead conversion, enterprise territory management and sales forecasting) below.

***

### Core Sales Cloud Objects ERD (Entity Relationship Diagram)

![Core Sales Cloud Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-overview-data-model.png?raw=true)  

### Core Sales Cloud Object Guide

Below is a list of every object related to sales cloud functionality, why and when it should be used, what its OOTB relationships are, how much data is stored per record, OOTB ways to share records for the object, and the licenses required to use it without significant custom builds.

**_Account Object Overview:_** 

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:** 

**Sharing Options:** 

***

**_Contact Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:**

**Sharing Options:** 

***

**_Person Account Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:**

**Sharing Options:** 

***

**_Opportunity Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:** 

**Sharing Options:**

***

**_Product Object Overview:_** 

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:** 

**Sharing Options:**

***

**_Campaign Object Overview:_** Campaigns are built for and represent marketing campaigns, shows, promotions, webinars, events, etc. It allows you to track the cost of the event, the opportunities generated from that event, the people who went to that marketing event, leads generated from that event, etc. You can also use the parent campaign functionality for large campaigns that have multiple events attached to them (for instance a tradeshow that has 10 webinars and 20 promotional emails and 5 shows) to get visibility into the profitability of the entire marketing campaign.

**Record Storage:** Campaign is an object that is unique in that **it uses 8kb of storage per record** instead of the typical 2kb that most object records take up.  

**License Requirements:** Campaigns are accessible to the **Sales, Service and Partner Licensed** Salesforce users.

**Required Fields:** Name

**OOTB Lookups:** 

**Sharing Options:**

***

**_Asset -_** An asset represents an item of commercial value that a customer (account or a contact with an associated account) has purchased. Basically anything on of your consumers now actually owns and is relevant for you to track should be housed in this table. 

**Asset is an object that is accessible via both Sales, Service, CC, CC+, and Partner license types.** It is NOT available for SF Platform licenses. 

**Required Fields:** Name, AccountId OR ContactId (but the contact must have an associated account record)

**OOTB Lookups:** 

**Sharing Options:**

***

### Price Book Objects

![Price Book Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-product-price-book-data-model.png?raw=true)  

***

### Opportunity Forecasting Objects  

![Opportunity Forecasting Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-opportunity-forecasting-data-model.png?raw=true)


### Enterprise Territory Management Objects  

![Enterprise Territory Management Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-territory-management-data-model.png?raw=true) 