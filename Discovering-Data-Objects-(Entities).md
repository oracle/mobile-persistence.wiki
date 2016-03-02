On this wizard page, you have four options to discover the data objects (entities) that you want to use in the application:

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

[[Next|Selecting Data Objects]]