# A-Team Mobile Persistence Accelerator 12.1.3.2 - Release Notes
Release: 12.1.3.2.32  
July 2015

## Compatibility
This release has been tested with Oracle MAF releases 2.1.2 and 2.1.1. It will NOT work with MAF 2.0.
For compatibility of Oracle MAF with Android and iOS and XCode versions, check the [Oracle Mobile Application Framework Certification Matrix](http://www.oracle.com/technetwork/developer-tools/maf/documentation/maf211certmatrix-2487983.html). 

## Main New Features
This is mainly a bug fix release, see list below for issues fixed.
  
## All Bug Fixes and Enhancements in This Release
Component | Description | Fixed In
--- | --- | ---
Runtime | Saving parent entity with new child entities twice causes primary key exists error | 12.1.3.2.32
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