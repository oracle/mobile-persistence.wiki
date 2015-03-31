# A-Team Mobile Persistence Accelerator 12.1.3.2 - Release Notes
Release: 12.1.3.2.30  
April 2015

## Compatibility
This release has been tested with Oracle MAF releases 2.1 and 2.1.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/maf211certmatrix-2487983.html). 

## Main New Features
This release includes the following main new features
* **RAML Support**: The REST wizard to create MAF persistence layer now includes an option to specify a RAML document to discover the data objects and their service classes with CRUD functionality that need to be generated.
* **Automatic Invocation of getCanonical Resource**: Added ability to automatically invoke "getCanonical" resource by specifying a triggering attribute in the REST wizard to create persistence layer. If the triggering attribute is specified, AMPA will generate code in the getter method of this attribute to invoke the getCanonical method. This way UI developers no longer have to worry about invoking the getCanonical method when navigating from a list view to a more detailed form view, the method call is now handled transparently within the model layer. By default, the getCanonical method is now executed in the background and the UI will be refreshed once the REST response has been processed.

  
## All Bug Fixes and Enhancements
Component | Description | Fixed In
--- | --- | ---
Designtime | UI Generator should add refresh icon that spins when data is read/written in background  | 12.1.3.1.20
Runtime | Add support for boolean flag that indicates whether a background task is running | 12.1.3.1.20
Runtime | Leverage Java 8: Use Generics and typed lists instead of arrays for entity lists | 12.1.3.1.20
Designtime | Provide code insight support for persistence mappping XML | 12.1.3.1.20
Designtime | Provide XML Schema for persistence mappping XML | 12.1.3.1.20
Designtime | Make business object wizards re-entrant | 12.1.3.1.20
Runtime | Added ability to fetch response header parameters from last REST call | 12.1.3.0.57
Runtime | Enhanced error handling when making REST calls to ease customization | 12.1.3.0.57
Runtime | Fixed issue where REST query string was not appended to non-GET requests | 12.1.3.0.57
Runtime | Added support for fetching child collections in background | 12.1.3.0.57
Runtime | Allow remote persistence managers to be null (not set) in persistenceMapping.xml | 12.1.3.0.56
Designtime | The DataSynchFeature.jar was added as application library with the wrong path | 12.1.3.0.56
Runtime | Calling getCanonical method from attribute getter method results in endless loop | 12.1.3.0.56
Runtime | UI was not refreshed correctly when primary key was changed server-side | 12.1.3.0.56