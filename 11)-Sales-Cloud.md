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

**OOTB Objects That Have Lookups To Account:** 

**Sharing Options:** 

***

**_Contact Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:**

**OOTB Objects That Have Lookups To Contact:** 

**Sharing Options:** 

***

**_Person Account Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:**

**OOTB Objects That Have Lookups To Person Account:** 

**Sharing Options:** 

***

**_Opportunity Object Overview:_**  

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:** 

**OOTB Objects That Have Lookups To Opportunity:** 

**Sharing Options:**

***

**_Product Object Overview:_** 

**Record Storage:**  

**License Requirements:**

**Required Fields:**

**OOTB Lookups:**

**OOTB Objects That Have Lookups To Product:**  

**Sharing Options:**

***

**_Campaign Object Overview:_** Campaigns are built for and represent marketing campaigns, shows, promotions, webinars, events, etc. It allows you to track the cost of the event, the opportunities generated from that event, the people who went to that marketing event, leads generated from that event, etc. You can also use the parent campaign functionality for large campaigns that have multiple events attached to them (for instance a tradeshow that has 10 webinars and 20 promotional emails and 5 shows) to get visibility into the profitability of the entire marketing campaign.

**Record Storage:** Campaign is an object that is unique in that **it uses 8kb of storage per record** instead of the typical 2kb that most object records take up.  

**License Requirements:** Campaigns are accessible to the **Sales, Service and Partner Licensed** Salesforce users.

**Required Fields:** Name

**OOTB Lookups:** 

**OOTB Objects That Have Lookups To Campaign:** 

**Sharing Options:**

***

**_Asset -_** An asset represents an item of commercial value that a customer (account or a contact with an associated account) has purchased. Basically anything on of your consumers now actually owns and is relevant for you to track should be housed in this table.

**Record Storage:** The Asset object is sometimes referred to as a magic object because it DOES NOT COUNT AGAINST STORAGE AT ALL! That's right, it takes up 0kb of storage to store asset records... wyld. There is no documentation over this, I was informed by Johann Furmann, could only find this [idea post](https://ideas.salesforce.com/s/idea/a0B8W00000GdpGKUAZ/salesforce-tips-tricks-data-storage) discussing it and tested it myself. Turns out, it's true lol.

**License Requirements:** Asset is an object that is accessible via both Sales, Service, CC, CC+, and Partner license types. It is NOT available for SF Platform licenses. 

**Required Fields:** Name, AccountId OR ContactId (but the contact must have an associated account record)

**OOTB Lookups:** 
1) **_ParentId_** - Used if there is a parent asset (for instance you have a headset that came with a computer).   
2) **_Product2Id_** - Used optionally if a product is associated with the asset.   
3) **_AccountId (required if ContactId not filled out)_** - used to determine the account the asset is owned by.  
4) **_ContactId (required if AccountId not filled out)_** - Used to determine the contact the asset is owned by.  
5) **_RootAssetId_** - Used to determine the absolute parent of an asset (for instance if the asset is 3 levels deep in the asset parent chain it shows the top level asset).

**OOTB Objects That Have Lookups To Asset:**   
1) Case  
2) Work Order  
3) Work Order Line Items
4) Contract Line Items (requires engagement management being enabled)  
5) Entitlements (requires engagement management being enabled)  
6) Locations (Only relevant for Field Service Lightning)

**Sharing Options:** Asset has the ability in the OWD to be controlled by parent (contact or account id) or be public read, public read/write, or private, but ONLY if Asset Sharing is enabled in Asset settings in setup. If it's not enabled than access can only be determined by parent object records. Assets are now what's referred to as a full object (can control its object and field level access in profiles).  

***

### Price Book Objects

![Price Book Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-product-price-book-data-model.png?raw=true)  

***

### Opportunity Forecasting Objects  

![Opportunity Forecasting Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-opportunity-forecasting-data-model.png?raw=true)


### Enterprise Territory Management Objects  

![Enterprise Territory Management Objects ERD](https://github.com/Coding-With-The-Force/Salesforce-CTA-Study-Guide/blob/main/CTA_OOTB_Object_ERDs/sales-cloud-territory-management-data-model.png?raw=true) 