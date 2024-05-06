### Setting up a User for Field Service Lightning

After purchasing Field Service Lightning and enabling it in Salesforce (via Setup -> Field Service Settings), you only need to check the "Service Cloud User" and "Knowledge User" checkboxes on most users that will be accessing your Field Service System. However, there are some exceptions here:  

1) **Field Service Dispatcher** - If a user needs access to the FSL Dispatcher console, they will need to have this permission set license given to them to grant them access.  
   
2) **Field Service Scheduling** - This allows a user to be shown on the dispatcher console Gantt chart. So if you need a field tech (or someone similar) to show up there, then they will need this license.  

3) **Field Service Mobile** - Any resource that needs access to the special Salesforce Field Service Mobile app will need this license applied to them.   