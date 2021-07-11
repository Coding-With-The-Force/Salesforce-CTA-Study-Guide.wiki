# Integration Patterns 

### Integration Styles

**_File Transfer_** - The File Transfer integration style is pretty simple, basically one application produces a file, a subsequent system(s) will pick up that file, transform the data and then load it into its system. Sometimes this integration style is challenging due to the fact that some systems cannot produce files in a standard format like JSON or XML, especially older legacy systems. There are also other drawbacks to this approach, such as timing and the fact that it's a snapshot of data in a system at a specific moment in time. In most scenarios it isn't a great idea to use this technique as it cannot hold up to current consumer expectations for receiving their data. That said there are still a one decent scenario for using this approach, replicating data from one system to another for reporting purposes when a system does not support API's and doesn't grant you access to it's data via any other forms.  

**_Unified Data Store_** - This integration style basically has multiple applications rely on a single common database that they all interact with. In today's world this approach isn't really used and likely shouldn't be used, but there are places experimenting with it again due to the concept of data lakes. The problem with this approach is the dependencies between the applications and the unified database, it can also easily create bottlenecks and can be a very expensive solution since many applications are not inherently built to work with a database outside of their own.  

**_Remote Procedure Invocation_** - Remote Procedure Invocation or RPI is a style that is used when you want to call a specific piece of logic housed in another system. Say you have two systems and system A is responsible for leads for new franchises and system B is responsible for generating and sending those leads documentation on how to become a franchise if they are qualified. System A would reach out to System B and just call the exposed method for generating and sending the documentation for those leads. This is most often done via web services.  

**_Messaging_** - Messaging is an asynchronous integration style where two or more systems are tied together via a message bus, which has channels (virtual pipes) that connect the message sender to the message receiver. It uses message routers to determine how to navigate through the channels to deliver the message to the right receiving system. In this style the systems sending and receiving do not have to be up at the same moment in time, also due to the asynchronous nature of this integration style it lends itself to both scalability and flexibility. 

---

### Integration Patterns

https://resources.docs.salesforce.com/sfdc/pdf/integration_patterns_and_practices.pdf

---

### Integration Tools