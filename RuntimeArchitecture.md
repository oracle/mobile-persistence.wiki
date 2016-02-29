# Understanding the AMPA Runtime Persistence Architecture

The following diagram shows the runtime architecture of AMPA:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/RuntimeArch.png)

In this diagram, we assume that the REST services that we call are about reading and writing department information.
The `DepartmentService` class is the class that provides the CRUD actions and other custom actions that operate on the `Department` entity class. The department class has getter/setter methods for the department attributes that map to corresponding attributes in the REST request and response payloads, and the DEPARTMENTS table has columns that map to the department class attributes. The triangular mapping information between DB table columns, Java class attributes and REST payload attributes are stored in the persistence-mapping XML file.  

The DepartmentService class extends from the AMPA framework class [EntityCRUDService](http://htmlpreview.github.io/?https://github.com/oracle/mobile-persistence/blob/development/Projects/Framework/Runtime/javadoc/oracle/ateam/sample/mobile/v2/persistence/service/EntityCRUDService.html).


a class that
We identify two types of classes in this layer:
- data object classes or entities
- service classes that provide the CRUD actions and other custom actions that operate on the data objects
In addition, this layer contains the following artefacts:
- a SQL DDL file to create the SQLIte database on the fly when running nth app for the first time
- a persistence-mapping XMKL files that holds the information