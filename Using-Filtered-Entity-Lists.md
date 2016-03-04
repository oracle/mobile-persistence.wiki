By default, the generated entity CRUD service classes have one getter method that returns a collection of entity instances. For example, the `DepartmentService` class has the following method 

    public List<Department> getDepartment() {   
      return getEntityList(); 
    }  

The list returned is stored in a private member variable entityList in the EntityCRUDService superclass.
If you have checked the **Auto Query** checkbox in the [[Runtime Options|Setting Runtime Options]] panel, then by default this list contains all entity instances, retrieved from the local database and/or by invoking the **Find All** REST resource.  

To filter this list based on a quick search field in the user interface, you can use the find[entityName] method, which is also generated in the entity CRUD service class. You can drag and drop this method from the data control palette onto your AMX page which will provide you with a search field and a button to invoke the method.
When this button is invoked the find[entityName] method in the Entity CRUD service class delegates to the find method in the `DBPersistenceManager` class , see section [[Accessing the SQLite Database]] for an explanation of how this find method works.  The result returned by this database finder method is then stored as the new content of the entityList member variable and a data change event is send to the user interface so the list will repaint correctly after clicking the quick search button.
 
 by calling the `setEntityList()` method.
