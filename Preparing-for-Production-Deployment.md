AMPA has a number of configuration options that by default have a value that is optimal during development of the mobile application. Once you are ready for creating a production release of your application you should change these settings as explained below.

###Encrypting the SQLite Database
To encrypt the SQLite database, change the `db.encryption` property in `mobile-persistence-config.properties` to true:

    db.encryption=true

###Disabling Logging of Web Service Calls
By default, AMPA logs every REST call in the SQLite database, so you can easily inspect the request and response details of every REST call during development. To switch off this logging, go to `persistence-mapping.xml`, and change the value of property **logWebServiceCalls** on the top-level **mobileObjectPersistence** element to false:

    <mobileObjectPersistence xmlns="http://www.oracle.com/ateam/mobile/persistenceMapping" logWebServiceCalls="false">

###Hiding Web Service Invocation Errors 
You typically do not want to expose you mobile users to low-level error messages returned by the server. To prevent display of these errors, you should set property **showWebServiceInvocationErrors** to false on every crudServiceClass element in persistence-mapping.xml:

Alternatively, you can use the [[Runtime Options|Setting Runtime Options]] panel in the [[Edit Persistence Mapping|Modifying Persistence Mappings]] wizard to change this property for each data object.

###Preventing Excessive Log Messages
During development you might have changed log levels to INFO or even FINEST. To prevent excessive logging change all log levels to SEVERE in `logging.properties` file.