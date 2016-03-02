# Running the Business Objects from REST Web Service Wizard 
The Business Objects from REST Web Service wizard will generate a complete model and persistence layer with all the required artefacts as described in the section [[Understanding the AMPA Runtime Persistence Architecture | RuntimeArchitecture]] 

First create a new application in JDeveloper using the Mobile Application Framework template if you haven't done this yet.

To start the wizard, choose _File -> New..._ from the JDeveloper menu, and then select the _Mobile Application Framework_ category under _Business Tier_. Note that this category and the associated wizard options only show up once you have installed the AMPA extension in JDeveloper.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/WizardLaunch.png)

After clicking _Next_ on the welcome page you get a page with a security warning:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step2.png)

Be aware that by running this wizard you create a mobile application that stores potentially sensitive data on the mobile device. If the device is lost or stolen, this data might fall into hands of people who might abuse it. Although all data is stored encrypted in the on-device SQLite database, you might want to exclude specific data objects, or individual attributes from on-device storage. This can be done by unchecking the _Persist_ checkbox as you will see in subsequent wizard pages.

## Specifying the REST Connection
On the next page you can specify the REST connection:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3.png)

Click the plus icon and specify the name of the connection and the URL endpoint.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3a.png)

It is convenient to specify as much as possible of the REST resource URL as endpoint. In other words, the part of the URL that is the same for all resources you want to consume should be entered here. This saves you typing on subsequent wizard pages. Exception to this rule is when you specify a connection to MCS, then the URL should end with /mobile, allowing AMPA to use this connection for both custom API calls, as well as MCS platform API calls.
Note that clicking the _Test Connection_ button typically does not work here as you specified an incomplete URL. Make sure as well that your endpoint does not end with a slash (the wizard will check this before allowing you to go to the next page). If your REST resources are secured you also need to enter the authentication information in the respective fields.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3b.png)

If you are connecting to Oracle's Mobile Cloud Service (MCS), you should check the MCS Connection checkbox and fill in the mobile backend ID and (anonymous) access key. The access key is used to create the Authorization header when the app is accessing MCS before you have authenticated with MCS. For example, you might want to send a `startSession` analytics event before the user has logged in. Note that the access key doesn't have to be the anonymous key per se, you can also use the Authorization key of an MCS user defined in the user realm of your mobile backend. This allows you to access MCS storage collections which are not accessibly for the anonymous user. You do not need to prefix the access key with "Basic ", AMPA will add or remove this prefix as needed.
If your app needs to support dynamic MCS connections, you can also specify an EL expression in the mobile backend ID and access key fields. Note that after you authenticated against MCS, MAF will automatically inject the Authorization header in every REST call based on the user login credentials, ignoring the anonymous access key that is specified here.

## Discovering Data Objects (Entities) 
On the next page, you have four options to discover the data objects (entities) that you want to use in the application:

1. Sample REST resource URL's

2. Sample resource payloads

3. RAML file

4. ADF Business Components REST Describe

### 1. Using Sample REST Resource URL's
You can specify one or more REST resources including the HTTP method (typically GET) and then the wizard will execute these sample resource(s) when you press _Next_, and parse the response payload and present candidate data objects based on the structure of the response payload. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4a.png)

Note that if a collection of data is returned, for example a list of employees, only the first item in the collection is inspected. If this first employee is not a salesman and does not have a commission, the _commissionPct_ attribute will not be identified as part of the employee data object. Likewise, if your resource returns a master-detail structure of departments and employees, you need to make sure that the first department contains employees, otherwise employee will not be identified as a (child) data object. Note that on subsequent wizard pages you can manually add data objects and attributes that were missed out initially but that is additional work that you should avoid if possible.

If specific HTTP headers are required to execute the sample REST resource, then you can click on the _Set Headers_ button and enter the header key-value pairs as needed.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4b.png)

When you have entered path parameters enclosed in curly brackets, you will be presented with a dialog to enter sample values for these path parameters when clicking _Next_ button. In the above example, we have specified {id} as the path parameter in the employeesList resource to reference the “current” departmentId, so when pressing _Next_ the following dialog will appear:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4c.png)

Note that you need to enter a department number from a department that actually contains employees, otherwise the employee data object will not be identified.

It is important to understand that the resources you specify on this page are ONLY used to identify candidate data objects that you want to create and use in your application. Later on in the wizard you can specify the exact resources that must be used for the various read and write actions. The values entered here will only be used as default values for the “Find All” resource later on in the wizard. A typical situation where you will use different resources for discovering data objects and the find-all resource, is when your find-all resource returns a small subset of the attributes. For example, you might have a find-all employee resource that only returns employeeId, firstName and lastName, the attributes that you typically will show in a list view. When the user then clicks on an employee in the list and navigates to the detail screen, the additional employee attributes will then be loaded lazily by invoking a so-called “canonical” employee REST resource that returns all attributes for the given employee. This is a common scenario to optimize performance when you are dealing with large data sets where each data object has a lot of attributes. In such a scenario, which is fully supported by this persistence extension, you should use the canonical REST resource in the Data Object Resources wizard page to ensure all employee attributes will be identified.

