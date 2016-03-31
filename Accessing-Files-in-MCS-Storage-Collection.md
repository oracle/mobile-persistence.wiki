AMPA provides both programmatic and declarative access to the MCS Storage API.
Declarative support does not require Java coding, you create a bean data control on top of the AMPA `StorageObjectService` class and then you can drag and drop all files in a collection, or a specific file. 
You can also access the StorageObjectService class programmatically. In addition to retrieving files, this allows you to create and update files in an MCS storage collection and you can associate MCS storage files with you data objects (entities). For example, you can create a list page showing employees with a small thumbnail employee image coming from MCS, and/or an employee form page with the employee picture that you can update by taking a new picture.
Offline support is fully implemented, the storage object metadata and file itself are stored on the device, and you can also create/update storage objects in offline mode, AMPA will synchronize them with MCS once the device is online again.

Both declarative and programmatic access are explained below in more detail. 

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
The REST calls to MCS to retrieve storage object are made in the background when the **remoteReadInBackground** property of the `StorageObject` mapping descriptor in `persistence-mapping.xml` is set to true.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/StorageObjectMapping.png)

The REST calls to MCS to create or update storage object are made in the background when the **remoteWriteInBackground** property of the `StorageObject` mapping descriptor in `persistence-mapping.xml` is set to true.
Note that unlike your own entities, you cannot use the [[Edit Persistence Mapping|Modifying Persistence Mappings ]] wizard for `StorageObject`, you should directly edit the persistence-mapping.xml file.

###Retrieving All Files in an MCS Storage Collection
To retrieve all files, you use the **findAllStorageObjectsInCollection** method. This method takes just one parameter: the name of the collection in MCS. To execute the method you can drag and drop it as a **MAF parameter Form**. This will create an input field for the collection name, and a button to execute the method.
After this method is executed, the **storageObjects** collection in the data control is populated with the contents of the collection, that is, the metadata of each storage object in the collection. You can then drag and drop this collection onto your AMX page, for example as a list view:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/StorageListPage.png)

Alternatively, you can drag and drop the **findAllStorageObjectsInCollection** method as a method activity on your task flow and then add a control flow rule from this activity to your AMX page that shows the content of the collection. When you perform this drag and drop, you need to provide a value for the `collectionName` parameter, this can be a hardcoded value or some EL expression.

Note that just like the entity lists of your own entities, the **storageObjects** collection will be initially populated with the local storage objects from the SQLite database, the call to MCS will be made in the background, and the UI will refresh once the MCS results are returned.

####Downloading the File Content
In the above example, you can see how the storage file is used to display the image in each list item. To accomplish this, you need to set the source attribute of the <amx:image> element to the value of the **filePath** attribute of the storage object. The filePath holds the reference to the downloaded file on the mobile device:

    <amx:image source="#{row.filePath}" inlineStyle="width:40px;height:40px;"  id="i1"/>

Now, you might wonder how the image files are downloaded, because the **findAllStorageObjectsInCollection** method only returns the metadata of each storage object. Well, the trick is to drag and drop the **downloadIfNeededInBackground** attribute as an **outputText** element. At runtime, MAF will call the `getDownloadIfNeedInBackground` method on the `StorageObject` class, this method returns an empty string and will trigger the download of the file. 
Note that if the file has been downloaded before, AMPA will first make a so-called HEAD call to check wether the **ETag** of the storage object in MCS has the same value as the local **ETag** value stored in the SQLite database. If it has changed, the file will be downloaded.

Here is the complete code for the listView element shown above:

    <amx:listView var="row" value="#{bindings.storageObjects.collectionModel}"
                  fetchSize="#{bindings.storageObjects.rangeSize}"
                  selectedRowKeys="#{bindings.storageObjects.collectionModel.selectedRow}"
                  initialScrollRowKeys="#{bindings.storageObjects.collectionModel.selectedRow}"
                  selectionListener="#{bindings.storageObjects.collectionModel.makeCurrent}"
                  showMoreStrategy="autoScroll" bufferStrategy="viewport" id="lv1">
      <amx:listItem id="li1" rendered="#{row.contentType=='image/jpeg'}">
        <amx:tableLayout width="100%" id="tl1">
          <amx:rowLayout id="rl2">
            <amx:cellFormat width="40px" halign="center" rowSpan="2" id="cf6">
              <amx:image source="#{row.filePath}" inlineStyle="width:40px;height:40px;" id="i1"/>
              <amx:outputText value="#{row.downloadIfNeededInBackground}" id="ot6"/>
            </amx:cellFormat>
            <amx:cellFormat width="60%" height="#{deviceScope.device.os=='Android'?'36':'32'}px" id="cf4">
              <amx:outputText value="#{row.name}" id="ot4"/>
            </amx:cellFormat>
            <amx:cellFormat width="10px" rowSpan="2" id="cf3"/>
            <amx:cellFormat width="40%" halign="end" id="cf5">
              <amx:outputText value="#{row.contentType}" styleClass="adfmf-listItem-highlightText" id="ot5"/>
            </amx:cellFormat>
          </amx:rowLayout>
          <amx:rowLayout id="rl1">
            <amx:cellFormat width="60%" height="#{deviceScope.device.os=='Android'?'22':'19'}px" id="cf1">
              <amx:outputText value="#{row.createdOn}" styleClass="adfmf-listItem-captionText" id="ot2"/>
            </amx:cellFormat>
            <amx:cellFormat width="40%" halign="end" id="cf2">
              <amx:outputText value="#{row.ETag}" styleClass="adfmf-listItem-captionText" id="ot3"/>
            </amx:cellFormat>
          </amx:rowLayout>
        </amx:tableLayout>
      </amx:listItem>
    </amx:listView>

