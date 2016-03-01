# Running the Business Objects from REST Web Service Wizard 
The Business Objects from REST Web Service wizard will generate a complete model and persistence layer with all the required artefacts as described in the section [[Understanding the AMPA Runtime Persistence Architecture | RuntimeArchitecture]] 

First create a new application in JDeveloper using the Mobile Application Framework template if you haven't done this yet.

To start the wizard, choose _File -> New..._ from the JDeveloper menu, and then select the _Mobile Application Framework_ category under _Business Tier_. Note that this category and the associated wizard options only show up once you have installed the AMPA extension in JDeveloper.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/WizardLaunch.png)

After clicking _Next_ on the welcome page we get a page with a security warning:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step2.png)

Be aware that by running this wizard you create a mobile application that stores potentially sensitive data on the mobile device. If the device is lost or stolen, this data might fall into hands of people who might abuse it. Although all data is stored encrypted in the on-device SQLite database, you might want to exclude specific data objects, or individual attributes from on-device storage. This can be done by unchecking the _Persist_ checkbox as we will see in subsequent wizard pages.

## Specifying the REST Connection
On the next page we can specify the REST connection:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3.png)

We click the plus icon and specify the name of the connection and the URL endpoint.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3a.png)

It is convenient to specify as much as possible of the REST resource URL as endpoint. In other words, the part of the URL that is the same for all resources we want to consume should be entered here. This saves you typing on subsequent wizard pages. Exception to this rule is when you specify a connection to MCS, then the URL should end with /mobile, allowing AMPA to use this connection for both custom API calls, as well as MCS platform API calls.
Note that clicking the _Test Connection_ button typically does not work here as we specified an incomplete URL. Make sure as well that your endpoint does not end with a slash (the wizard will check this before allowing you to go to the next page). If your REST resources are secured you also need to enter the authentication information in the respective fields.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step3b.png)

If you are connecting to Oracle's Mobile Cloud Service (MCS), you should check the MCS Connection checkbox and fill in the mobile backend ID and (anonymous) access key. The access key is used to create the Authorization header when the app is accessing MCS before you have authenticated with MCS. For example, you might want to send a `startSession` analytics event before the user has logged in. Note that the access key doesn't have to be the anonymous key per se, you can also use the Authorization key of an MCS user defined in the user realm of your mobile backend. This allows you to access MCS storage collections which are not accessibly for the anonymous user. You do not need to prefix the access key with "Basic ", AMPA will add or remove this prefix as needed.
If your app needs to support dynamic MCS connections, you can also specify an EL expression in the mobile backend ID and access key fields. Note that after you authenticated against MCS, MAF will automatically inject the Authorization header in every REST call based on the user login credentials, ignoring the anonymous access key that is specified here.

## Discovering Data Objects (Entities) 
On the next page, we have four options to discover the data objects (entities) that we want to use in our application:

1. Sample REST resource URL's

2. Sample resource payloads

3. RAML file

4. ADF Business Components REST Describe

### 1. Using Sample REST Resource URL's
We can specify one or more REST resources including the HTTP method (typically GET) and then the wizard will execute these sample resource(s) when we press _Next_, and parse the response payload and present candidate data objects based on the structure of the response payload. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4a.png)

Note that if a collection of data is returned, for example a list of employees, only the first item in the collection is inspected. If this first employee is not a salesman and does not have a commission, the _commissionPct_ attribute will not be identified as part of the employee data object. Likewise, if your resource returns a master-detail structure of departments and employees, you need to make sure that the first department contains employees, otherwise employee will not be identified as a (child) data object. Note that on subsequent wizard pages you can manually add data objects and attributes that were missed out initially but that is additional work that you should avoid if possible.

If specific HTTP headers are required to execute the sample REST resource, then you can click on the _Set Headers_ button and enter the header key-value pairs as needed.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4b.png)

When you have entered path parameters enclosed in curly brackets, we will be presented with a dialog to enter sample values for these path parameters when clicking _Next_ button. In the above example, we have specified {id} as the path parameter in the employeesList resource to reference the “current” departmentId, so when we press Next the following dialog will appear:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step4c.png)

Note that we need to enter a department number from a department that actually contains employees, otherwise the employee data object will not be identified.

It is important to understand that the resources we specify on this page are ONLY used to identify candidate data objects that you want to create and use in your application. Later on in the wizard you can specify the exact resources that must be used for the various read and write actions. The values entered here will only be used as default values for the “Find All” resource later on in the wizard. A typical situation where you will use different resources for discovering data objects and the find-all resource, is when your find-all resource returns a small subset of the attributes. For example, you might have a find-all employee resource that only returns employeeId, firstName and lastName, the attributes that you typically will show in a list view. When the user then clicks on an employee in the list and navigates to the detail screen, the additional employee attributes will then be loaded lazily by invoking a so-called “canonical” employee REST resource that returns all attributes for the given employee. This is a common scenario to optimize performance when you are dealing with large data sets where each data object has a lot of attributes. In such a scenario, which is fully supported by this persistence extension, you should use the canonical REST resource in the Data Object Resources wizard page to ensure all employee attributes will be identified.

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

