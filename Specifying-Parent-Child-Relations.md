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

[[Next|Defining CRUD REST Resources]]