If you do not want the page to load before all images are downloaded, you can drag and drop the **downloadIfNeeded** attribute instead.

####Filtering the Data Control StorageObjects List 
The MCS Storage API only supports retrieving all files from a collection, or just one. However, you can easily filter the results on the device by leverage the SQLite database that stores all the storage object metadata. To do this, you need to create your own subclass of the AMPA `StorageObjectService` class, and then create a data control using your subclass.
In your subclass you can then add code to filter the storage objects just like you can in the service classes of your own entities. See section [[Using Filtered Entity Lists]] for more info.

###Retrieving A Single File from an MCS Storage Collection
To retrieve a single file, you use the **findStorageObject** method, this method retrieves the storage object metadata and downloads the file as well. This method takes two parameters: 
* the name of the collection in MCS
* the ID of the storage object

To execute the method you can drag and drop it as a **MAF parameter Form**. This will create an input field for the three parameters, and a button to execute the method.
You can drag and drop the result **StorageObject** element of this method onto your AMX page, for example as a Read-Only form:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/StorageFormPage.png)

And if the file is an image, you can first drag and drop the **filePath** attribute as an **outputText** and then change it into an image:

    <amx:image id="i1" source="#{bindings.filePath.inputValue}" inlineStyle="height:200px;"/>

##Accessing Storage Objects in Java Code
Programmatic access to the `StorageObjectService` class is no different from [[Getting Programmatic Access to Entity CRUD Services]].  You can use the default constructor, or the constructor which allows you to override the persistence mapping values of **remoteReadInBackGround** and **remoteWriteInBackground** which is typically easier in Java code so you directly work with the results of the REST calls.
Here is a code snippet to get all storage objects in a collection

    StorageObjectService sos = new StorageObjectService(false,false);
    sos.findAllStorageObjectsInCollection("HR");
    List<StorageObject> storageObjects = sos.getStorageObjects();

###Associating Storage Objects with Custom Entities
When building mobile apps, there is often a requirement to enrich existing data from a backend system of record with files that can easily be captured using the mobile device camera.
In this section we show the Java code that is required to add an employee picture to an employee list view and employee form page where the employee data is coming from a custom MCS API and the employee pictures are stored in the MCS storage "HR" collection. And we will show how you can add a picture for a new employee using the device camera.
To be able to associate the picture with the correct employee, we will use the following naming convention for employee pictures:
  
    EmpImg[EmployeeID suffix] , for example: EmpImg100

We start with adding an image property of type StorageObject to the `Employee.java` class, with the following getter and setters methods:

    private StorageObject picture;

    public StorageObject getPicture() {
      if (picture == null) {
        StorageObjectService sos = new StorageObjectService(false, false);
        picture = sos.findOrCreateStorageObject("HR", "EmpImg" + getId());
        picture.setDownloadCallback(() -> {
            refreshUI(Arrays.asList(new String[]{"picture"}));
          });
        picture.getDownloadIfNeededInBackground();
      }
      return picture;
    }
  
    public void setPicture(StorageObject picture) {
      this.picture = picture;
    }

In the getter method we check whether the picture `StorageObject` is still null, if so, we instantiate the `StorageObjectService` and then we call `findOrCreateStorageObject` method passing in the name of the MCS collection and the ID of the employee picture file in the MCS collection. This method queries the local on-device database and returns the storage object if there is a matching row in the STORAGE_OBJECT table. If no row is found, a new `StorageObject` instance is created with the collection name and object ID set. 
We then specify a callback `Runnable` using a Java 8 lambda expression. This allows us to refresh the UI once the employee picture is downloaded. Finally, we call the `getDownloadIfNeededInBackground` method which calls MCS to download the file and update the storage object metadata if needed. Note that if the file has been downloaded before, AMPA will first make a so-called HEAD call to check wether the **ETag** of the storage object in MCS has the same value as the local **ETag** value stored in the SQLite database. If it has changed, the file will be downloaded.

