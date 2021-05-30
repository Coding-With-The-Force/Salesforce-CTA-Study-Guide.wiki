# IAM Terms

This section will cover all of the important IAM terms that you should be familiar with for the CTA Board.

### What is IAM?

IAM or Identity and Access Management is the process of defining the tools, processes, monitoring and governance to leverage in order to grant internal and external users access to a system. For external users IAM is sometimes referenced as CIAM (Customer Identity and Access Management).

---

### The key elements of an IAM Solution

1) _**An Identity Repository**_ - A place or system that keeps the personal details of each user. (Something like an [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol) or [AD](https://en.wikipedia.org/wiki/Active_Directory))  
2) **_A Management Toolbox_** - To manage, edit, add, and delete the data in the identity repo. (Something like [Okta](https://www.okta.com/?utm_campaign=search_google_amer_us_ao_it_branded-okta_exact&utm_source=google&utm_medium=cpc&utm_term=okta&utm_page={url}&gclid=Cj0KCQjw78yFBhCZARIsAOxgSx2-msppSxu-cpO0QgJlqtpFZFUFBCMjEreP3gWGVOuaNXOzSywm2wkaArlgEALw_wcB))   
3) **_A Monitoring Platform_** - A continuous monitoring solution to log user activities and storing it in an audit log (Something like [Salesforce Shield Event Monitoring](https://trailhead.salesforce.com/en/content/learn/modules/event_monitoring/event_monitoring_intro).  
4) _**A Policy Enforcer**_ - To regulate and enforce the users access in the system.  

---

### Key IAM Terms

**_Identity_** - This is pretty straightforward. Identity if the unique identifier you use to identify a user in your system. Typically this is some kind of unique key like an employee id, a user name or an email. The users identity should determine who they are in the system and the rights they have as a user in the system.  

**_Authentication_** - Authentication is the act of verifying a user is who they say they are. This is normally done by having the user enter a password but it could include things like having the user use an id card, fingerprint scan, facial recognition scan, etc.  

**_Authorization_** -  Authorization is what happens after a user has been authenticated. It is the act of determining what rights a user has in a given system (Can they access Opportunities, Cases, fields on specific objects, etc). It is critical to ensure you design authorization rights with the [principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege) in mind, not just for the CTA Board, but in general.  

**_Identity Store_** - This is a database or system that is used to hold information about the users that a system is using. This information could be emails, name, numbers, etc as well as the information necessary to authenticate a user. This is typically something like an LDAP or Microsoft Active Directory (both linked above). 

---

### Common IAM Standards

---

### The Key Authentication Flows for Each Standard