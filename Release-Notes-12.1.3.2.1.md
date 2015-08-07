# A-Team Mobile Persistence Accelerator 12.1.3.2.1 - Release Notes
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
Runtime | Pending data sync actions on same entity instance are now merged | 12.1.3.2.32
Designtime | accessorMethod property no longer required for one-to-many relation in persistence-mapping.xml | 12.1.3.2.32
Designtime | Rest wizard hangs after defining recursive parent-child relation on data object  | 12.1.3.2.32
Designtime | added support for MCS start/end session events and easy way to register custom events  | 12.1.3.2.32
Runtime | Fixed NPE in EntityCache, causing removal of an entity to fail  | 12.1.3.2.32
Runtime | EntityCRUDService: reset on new entity now removes entity from list | 12.1.3.2.32
Runtime | Child list was not correctly refreshed when included in parent payload | 12.1.3.2.32