The download location on the device is a subdirectory named /MCS/[collectionName] under the application directory (the value returned by `AdfmfJavaUtilities.getDirectoryPathRoot(AdfmfJavaUtilities.ApplicationDirectory)`). The name of the file is the name of the storage object in MCS, or the ID if the name is not set in MCS. You can override the default download directory by calling `setDirectoryPath` on the `StorageObject`.

With the picture `StorageObject` added to the `Employee` class, we can now drag and drop the picture **filePath** property to add an image to our list of employees within a department:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/EmployeePictureList.png)

When we navigate to the department for the first time, you will see a slight delay before the employee pictures show up: for each employee in the department a parallel REST call is made in the background to fetch the picture from MCS. The next time when you run the app the images will appear immediately.

By default, an error message will be shown when an employee doesn't have a picture yet in MCS, because the REST call will result in a 404 Not Found response:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/StorageObjectNotFound.png)

This can easily be avoided by setting the **showWebServiceInvocationErrors** property in `persistence-mapping.xml` to `false` for the `StorageObject` descriptor:

    <classMappingDescriptor className="oracle.ateam.sample.mobile.mcs.storage.StorageObject" persisted="true">
      <crudServiceClass className="oracle.ateam.sample.mobile.mcs.storage.StorageObjectService"
                      autoIncrementPrimaryKey="true"
                      localPersistenceManager="oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager"
                      remotePersistenceManager="oracle.ateam.sample.mobile.v2.persistence.manager.MCSStoragePersistenceManager"
                      remoteReadInBackground="true" remoteWriteInBackground="true" 
                      showWebServiceInvocationErrors="false"
                      autoQuery="false" enableOfflineTransactions="true"/>

To upload a new employee picture, we create an **Add Picture** link to the employee form page. This link should call a managed bean method that use standard Oracle MAF code to take a picture using the camera, or select a picture from the camera roll:

    public void takePicture(ActionEvent actionEvent) {
      DeviceManager device = DeviceManagerFactory.getDeviceManager();
      int cameraType = 
        device.hasCamera() ? DeviceManager.CAMERA_SOURCETYPE_CAMERA: DeviceManager.CAMERA_SOURCETYPE_PHOTOLIBRARY;
      String picture = device.getPicture(50, DeviceManager.CAMERA_DESTINATIONTYPE_FILE_URI, cameraType, false,
                              DeviceManager.CAMERA_ENCODINGTYPE_PNG, 520, 380);
      Employee emp =
        (Employee) AdfmfJavaUtilities.getELValue("#{bindings.employeesIterator.currentRow.dataProvider}");
      // the camera returns an URI starting with file://, we remove this prefix to get proper file path
      emp.addPicture(picture.substring(7));
    }

After the picture is taken, we obtain the current `Employee` instance, and call method `addPicture` on this employee:

    public void addPicture(String tempFilePath) {
      StorageObjectService sos = new StorageObjectService();
      StorageObject so = sos.findOrCreateStorageObject("HR", "EmpImg" + getId());
      so.setContentType("image/png");
      try {
        so.setContentStream(new FileInputStream(tempFilePath));
        sos.saveStorageObject(so);
        setPicture(so);
        // remove picture from temporary camera directory
        new File(tempFilePath).delete();
      }
      catch (FileNotFoundException e) {
        sLog.severe("Employee picture file not found");
      }
    }

Similar to the `getPicture` method, we first get a `StorageObject` instance by calling the `findOrCreateStorageObject` method. We then set the `contentType` and `contentStream` and call the saveStorageObject method on the `StorageObjectService`. This method will save the storage object metadata in the SQLite database, stream the picture to the file system and it will call MCS to add the file to the HR collection.
After the file is saved, we can remove the temporary file created by the device camera to free up disk space.

Note that instead of having the camera return a file URI, you can also obtain the image as a base64 encoded string by using `DeviceManager.CAMERA_DESTINATIONTYPE_DATA_URL` as the value for `destinationType`. This is not recommended because it loads the entire photo into memory and can easily crash your mobile application with an OutOfMemory error when taking high quality photos. 

To remove an employee picture, you can add a `removePicture` method to the Employee Java class and then drag and drop this method onto the employee form page as a button or link:

    public void removePicture() {
      StorageObjectService sos = new StorageObjectService();
      StorageObject so = sos.findOrCreateStorageObject("HR", "EmpImg" + getId());
      sos.removeStorageObject(so);
      // get new "empty" storageObject and refresh UI       
      so = sos.findOrCreateStorageObject("HR", "EmpImg" + getId());
      setPicture(so);
      refreshUI(Arrays.asList(new String[]{"picture"}));
    }

The `removeStorageObject` method deletes the storage object row in the SQLite database, removes the file from the file system and calls MCS to remove the file from the MCS collection.



 

 