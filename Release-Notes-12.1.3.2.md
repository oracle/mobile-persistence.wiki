# A-Team Mobile Persistence Accelerator 12.1.3.2 - Release Notes
Release: 12.1.3.2.30  
April 2015

## Compatibility
This release has been tested with Oracle MAF releases 2.1 and 2.1.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/maf211certmatrix-2487983.html). 

## Main New Features
This release includes the following main new features
* **RAML Support**: The REST wizard to create MAF persistence layer now includes an option to specify a RAML document to discover the data objects and their service classes with CRUD functionality that need to be generated. 
RAML is an emerging standard for modeling and documenting RESTful API's and by specifying a RAML document in the REST wizard most of the wizard pages are pre-filled for you.
* **Support for Logging REST Calls**: A new property `logWebServiceCalls `is available on the root `mobileObjectPersistence `element of the persistence-mapping.xml. This property is set to true for new applications. A reusable feature is also provided that allows you to view all the details of the rest call, including the request headers, request payload, response payload and response time in milliseconds. When using the AMPA User Interface Generator to generate a default user interface, this reusable feature is automatically added to your application so you can immediately inspect all the details about the REST calls that have been made without a need to dive into the log files or switching to debug mode. If you are not using the MAF User Interface Generator, you can manualy add the reusable feature by first adding the WebServiceCallsFeature.jar file, located in `[jdevhome]/jdev/extensions/oracle.ateam.mobile.persistence`, as an application-level library: go to Application Properties, click on  Libraries and Classpath  and add the aforementioned jar file. Now you can go to your maf-application.xml and add the feature with id `oracle.ateam.sample.mobile.wscalls`.
If you are only interested in the REST call response time, you can set property `showWebServiceTimings` on the `mobileObjectPersistence `element of the persistence-mapping.xmlto true, this will show a popup with the duration of the REST call, and is something you obviously will only use during development.
* **Easy Editing of Persistence Mappings**: A new visual editor is provided that allows you to edit existing data object mappings. The editor can be invoked by right-mouse-clicking on any file in your MAF application and then choosing **Edit Persistence Mapping** from the popup menu. This editor is basically a simplified version of the REST wizard. You will run the REST wizard if you need to add new data objects to your application.
* **Automatic Invocation of getCanonical Resource**: Added ability to automatically invoke "getCanonical" resource by specifying a triggering attribute in the REST wizard to create persistence layer. If the triggering attribute is specified, AMPA will generate code in the getter method of this attribute to invoke the getCanonical method. This way UI developers no longer have to worry about invoking the getCanonical method when navigating from a list view to a more detailed form view, the method call is now handled transparently within the model layer. By default, the getCanonical method is now executed in the background and the UI will be refreshed once the REST response has been processed.
* **Support for Custom Resources in REST Wizard**: In addition to CRUD resources, you can now also specify custom resources in the REST wizard. AMPA will generate a corresponding method in your service class for each custom resource and will take care of the low-level code required to invoke the REST resource.

## Migrating AMPA 12.1.3.1 applications to 12.1.3.2
There are no migration steps involved when you start using AMPA 12.1.3.2 with existing MAF apps that have been developed with AMPA 12.1.3.1. However, if you want to leverage the new feature to log REST calls, you need to do the following:
* Add the following snippet to your SQL DDLfile, located in META-INF folder of your ApplicationController project:

`CREATE TABLE WEB_SERVICE_CALL `
`(`
      `ID NUMERIC  NOT NULL,`
      `CONNECTION VARCHAR ,`
      `REQUEST VARCHAR ,`
      `METHOD VARCHAR ,`
      `REQUEST_HEADERS VARCHAR ,`
      `DURATION NUMERIC ,`
      `REQUEST_PAYLOAD VARCHAR ,`
      `RESPONSE_PAYLOAD VARCHAR ,`
      `ERROR_MESSAGE VARCHAR ,`
      `TIMESTAMP DATE ,`
    `CONSTRAINT WEB_SERVICE_CALL_PK PRIMARY KEY(ID)`
