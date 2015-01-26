# A-Team Mobile Persistence Accelerator 12.1.3 - Release Notes
Release: 12.1.3.1.20  
January 2015

## Compatibility
This release has been tested with Oracle MAF releases 2.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/mafcertification-2218073.html). 

## Bug Fixes and Enhancements
Component | Description | Fixed In
--- | --- | ---
Designtime | UI Generator should add refresh icon that spins when data is read/written in background  | 12.1.3.1.20
Runtime | Add support for boolean flag that indicates whether a background task is running | 12.1.3.1.20
Runtime | Leverage Java 8: Use Generics and types lists instead of arrays for entity lists | 12.1.3.1.20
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
