# A-Team Mobile Persistence Accelerator 12.1.3.1 - Release Notes
Release: 12.1.3.1.20  
January 2015

## Compatibility
This release has been tested with Oracle MAF release 2.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/maf210certmatrix-2407600.html). 

## Migrating a MAF 2.0 Application
If you want to migrate an existing MAF 2.0 project that used a previous MAF 2.0 build of the A-Team Mobile Persistence Accelerator (AMPA), then follow these steps:
* Open your project in JDeveloper instance with MAF 2.1 installed. You will be prompted to migrate the project to MAF 2.1. 
* Perform additional MAF 2.1 migration steps if needed. Check out the section [Migrating Your Application to MAF 2.1.0](http://docs.oracle.com/middleware/maf210/mobile/install/mafig_migrate.htm#MAFIG112) in the MAF installation guide for more information.
* Add library "A-Team Mobile Persistence Runtime MAF 2.0" to both the ApplicationController and ViewController projects.
* Replace the application-level `DataSynchFeature.jar` library with `DataSynchFeatureMAF20.jar`. You can do this through the JDeveloper menu: Application -> Application Properties -> Libraries and Classpath. Both jar files are located in the same directory: `jdev_home/jdev/extensions/oracle.ateam.mobile.persistence`. If you don't have this application-level library defined, you are not using the reusable datasync feature and you can skip this step.

With these steps you will be able to run your application using MAF 2.1 and AMPA 12.1.3.1.x. However, take note of the following:
* the "A-Team Mobile Persistence Runtime" library contains new packages `oracle.ateam.sample.mobile.v2.persistence` and  `oracle.ateam.sample.mobile.v2.security`. These new packages contain all the new classes that use JDK 1.8 constructs like generics and lambdas. The names of the classes are the same as in the old `oracle.ateam.sample.mobile.persistence` and  `oracle.ateam.sample.mobile.security` packages, so to avoid confusion when creating new MAF 2.1 projects from scratch, these old packages are not included in the standard runtime library. That's why you have added the "A-Team Mobile Persistence Runtime MAF 2.0" library above. This library only contains the old persistence and security packages that use JDK 1.4 coding style. **You should not mix and match classes from the old and the new (v2) packages**, this will cause errors and unexpected behavior.    
* The new AMPA release for MAF 2.1 uses a new structure of the persistence mapping XML file, and the name of the file has also changed from `persistenceMapping.xml` to `persistence-mapping.xml`. The classes in the old persistence and security packages will still read the old `persistenceMapping.xml` file. If you run one of the Business Objects wizards in a projected migrated from MAF 2.0, then it will continue to add mappings to the old mapping file, and it will generate business objects and service classes that still extend from the classes in the old MAF 2.0 persistence package and use JDK 1.4 coding style. 
* The new features that provide code insight in the persistence mapping XML file, and that make the business objects wizards re-entrant only work for the new `persistence-mapping.xml` file. In other words, **the business objects wizard are not re-entrant in applications migrated from MAF 2.0.**
  
## Bug Fixes and Enhancements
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