`);`

* Add the following snippet to your persistence-mapping.xml file, located in META-INF folder of your ApplicationController project:

`   <classMappingDescriptor className="oracle.ateam.sample.mobile.logging.WebServiceCall" persisted="true" orderBy="TIMESTAMP desc">`
      `<crudServiceClass className="oracle.ateam.sample.mobile.logging.WebServiceCallService" autoIncrementPrimaryKey="true" localPersistenceManager="oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager" remoteReadInBackground="false" remoteWriteInBackground="false" showWebServiceInvocationErrors="false" autoQuery="true" enableOfflineTransactions="false"/>`
      `<table name="WEB_SERVICE_CALL">`
         `<primaryKeyColumn name="ID"/>`
      `</table>`
      `<attributeMappings>`
         `<directMapping attributeName="id" payloadAttributeName="id" columnName="ID" columnDataType="NUMERIC" required="true" persisted="true" javaType="java.lang.Integer" keyAttribute="true"/>`
         `<directMapping attributeName="connection" payloadAttributeName="connection" columnName="CONNECTION" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="request" payloadAttributeName="request" columnName="REQUEST" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="method" payloadAttributeName="method" columnName="METHOD" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="requestHeaders" payloadAttributeName="requestHeaders" columnName="REQUEST_HEADERS" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="duration" payloadAttributeName="duration" columnName="DURATION" columnDataType="NUMERIC" required="false" persisted="true" javaType="java.lang.Integer" keyAttribute="false"/>`
         `<directMapping attributeName="requestPayload" payloadAttributeName="requestPayload" columnName="REQUEST_PAYLOAD" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="responsePayload" payloadAttributeName="responsePayload" columnName="RESPONSE_PAYLOAD" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="errorMessage" payloadAttributeName="errorMessage" columnName="ERROR_MESSAGE" columnDataType="VARCHAR" required="false" persisted="true" javaType="java.lang.String" keyAttribute="false"/>`
         `<directMapping attributeName="timestamp" payloadAttributeName="timestamp" columnName="TIMESTAMP" columnDataType="DATE" required="false" persisted="true" javaType="java.util.Date" keyAttribute="false"/>`
      `</attributeMappings>`
      `<methods/>`
   `</classMappingDescriptor>`

* In the same persistence-mapping.xml file, set property `logWebServiceCalls `on root element `mobileObjectPersistence `to true.
  
## All Bug Fixes and Enhancements in This Release
Component | Description | Fixed In
--- | --- | ---
Runtime | Saving parent entity with new child entities twice causes primary key exists error | 12.1.3.2.30
Designtime | Cannot set sort order / date format on child data objects without service class  | 12.1.3.2.30
Designtime | Add option to REST wizard to specify getCanonical triggering attribute  | 12.1.3.2.30
Designtime | Cannot set sort order / date format on child data objects without service class  | 12.1.3.2.30
Designtime | There is no check whether data Object and attribute names are valid in Java | 12.1.3.2.30
Designtime | Add ability to merge multiple "discovery" resources in one data object | 12.1.3.2.30
Designtime | Value provider not set correctly for existing findInParent resource parameters | 12.1.3.2.30
Designtime | Add support defining custom resources | 12.1.3.2.30
Runtime| Time component is lost with datetime attributes | 12.1.3.2.30
Designtime | Add ability to set dateFormat at attribute level | 12.1.3.2.30
Runtime| UI does not refresh correctly when form layout is used | 12.1.3.2.30
Runtime| Add support for executing getCanonical in background | 12.1.3.2.30
Runtime| Local child rows should be deleted when findAllInParent method has property deleteLocalRows set to true | 12.1.3.2.30
Runtime| Add ability to show web service call duration in a popup for easier performance testing | 12.1.3.2.30
Runtime| FindAllInParent resource should be executed in background by default | 12.1.3.2.30