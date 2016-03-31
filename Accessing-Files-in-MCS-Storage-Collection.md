AMPA provides both programmatic and declarative access to the MCS Storage API.
Declarative support does not require Java coding, you create a bean data control on top of the AMPA `StorageObjectService` class and then you can drag and drop all files in a collection, or a specific file. 
You can also access the StorageObjectService class programmatically. In addition to retrieving files, this allows you to create and update files in an MCS storage collection and you can associate MCS storage files with you data objects (entities). For example, you can create a list page showing employees with a small thumbnail employee image coming from MCS, and/or an employee form page with the employee picture that you can update by taking a new picture.
Offline support is fully implemented, the storage object metadata and file itself are stored on the device, and you can also create/update storage objects in offline mode, AMPA will synchronize them with MCS once the device is online again.

Both declarative and programmatic access are explained in more detail in the following sub sections: 
* [[Using the StorageObjectService Bean Data Control]]
* [[Working with Storage Objects in Java Code]]





 

 