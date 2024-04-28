### Why Care About Consent and What Info To Capture for Consent  

We care about consent because we must abide by federal regulations (such as GDPR) around the world that give customers control over how their data is handled by businesses (and just because it's the right thing to do).  

The information we need to capture for consent management is:  
1) The Individual (contact, lead, user etc)  
2) The Data Use Purpose (Why we need the data we are capturing)  
3) The Contact Point Type (Email, Address, Phone, etc)  
4) The Capture Source (where we captured the data)  
5) Effective From & Expiration (How long we would store that data)  

***
### Core Salesforce Privacy and Consent Management  

**The Consent Management Objects**  

1) Individual - A way to provide a single view/golden record to link together all Contact, Person Account, Lead, User, and Employee records that represent someone in your system. The individual object then uses other consent mgmt objects to determine what points of contact they have approved for you to communicate with them.  

2) Contact Point Type Consent - An object 


***

**Consent Capture Managed App**  
There is a free Salesforce Labs Consent Management App called Consent Capture that can be [found here](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000FMiVQUA1). It will allow you to place an easy to use (and customizable), prebuilt flow to capture consent related information.  


***

**Consent API**  

The Salesforce Consent API gives you the ability to track consent information across all objects that relate to consent management (Lead, Contact, Person Account, User, Individual, Contact Point, Contact Point Consent, Contact point type consent, Authorization form consent) in a single call. It can also be used to find duplicate users, contacts, leads, individuals, etc to allow you to easily link all these records to a parent Individual object. You can even find information for multiple emails or records in a single call.  

More information on the Consent API here: [Consent API Info](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_consent_action.htm)

*** 

**Consent Event Stream**  

There is a special Consent Message Handler on the Salesforce Streaming API that wraps all consent objects into a single event (Lead, Contact, Person Account, User, Individual, Contact Point, Contact Point Consent, Contact point type consent, Authorization form consent). 



[Consent Management Overview Video](https://youtu.be/iBod-OOf4Zg?si=pQ0phxONM4MKqK49)

***
### Marketing Cloud Privacy and Consent Management