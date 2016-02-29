# Overview of Development Process

When developing mobile applications with Mobile Application Framework (MAF) and the A-Team Mobile Persistence Accelerator (AMPA), we typically distinguish the following main tasks in the development process:

## Create a Mock-Up of the Mobile User Interface
Everything starts with a visual design of the mobile app. Once this design is in place, you know what data you need to consume on which page and which data you want to modify, which allows you to optimize the design of the RESTful services that will deliver this data.

## Create a Mobile-Optimized API of RESTful Web Services
To build functional and performant mobile apps, the back-end data services need to be optimized for mobile consumption. RESTful web services using JSON as payload format are widely considered as the best architectural choice for integration between mobile apps and back-end systems. At the same time, many existing enterprise back-end systems provide a SOAP-based web service application programming interface (API). So, you might be tempted to start consuming these existing SOAP services in your MAF application. We strongly recommend to avoid the consumption of SOAP web services in your mobile application, mainly because of performance reasons. This [performance study](http://www.ateam-oracle.com/performance-study-rest-vs-soap-for-mobile-applications/) shows that SOAP services can be up to 33x times slower than REST-JSON devices when using older mobile devices. 
Even when your backend application API's are exposed through RESTful services, it is still a good idea to add a so-called mobile backend layer where you transform and shape these service to optimize them for consumption in your mobile application. A mobile backend layer exposing mobile-optimized REST endpoints has significant advantages:
* Application development will go faster since the REST resources and payload data structures match the screen design
* Application performance will be because the amount of REST calls is minimized based on the screen design, and because only the data that is really needed for each screen is sent over the wire
* Application CPU usage will be lower (and battery life will be longer) as no complex processing is needed on the device, this is all delegated to the mobile backend layer.

There are various ways to create a mobile backend, Oracle's Mobile Cloud Service (MCS) is the most comprehensive solution, including services for analytics, push notifications, file storage and security. Oracle Service Bus (OSB) can also be used to create mobile-optimized API's that are hosted on-premise.
Oracle A-Team has written article series on creating such API's for both MCS and OSB:
* [Creating a Mobile-Optimized REST API Using Oracle Mobile Cloud Service](http://www.ateam-oracle.com/creating-a-mobile-optimized-rest-api-using-oracle-mobile-cloud-service-part-1-api-design/)
* [Creating a Mobile-Optimized REST API Using Oracle Service Bus](http://www.ateam-oracle.com/creating-a-mobile-optimized-rest-api-using-oracle-service-bus-part-1/)


 