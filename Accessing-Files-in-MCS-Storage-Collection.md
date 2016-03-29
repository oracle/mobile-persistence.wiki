AMPA provides both programmatic and declarative access to the MCS Storage API.
Declarative support does not require Java coding, you create a bean data control on top of the AMPA `StorageObjectService` class and then you can drag and drop all files in a collection, or a specific file. 
You can also access the StorageObjectService class programmatically. This allows you to create and update files in an MCS storage collection and you can associate MCS storage files with you data objects (entities). For example, you can create a list page showing employees with a small thumbnail employee image coming from MCS, and/or an employee form page with the employee picture that you can update by taking a new picture.
Both declarative and programatic access are explained below in more detail. 

##Using the StorageObjectService Bean Data Control
For declarative access to the MCS storage API, you first need to create the `StorageObjectService` bean data control:
* In JDeveloper, go to **File -> New** gallery.
* In the **New Gallery** dialog, click on **Data Controls** under **Business Tier**.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/NewBeanDC.png)
* The **Bean Data Control** is already selected, just click **OK**.
* In step 1 of the **Create Bean Data Control** wizard, click on the LOV icon at the right to open the **Class browser** dialog. you should select the AMPA StorageObjectService class as shown below. Enter `StorageOS` in the **Match Class Name** field, this should auto-select the matching AMPA StorageObjectService class.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/NewBeanDCClassBrowser.png)
* Click **OK**, the name of the data control will change automatically when you select this class.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/CreateStorageObjectServiceDC.png)
* Click **Next** and then **Finish**

The `StorageObjectService` data control now appears in your data control palette. You will typically use the methods in the data control palette to download and display all files in a collection, or just a single file.

###Retrieving All Files in an MCS Storage Collection
To retrieve all files, you should execute the **findAllStorageObjectsInCollection** method. This method takes just one parameter: the name of the collection in MCS. To execute the method you can drag and drop it as a **MAF parameter Form**. This will create an input field for the collection name, and a button to execute the method.
After this method is executed, the **storageObjects** collection in the data control is populated with the contents of the collection, that is, the metadata of each storage object in the collection. You can then drag and drop this collection onto your AMX page, for example as a list view:

Alternatively, you can drag and drop the **findAllStorageObjectsInCollection** method as a method activity on your task flow and then add a control flow rule from this activity to your AMX page that shows the content of the collection. When you perform this drag and drop, you need to provide a value for the `collectionName` parameter, this can be a hardcoded value or some EL expression.

Note that just like the entity lists of your own entities, the **storageObjects** collection will be initially populated with the local storage objects from the SQLite database, the call to MCS will be made in the background, and the UI will refresh once the MCS results are returned.

####Downloading the File Content