**Understanding the Flatten Nested Data Objects Option**

The Flatten Nested Data Objects checkbox is useful when you have a payload like this:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/FlattenPayload.png)

By default, manager will be created as its own data object. If you want to include the two manager attributes directly in the department data object, you should check this checkbox.

### 2. Using a Sample Payload
An alternative way to identify candidate data objects and their attributes is to use the Payload column. If you click on that column, a button appears that you can use to launch a dialog where you can enter a sample JSON or XML payload.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4d.png)

This option is useful in the following situations:
* If the first item of the live data returned by invoking the REST resource lacks some attributes and/or child data
* If the REST resource is not available yet because the back-end development team is still working on it
* If your application is not retrieving data but only creating (posting) new data. In other words, you do not have a GET resource that returns a response payload that can be parsed. In this case, you specify a sample payload that contains all the attributes that you want to send in your REST call when creating new data. The full signature of the REST call to create new data can be specified later on in the wizard.

When you specify a sample payload, the REST Resource you entered is ignored and not executed, it will only be used to derive a default name for your data object, and will be used as default value for the “Find All” resource later on in the wizard.

### 3. Using RAML File
[Restful API Modeling Language (RAML)](http://raml.org/) is an emerging standard for describing and documenting RESTful API’s. RAML is easy to read for humans, and at the same time structured enough for computers to parse the API definitions. By specifying a RAML file the wizard will suggest the data objects, parent-child relations and CRUD resources based on the content of the RAML document. In other words, most of the wizard pages will be pre-filled for you. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4e.png)

If you are using Oracle MCS, then a RAML file is auto-created for you while you are defining the endpoints of your custom API. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/McsRaml.png)

You can download your MCS RAML file to your file system using the download button in the upper right corner as shown above, and then use it in the wizard.

### 4. Using ADF Business Components REST Describe
Oracle ADF Business Components allow you to publish a REST API that works on top of the application module that exposes a set of so-called view objects. Check out the [ADF BC REST documentation](https://docs.oracle.com/middleware/1221/adf/develop/GUID-8F85F6FA-1A13-4111-BBDB-1195445CB630.htm#ADFFD589) for more info. When you create this REST API, a so-called _/describe_ resource is automatically included.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4f.png)

When executing such a _/describe_ URL, a set of metadata describing the REST resources is returned. When using this option, the AMPA wizard wil inspect this metadata and pre-fill the data objects and REST resource panels later on in this wizard.

## Selecting Data Objects
This wizard page will present you with a list of suggested data objects that you might want to use in your application. The accuracy of this list depends on the method you used to discover your data objects. If you have used sample resource URL's, you might see some candidate data objects that you do not need. For example, when using a TopLink/EclipseLink REST resource like this:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/ToplinkRest.png)

this page will show candidate data objects for the relationship link information that is included in the payload:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step5a.png)

You can simply uncheck the _Select_ checkbox for these unwanted data objects. You should modify the class names for each data object you select, so you get Java classes generated with valid, nice singular class names. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step5b.png)

Check the _Persist_ checkbox for each data object you want to cache the data so you can access it in offline mode. This will instruct AMPA to create a SQLite table for the data object that is populated at runtime based on the REST resources you specify later on to retrieve the data.

**Note**: if you do not want to persist data objects for offline access, for example because you are using the MAF transport layer caching policy, you can still use AMPA for offline transactions. The transactions are stored in a separate DATA_SYNCH_ACTIONS table and synchronization is independent of the data object tables.

If you have used a RAML file or ADF BC REST Describe URL, the list of candidate data objects is usually quite accurate as it is based on the metadata definitions, and will not contain "fake" data objects like the _Link_ data object we saw above.

### Creating New Data Objects
You can also create completely new data objects on this wizard page. For example, you can use this option for creating data objects that only live on the mobile device and are not populated through REST web services.

## Inspecting and Modifying Data Object Attributes
On the next wizard page, the attributes of each selected data object are presented.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step6.png)

You can set/change the key, required, attribute name, name in payload, Java type and DB column type of each attribute as desired. For an attribute carrying very sensitive data you can choose to not persist it, which causes the attribute value to be null when running the app in offline mode. When using sample resources, you usually need to modify the Java type for the attributes as they typically will show up as java.lang.String. Some attributes may show up as java.math.BigDecimal when the payload value is not enclosed in double quotes. You can easily change the Java types using the class picker, and the DB column type will automatically be updated based on the Java type you selected.
Typical type changes include changing numeric attributes from String or BigDecimal to Long or Integer, and date attributes should be set to `java.util.Date`.

