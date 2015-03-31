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
* **Automatic Invocation of getCanonical Resource**: Added ability to automatically invoke "getCanonical" resource by specifying a triggering attribute in the REST wizard to create persistence layer. If the triggering attribute is specified, AMPA will generate code in the getter method of this attribute to invoke the getCanonical method. This way UI developers no longer have to worry about invoking the getCanonical method when navigating from a list view to a more detailed form view, the method call is now handled transparently within the model layer. By default, the getCanonical method is now executed in the background and the UI will be refreshed once the REST response has been processed.
* **Support for Custom Resources in REST Wizard**: In addition to CRUD resources, you can now also specify custom resources in the REST wizard. AMPA will generate a corresponding method in your service class for each custom resource and will take care of the low-level code required to invoke the REST resource.
* **Support for Logging REST Calls**: A new property `logWebServiceCalls `is available on the root `mobileObjectPersistence `element of the persistence-mapping.xml. This property is set to true for new applications. A reusable feature is also provided that allows you to view all the details of the rest call, including the request headers, request payload, response payload and response time in milliseconds. When using the AMPA User Interface Generator to generate a default user interface, this reusable feature is automatically added to your application so you can immediately inspect all the details about the REST calls that have been made without a need to dive into the log files or switching to debug mode. If you are only interested in the REST call response time, you can set property `showWebServiceTimings` on the `mobileObjectPersistence `element of the persistence-mapping.xmlto true, this will show a popup with the duration of the REST call, and is something you obviously will only use during development.
  
## All Bug Fixes and Enhancements in This Release
Component | Description | Fixed In
--- | --- | ---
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