You can simply uncheck the _Select_ checkbox for these unwanted data objects. You should modify the class names for each data object you select, so we get Java classes generated with valid, nice singular class names. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step5b.png)

Check the _Persist_ checkbox for each data object you want to cache the data so you can access it in offline mode. This will instruct AMPA to create a SQLite table for the data object that is populated at runtime based on the REST resources we specify later on to retrieve the data.

**Note**: if you do not want to persist data objects for offline access, for example because you are using the MAF transport layer caching policy, you can still use AMPA for offline transactions. The transactions are stored in a separate DATA_SYNCH_ACTIONS table and synchronization is independent of the data object tables.

If you have used a RAML file or ADF BC REST Describe URL, the list of candidate data objects is usually quite accurate as it is based on the metadata definitions, and will not contain "fake" data objects like the _Links_ data object we saw above.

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

However, if child resources are retrieved in a separate REST call and not included in the payload of the parent,the Accessor drop down list will be empty.  For example, in the sample Toplink/EclipseLink payload we showed before, the employees working in a department are not included in the payload that returns the department data, instead a separate REST resource must be invoked to get the employee data for a specific department. 

Step7

Un such a case, we can set-up this parent child relation manually so we can build master-detail screens in the mobile user interface. To create this one-to-many relationship between department and its employees, we click the green plus icon and fill the accessor fields as shown below:

Step7a

Note that the Child Accessor Resource field is prepopulated with the resource we used to identify the employee data object in step 4 of the wizard, which is the correct value in our example. We have set the Child Accessor attribute to employees, which means a getEmployees method will be generated in the department data object, and an employees collection will show under the department node in the data control that we will create later on. After clicking OK the wizard page looks like this:

Step7b

Now we need to define the attribute mapping for this relationship. As you can see, there is no departmentId attribute on the employee data object. However, we need such an attribute so we can restore the one-to-many relationship when running in offline mode. In other words, we need to set up a foreign key relationship between the underlying department and employees tables which will be created by the persistence runtime code when we start the application for the first time. We do this by selecting only the departmentId parent attribute and then clicking on the Add button. This will add a departmentDepartmentId attribute to the employee data object (and a column in the underlying table).
Step7c
Although this attribute is not included in the REST payload when querying the employee details for a department, the persistence runtime code will populate this attribute (and underlying column value) based on the department instance for which the employee details are retrieved.
We also want to display the manager name with a department, so we need to define a one-to-one relationship between department and employee. We click the green plus icon again, and now we define the employee data object as the parent and the department data object as the child.
ParentAccessor
This time we define the parent accessor instead of the child accessor. This is because we want a getManager method in the department data object. We do not need a getManagedDepartments method in the employee data object because the user interface will not show a list of departments managed by an employee. So, indeed, whether or not you need to specify parent and/or child resources depends on the user interface requirements. If you are not (yet) sure about these UI requirements, you can stay on the safe-side and define both accessors. The persistence runtime will only invoke the associated REST resource when the data is actually requested by the user interface.
After clicking OK in the accessor dialog, we need to select the employeeId parent attribute and click the Add button so we can restore this one-to-one relationship in offline mode as well.
Step7e
Now both the department and employee data object have an additional parent-populated attribute. You might have noticed that the name of this attribute is the name of the data object suffixed with the selected parent attribute name.To get clean attribute names it is better to change these attribute names. We can do this by clicking the Back button, select the department data object and rename the employeeEmployeeId attribute to managerId.
Step7f
Likewise, we should rename the departmentDepartmentId attribute in the employee data object to just employeeId. When we click Next we can see the new attribute names in the parent and child attribute lists.
Step7g
We can now click Next  to advance to step 8 of the wizard. On this wizard page we can define the various REST resources and associated HTTP method that should be used for the various read and write actions.
Step8
For the employee service, the resources look slightly different, there is no Find All Resource specified because the employees are retrieved through the child accessor resource we defined before.
Step8a
Note that if your user interface also should provide direct access to all employees, you can still add a Find All Resource here (which would be /query/Employee.findAll). Also note the date/datetime format should match the format of the data attributes in the payload. In the Sort Order field you can define a comma-separated list of attribute names. You can suffix the attribute name with ” desc” to get a descending sort for the attribute. Note that the sort order specified here is the default order in the user interface. The persistence runtime code makes it easy to add UI controls to change the sort order at runtime.
The Quick Search Resource is useful for large data sets. For a large data set you typically do not want to execute a Find All Resource that brings in all instances, as this might cause your device to go out of memory. In such a situation you define a quick search facility in the user interface that will bring in only the instances that match the search criterium. When your data set is not that big, and you use the Find All Resource to get all instances at once, you can execute a quick search filter directly against the on-device SQLite database which is very fast as no web service needs to be invoked.
As discussed above, the Get Canonical Resource is useful in a situation where you have a data object with many attributes, and you only want to bring in all the attributes once a specific data object instance has been selected from a list.
In step 9 of the wizard we can specify parameters and their values for the various REST resources that we defined in step 8. The wizard provides some smart defaulting, but it is good practice to check whether these defaults also make sense in your specific situation.
Step9
Any path parameters, enclosed in curly brackets, that you used in the REST resources specified on the previous page will be pre-displayed. Using the Add button you can add additional query parameters. REST resources that perform a POST, PUT or PATCH typically do not use parameters but instead send the data as a JSON object or JSON array in the payload.In such a case you need to check the Send Serialized Data Object as Payload checkbox.
Step9a
The persistence runtime automatically populates the resource parameter values based on the Value Provider you choose in this wizard:
DataObjectAttribute: Populates the parameter with the value of a data object attribute. When using this value provider, you need to set the attribute name using the drop down list in the next column. The data object whose attributes are displayed in the drop down list are determined by the usage of the resource. For example, the above resource returns the employees within a department, so it is assumed you want to select an attribute from the department data object to set the context for the employees list.
SerializedDataObject: If the data that must be persisted should be sent through a dedicated parameter, you choose this setting. With this value provider, the other columns should remain empty.
LiteralValue: Populates the parameter with a literal value specified in the Literal Value column.
ELExpression: Populates the parameter with a value obtained by evaluating an EL Expression. You specify the EL Expression in the Literal Value column. You can use EL Expressions with any scope (applicationScope, pageFlowScope, viewScope, deviceScope, preferenceScope) but it is your own responsibility that the expression is valid in the execution context of the REST service call. Remember that when making transactions in offline mode, the REST service will be invoked later and the EL expression context will then be determined by the task flow and page that triggers the data synchronization.
SearchValue: Populates the parameter with the value of the quick search value entered in the user interface. You will typically use this value provider only with the Quick Search Resource that you can define in step 8.
Step10
On this last wizard page you can define the Java packages in which the data object classes and service classes will be generated. If you run the wizard again using the same data object names, for example because payload structures have changed, you can configure whether existing Java classes should be overridden. Note that any custom code that you added to a class will be lost when you regenerate the class. The Overwrite Service Object Classes checkbox is unchecked by default because the service class typically does not need to change when payload structures change, and this is also the class that most likely contains custom code that you added after generation.
When clicking Finish the wizard generator log shows all the files that have been generated:
GeneratorLog
We can inspect the generated files by opening them through the navigator window