If you have used a RAML file or ADF BC REST Describe to discover the data objects, the default attribute type is usually correct and does not need modification.

### Setting the Key Attribute(s)
It is very important that the key attribute(s) are truly unique. The persistence runtime uses an entity (data object) cache based on the key specified here. If you have multiple data object instances with the same key then they will all show up with the same attribute values: the attribute values of the last instance processed with this key. For a child data object, the reference attribute(s) to the parent might be part of the key. If your payload does not contain such reference attribute(s) you can create them in step 7 of the wizard. You then need to go back to step 6 to mark these 
“parent-populated” attributes as key attribute.

## Specifying Parent-Child Relations
In the _Parent-Child Accessors_ wizard page, you can set up parent-child relationships between data objects. When you have specified REST resources that return parent and child data in the same payload, and both data objects have been selected, the Accessor drop down list will be pre-populated with these relations. When using RAML file or ADF BC REST Describe, the accessors are usually pre-filled as well.

However, if child resources are retrieved in a separate REST call and not included in the payload of the parent,the Accessor drop down list will be empty.  

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step7a.png)

For example, in the sample Toplink/EclipseLink payload we showed before, the employees working in a department are not included in the payload that returns the department data, instead a separate REST resource must be invoked to get the employee data for a specific department. 
In such a case, you can set-up this parent child relation manually so you can build master-detail screens in the mobile user interface. To create a one-to-many relationship like between department and its employees, click the green plus icon and fill the accessor fields as shown below:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step7b.png)

Note that the Child Accessor Resource field is pre-populated with the resource you used to identify the employee data object in step 4 of the wizard, which is the correct value in our example. We have set the Child Accessor attribute to employees, which means a `getEmployees` method will be generated in the department data object, and an employees collection will show under the department node in the data control that you can create later on. 

### Specifying Attribute Mappings for Parent-Child Relations
For each parent-child accessor, wether it is pre-filled or created manually, you need to specify attribute mappings so AMPA can restore the one-to-many or one-to-one relationship when running in offline mode. In database terms, you need to set up a foreign key relationship between the underlying parent and child data object tables.

If the child data object contains a foreign key attribute that is included in the response payload, this is easy, you just select the parent key attribute at the left and child foreign key attribute at the right and click the _Add_ button to add the attribute mapping. However, this foreign key attribute might not be present in the child data object because the payload does not include it, typically because the child data is nested within the parent payload data so there is no need to include the "foreign key" attribute as the value is inferred by the hierarchical nature of the payload.

Since AMPA still needs such an attribute for offline mode, as explained above, you can also select just a parent attribute and click _Add_ button without selecting a matching child attribute.

Here is an example, where only the departmentId parent attribute is selected

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step7c.png)

Clicking the _Add_ button will add a `departmentDepartmentId` attribute to the employee data object (and a column in the underlying table):

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step7d.png)

Although this attribute is not included in the REST payload when querying the employee details for a department, the persistence runtime code will populate this attribute (and underlying column value) based on the department instance for which the employee details are retrieved.

The name of this parent-populated attribute is the name of the data object suffixed with the selected parent attribute name. To get clean attribute names it is better to change these attribute names. In the example above, we can do this by clicking the _Back_ button, select the department data object and rename the `departmentDepartmentId` attribute to `departmentId`.

## Defining CRUD REST Resources
In step 8 of the wizard page we can define the REST resources and associated HTTP methods that should be used for the various read and write actions. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step8.png)

When using a RAML file or ADF BC REST Describe to discover data objects, this page is typically pre-filled with resources based on REST best-practice conventions: a POST resource is typically used for creating a resource, a PUT or PATCH resource for updating/merging, and a DELETE resource for deleting a resource. If you have used sample resource URLs to discover your data objects, the **Find All Resource** is defaulted to this sample resource. 

The **Quick Search Resource** is useful for large data sets. For a large data set you typically do not want to execute a Find All Resource that brings in all instances, as this might cause your device to go out of memory. In such a situation you define a quick search facility in the user interface that will bring in only the instances that match the search criterium. When your data set is not that big, and you use the Find All Resource to get all instances at once, you can execute a quick search filter directly against the on-device SQLite database which is very fast as no web service needs to be invoked.

The Entity CRUD service class, generated for each data object (entity) that has at least one REST resource specified on this page, includes a save[DataObjectName] method. When you invoke this method (for example, by dragging and dropping it from the data control palette), the AMPA runtime will decide based on the entity state which resource each should call: either the **Create Resource**, the **Update Resource** or the **Merge Resource**:
* if the entity state is _New_, it will call the **Create Resource**, if this resource is not specified it will call the **Merge Resource**. If both resources are not specified, no remote REST call will be made. 
* if the entity state is Not _New_, it will call the **Merge Resource**, if this resource is not specified it will call the **Update Resource**. If both resources are not specified, no remote REST call will be made. 
The entity state is automatically set to _New_ when creating a new data object through the data control **Create** operation. If you programmatically create a new entity instance, you should call setIsNewState(true) yourself.

