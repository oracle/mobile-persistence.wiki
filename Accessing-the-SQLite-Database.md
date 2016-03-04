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

This is also a "quick search" method which allows you to specify the search attributes, it will return all employees where at least one of the attributes passed in as list in the 3rd argument starts with "king" (case insensitive). 

`Map<String,String> searchAttrs = new HashMap<String,String>();`
`searchAttrs.put("firstName","Steven");`
`searchAttrs.put("lastName","King");`
`List<Employee> emps = pm.find(Employee.class,searchAttrs);`

This is a search method which allows you to specify separate values for each attribute you want to search on, it will return all employees where the firstName equals "Steven" and the lastName equals "King". The query is case sensitive. 

###findByKey
This method returns one entity based on its primary key:

`Department dep = (Department) pm.findByKey(Department.class, new Object[]{10});`

This will first check the entity cache, and the department with id 10 does not exist in the cache, it will query the database. If you do not want to check the cache, you add a third boolean argument `checkEntityCache`:

`Department dep = (Department) pm.findByKey(Department.class, new Object[]{10}, false);`

###insertEntity
Use this method to insert a row for a new entity instance:

`pm.insertEntity(department, true);`

If the second `doCommit` argument is true, the row will be auto-committed. If you set it to false, you need to call pm.commit() later on. If the primary key value of the entity is not yet set and in the [[Runtime Options|Setting Runtime Options]] panel you have checked the **Generate Primary Key** checkbox, then AMPA will set the primary key attribute for you.

###updateEntity
Use this method to update a row that corresponds to an existing entity instance:

`pm.updateEntity(department, true);`

If the second `doCommit` argument is true, the row will be auto-committed. If you set it to false, you need to call pm.commit() later on.

###removeEntity
Use this method to delete a row that corresponds to an existing entity instance:

`pm.removeEntity(department, true);`

If the second `doCommit` argument is true, the row will be auto-committed. If you set it to false, you need to call pm.commit() later on.

###deleteAllRows
Use this method to delete all rows in the table that maps to the entity class passed in:

`pm.deleteAllRows(Department.class);`

##Using SQL

If the above entity-based API does not provide an option to execute the SQL statement you need, you can specify custom SQL statements. We distinguish between SQL SELECT and SQL DML statements

##Using SQL SELECT Statements
If the result of your SELECT statement needs to be converted to an entity or entity list, you should code like this:

 

  