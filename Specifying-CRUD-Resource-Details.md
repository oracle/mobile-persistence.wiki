In step 9 of the wizard you can specify resource details, including query and path parameters and their values for the various REST resources that you defined in the previous page. The wizard page uses some smart defaulting, but it is good practice to check whether these defaults also make sense in your specific situation.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step9.png)

To understand all the options in this page, we have to distinguish between GET (read) and non-GET (write) resources as some fields only apply to one type of resource, or have a different meaning depending on the type of resource. 

##Specifying GET (Read) Resource Details
If you check the **Delete Local Rows** checkbox and the GET resource is used as **Find All Resource**, then all rows in the table created for the corresponding data object (entity) will be removed just before the REST call is executed. This is useful to ensure that any obsolete rows that are no longer included in the GET response payload do not remain visible in the mobile app just because that data was downloaded before.
If you check the **Delete Local Rows** checkbox and the GET resource was defined in **Parent-Child Accessor** dialog to retrieve child data objects, then all those child rows will be removed just before the REST call is executed.

The **Payload List Element Name** can be used to instruct AMPA how to find the actual array of JSON objects representing the resource data object in the response payload. For example, if the response payload looks like this:

`{"departmentList":[{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103},
{"departmentId":20,`
 `"departmentName": "Marketing",`
 `"locationId": 1400,`
 `"managerId": 102}
 ]}`

then you should set the **Payload List Element Name** to `departmentList`. Note that `departmentList` doesn't have to be an attribute of the top-level JSON object, AMPA will recursively traverse the response object tree until it finds an object with this attribute name. You can leave this field blank if the response payload directly starts with the array you need.

The **Payload Row Element Name** field can be used to instruct AMPA how to find the correct JSON object within a specific array instance. For example, with the following response payload:

`{"departmentList":["department":{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}},
"department":{"departmentId":20,`
 `"departmentName": "Marketing",`
 `"locationId": 1400,`
 `"managerId": 102})
 ]}`

you would set the **Payload Row Element Name** to `department`. If you have to traverse a deeper nested object tree to get to the actual JSON object that AMPA should parse, you can use the dot notation in this field, like this: `departmentTopObject.department`

##Specifying non-GET (Write) Resource Details
The **Send Serialized Data Object as Payload** checkbox should usually be checked when making a PUT, POST or PATCH request. It might be checked with DELETE action as well, depending on how the delete is implemented at the server side.
By checking this checkbox, AMPA will create a request payload with key value pairs for each data object attribute that has the **Name in Payload** property set:

`{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}`

When you checked the **Send Serialized Data Object as Payload** checkbox, the **Send as Array** checkbox will be enabled, if you check this checkbox the JSON object that holds the key-value pairs is enclosed with brackets:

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

The **Payload Row Element Name** can be used to instruct AMPA to nest the actual JSON object with key-value paits inside another object. For example, if the request payload should look like this:

`{"department":{"departmentId":10,`
 `"departmentName": "Accounting",`
 `"locationId": 1400,`
 `"managerId": 103}}

then you should set the **Payload Row Element Name** to `department`.

If your request payload requires payload attribute names that are different from the GET (read) resource, you cannot specify these write-specific payload attribute names here. You then need to create your own remote persistence manager that subclasses the RestJSONPersistenceManager and override method `getPayloadKeyValuePairs`. You can register your custom remote persistence manager on the next page of the wizard, or register it later, see [[Modifying Persistence Mappings]].

##Adding Custom Resources
This wizard page can also be used to add so-called custom resources, a REST call you want to make that does not map to a standard find, create, update or delete action that you specified on the previous page. To do so, click the green plus icon at the right of the Resource dropdown list. A dialog window appears where you can define the custom resource:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step9a.png)

In the Entity CRUD service class that will be generated for the data object, a method will be added with the same name as you specified for the **Name** field in this dialog. Calling this method will invoke the REST resource. Custom methods are also included in data synchronization mechanism of AMPA, so, if you call the custom method in offline mode, it will be registered as a pending sync action and when you are online again, the REST call will be executed.

##Specifying Query and Path Parameters
Any path parameters, enclosed in curly brackets, that you used in the REST resources specified on the previous page, or in the **Parent-Child Accessors** dialog, will be pre-displayed. Using the **Add** button you can add additional query parameters. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step9b.png)

When AMPA runtime executes the REST resource, it automatically populates the resource query and path parameter values based on the Value Provider you choose in this wizard:
* **DataObjectAttribute**: Populates the parameter with the value of a data object attribute. When using this value provider, you need to choose a value from the **Data Object Attribute** drop down list. The data object whose attributes are displayed in the drop down list are determined by the usage of the resource. For example, the above resource returns the employees within a department, so it is assumed you want to select an attribute from the department data object to set the context for the employees list.
* **SerializedDataObject**: If the data that must be persisted should be sent through a query parameter rather than in the request body, you choose this setting. With this value provider, the other columns should remain empty.
* **LiteralValue**: Populates the parameter with a literal value specified in the **Value** column.
* **ELExpression**: Populates the parameter with a value obtained by evaluating an EL Expression. You specify the EL Expression in the **Value** column. You can use EL Expressions with any scope (applicationScope, pageFlowScope, viewScope, deviceScope, preferenceScope) but it is your own responsibility that the expression is valid in the execution context of the REST service call. Remember that when making transactions in offline mode, the REST service will be invoked later and the EL expression context will then be determined by the task flow and page that triggers the data synchronization.
* **SearchValue**: Populates the parameter with the value of the quick search value entered in the user interface. You will typically use this value provider only with the **Quick Search Resource** that you can define in step 8.

##Adding HTTP Header Parameters
The HTTP headers that you specified in **Discover data Objects** wizard page are by default applied to all resource that you have specified. If you want to remove such a header and/or add another header specific for one resource you can do this by clicking the Set Headers button

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step9b.png)

[[Next|Setting Runtime Options]]