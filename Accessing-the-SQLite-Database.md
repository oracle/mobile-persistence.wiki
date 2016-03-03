AMPA provides you with a convenient and comprehensive API to access the on-device SQLite database within your mobile application. Using this API, the database connection management is handled for you, and there is no need to write low-level JDBC statements.  
As explained in the section [[Understanding the AMPA Runtime Persistence Architecture | RuntimeArchitecture]], all interaction with the local database is delegated to the [DBPersistenceManager](https://htmlpreview.github.io/?https://raw.githubusercontent.com/oracle/mobile-persistence/development/Projects/Framework/Runtime/javadoc/oracle/ateam/sample/mobile/v2/persistence/manager/DBPersistenceManager.html) class. So, all the methods you need to access the database are present in this class.

To get an instance of the DBPersistenceManager class, you can simply use the default constructor:

`DBPersistenceManager pm = new DBPersistencemanager();`

In the context of an entity CRUD service class, you can also call `getLocalPersistenceManager()`, this will return an instance of DBPersistenceManager, or a subclass if you registered a custom local persistence manager in the [[Runtime Options|Setting Runtime Options]] panel of the AMPA wizards.

You can access the database in two ways:
* Using the entity-based API
* Using SQL 

##Using the Entity-Based API
With the entity based API you can use the following methods to retrieve an entity or a list of entities:
###findAll
This overloaded method takes a class or class name as argument and returns a list of all entities:

`List<Department> departments = pm.findAll(Department.class); `

###find
This overloaded method returns a filtered list of entities. There are various ways to specify your filter conditions. We will explain them using some code samples:

`List<Employee> emps = pm.find(Employee.class,"king");`

This is a "quick search" method, it will return all employees where at least one of the String attributes (firstName, lastName, emailAddress, etc) starts with "king" (case insensitive). This translates to use of the SQL LIKE operator where the search value is suffixed with %. 

`List<String> searchAttrs = new ArrayList<String>();`
`searchAttrs.add("firstName");`
`searchAttrs.add("lastName");`
`List<Employee> emps = pm.find(Employee.class,"king",searchAttrs);`

> aap
> noot
> mies

This is also a "quick search" method which allows you to specify the search attributes, it will return all employees where at least one of the attributes passed in as list in the 3rd argument starts with "king" (case insensitive). 





  