SOAP wizard

The starting point of this wizard is the selection of a SOAP web service data control that you created using the standard JDeveloper Web Service Data Control (SOAP/REST) wizard. 

When clicking Next,the wizard will inspect the payload of the various methods in the web service data control and present a list of candidate data objects that you might want to use in your application. 

You will typically modify the class name for each data object to get descriptive, singular class names generated. 

On the next wizard page, the attributes of each selected data object are presented, You can change the key, required, name, Java type and DB column type of each attribute as desired. However, since the type information is based on the XSD of the web service, you typically can leave the defaults values as they are. 

On the child accessors page, you can specify attribute mappings for parent-child relationships between data objects. The suggested parent-child relations are based on the structure of the web service payload. This relationship is used at runtime to query detail collections from the SQLIte database so parent-child relationships can be restored when working with cached data. In the screen shot above, we map the countryId from the Location data object to the countryId attribute from the Country data object. Note that the wizard allows you to only select a parent attribute. This is useful when the child data object does not include the attribute that refers to the parent. This is quite common as the web service payload is sent in hierarchical format and including the countryId in the Location data object is redundant. If no child attribute is selected, clicking the Add button will add an additional attribute to the child data object which will be auto-populated at runtime by the AMPA framework code. On the CRUD Methods page you specify which data control method should be invoked for each of the CRUD operations. The drop down lists shows all the available data control methods. 

In addition, you can specify the sort order and the the format for date and datetime attributes included in the payload. The CRUD method information is read at runtime by the generic runtime code included in the extension. For example, when inserting or updating a data object in the mobile user interface, the runtime code will execute the appropriate SQL statement against the local SQLIte database and will invoke the corresponding data control method when online. In offline mode, a pending data sync action will be registered that can be used later on to synchronize the data with the remote server when the user is online again. On the CRUD Method parameters page, you specify the how each parameter of the data control methods selected on the previous wizard page must be populated. In this example we use an ADF BC SDO SOAP web service, where the create, update and remove methods all take just one parameter which contains the data object serialized into XML format. For more complex web service methods, you can also choose to populate the parameter with the value of a data object attribute, a literal value, the value produced by an EL expression, or the value of the quick search field. Here is a screen shot of a the same wizard page when using an AuraPlayer web service. 