As discussed before, the **Canonical Resource** is useful in a situation where you have a data object with many attributes, and you only want to bring in all the attributes once a specific data object instance has been selected from a list.
If you specify the **Canonical trigger Attribute**, AMPA will generate code in the Data Object Java class that will automatically invoke the canonical REST resource when the value of this attribute is retrieved through the getter method. For example, if the department **Find All Resource** returns a list of department id and name, which are shown on a department list page, if you then select a department from the list and go to the detail page which shows all department attributes, then we can set the **Canonical Trigger Attribute** to `locationId`, the `getLocationId` method will fire when we navigate to the detail page, and AMPA has generated code inside this getter method to automatically invoke the conical REST resource. 

The **Payload Date Format** and **Payload DateTime Format** fields can be used to specify the Java data pattern that should be used to convert the date attribute string values in the payload to a `java.util.Date` instance.

In the **Sort Order** field you can define a comma-separated list of attribute names. You can suffix the attribute name with ” desc” to get a descending sort for the attribute. Note that the sort order specified here is the default order in the user interface. The persistence runtime code makes it easy to add UI controls to change the sort order at runtime.

##Specifying CRUD Resource Details
In step 9 of the wizard you can specify resource details, including query and path parameters and their values for the various REST resources that you defined in the previous page. The wizard page uses some smart defaulting, but it is good practice to check whether these defaults also make sense in your specific situation.

The **Send Serialized Data Object as Payload** checkbox should usually be checked when making a PUT, POST or PATCH request. By checking this checkbox, AMPA will create a request payload with key value pairs for each data object attribute that has the **Name in Payload** property set:

`{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}`

If you check the **Send as Array** checkbox, the JSON object that holds the key-value pairs is enclosed with brackets:

`[{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}]`

In the **Attributes to Exclude** field, you can specify a comma-delimited list of attribute names that should not be serialized into the JSON object used as request payload. For example, if you specify departmentId here, it will be left out:

`{"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}`

You could achieve the same by nullifying the **Name in Payload** field in **Data Object Attributes** panel, but then departmentId would also be ignored in GET requests which is typically not what you want. 
Note that you should use the data object attribute names in this field, not the payload names of these attributes.



Step9
Any path parameters, enclosed in curly brackets, that you used in the REST resources specified on the previous page will be pre-displayed. Using the Add button you can add additional query parameters. REST resources that perform a POST, PUT or PATCH typically do not use parameters but instead send the data as a JSON object or JSON array in the payload.In such a case you need to check the Send Serialized Data Object as Payload checkbox.
Step9a
The persistence runtime automatically populates the resource parameter values based on the Value Provider you choose in this wizard:
DataObjectAttribute: Populates the parameter with the value of a data object attribute. When using this value provider, you need to set the attribute name using the drop down list in the next column. The data object whose attributes are displayed in the drop down list are determined by the usage of the resource. For example, the above resource returns the employees within a department, so it is assumed you want to select an attribute from the department data object to set the context for the employees list.
SerializedDataObject: If the data that must be persisted should be sent through a dedicated parameter, you choose this setting. With this value provider, the other columns should remain empty.
LiteralValue: Populates the parameter with a literal value specified in the Literal Value column.
ELExpression: Populates the parameter with a value obtained by evaluating an EL Expression. You specify the EL Expression in the Literal Value column. You can use EL Expressions with any scope (applicationScope, pageFlowScope, viewScope, deviceScope, preferenceScope) but it is your own responsibility that the expression is valid in the execution context of the REST service call. Remember that when making transactions in offline mode, the REST service will be invoked later and the EL expression context will then be determined by the task flow and page that triggers the data synchronization.
SearchValue: Populates the parameter with the value of the quick search value entered in the user interface. You will typically use this value provider only with the Quick Search Resource that you can define in step 8.

##Setting Generator Options
On this last wizard page you can define the Java packages in which the data object classes and service classes will be generated. If you run the wizard again using the same data object names, for example because payload structures have changed, you can configure whether existing Java classes should be overridden. Note that any custom code that you added to a class will be lost when you regenerate the class. The Overwrite Service Object Classes checkbox is unchecked by default because the service class typically does not need to change when payload structures change, and this is also the class that most likely contains custom code that you added after generation.
When clicking Finish the wizard generator log shows all the files that have been generated:
GeneratorLog
We can inspect the generated files by opening them through the navigator window

