# A-Team Mobile Persistence Accelerator 12.1.3 - Release Notes
Release: 12.1.3.1.20  
January 2015

## Compatibility
This release has been tested with Oracle MAF release 2.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/mafcertification-2218073.html). 

## Migrating from previous AMPA release for MAF 2.0
If you want to migrate an existing MAF 2.0 project that used a previous MAF 2.0 build of the A-Team Mobile Persistence Accelerator (AMPA), then follow these steps:
* Open your project in JDeveloper instance with MAF 2.1 installed. You will be prompted to migrate the project to MAF 2.1. 
* Perform additional MAF 2.1 migration steps if needed. Check out the section [Migrating Your Application to MAF 2.1.0](http://docs.oracle.com/middleware/maf210/mobile/install/mafig_migrate.htm#MAFIG112) in the MAF installation guide for more information.
* Add library "A-Team Mobile Persistence Runtime MAF 2.0" to both the ApplicationController and ViewController projects.
* Replace the application-level DataSynchFeature.jar library with DataSynchFeatureMAF20.jar. You can do this through the JDeveloper menu: Application -> Application Properties -> Libraries and Classpath. Both jar files are located in the same directory: jdev_home/jdev/extensions/oracle.mobile.persistence
  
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
