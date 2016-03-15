Oracle MAF uses the concept of [data change events](http://docs.oracle.com/middleware/maf222/mobile/develop-maf/GUID-40365F8F-B643-4770-BEF9-2A336E8BBB71.htm#ADFMF730) to notify the user interface when the underlying data structure has changed. There are two types of change events supported:
* [PropertyChangeSupport](http://docs.oracle.com/middleware/maf222/mobile/api-ref/oracle/adfmf/java/beans/PropertyChangeSupport.html)
* [ProviderChangeSupport](http://docs.oracle.com/middleware/maf222/mobile/api-ref/oracle/adfmf/java/beans/ProviderChangeSupport.html)

The `PropertyChangeSupport` object can be used to notify the user interface when an individual attribute (property) has changed. The `ProviderChangeSupport` object can be used to notify the user interface when a data structure "provider" has changed. The typical example is a getter method that returns a list of data objects (entities). If entries in the list are added/removed or existing entries updated, you can use the ProviderChangeSupport object to send a notification to the user interface about this change. 

AMPA includes out-of-the-box support for both types of change events. Each generated data object (entity), extends from the `Entity` superclass which in turn extends from the `ChangeEventSupportable` class, which contains instances of both PropertyChangeSupport and ProviderChangeSupport as well as the corresponding add/remove methods to register these instance as change event listeners. Each generated entity service class extends from the EntityCRUDService class which also extends from the `ChangeEventSupportable` class.  
This means that if you want to send a data change event from your entity class or entity service class, you should call the corresponding getter method to get hold of the instance to send your change event:
* getPropertyChangeSupport()
* getProviderChangeSupport()

_You should **NOT** include your own instance of propertyChangeSupport or providerChangeSupport in an entity or entity service class. **This might break the built-in runtime code in AMPA to refresh the user interface**. Always use the above getter methods._

By default, each entity service class has a getter method that returns a list of entities. For example, the `DepartmentService` class includes the following generated method:

    public List<Department> getDepartment() {
      return getEntityList();
    }

When a REST call has been made to get the latest list of departments, AMPA will automatically refresh the UI, this happens in method `setEntityList` in the `EntityCRUDService` superclass. This method calls another method generated in the `DepartmentService` class to find out which property name should be used in the `fireProviderRefresh` method call :

    protected String getEntityListName() {
      return "department";
    }

You can learn a few things from this:
* If you have written custom logic to change the content of the department list, you can simply call `setEntityList` to refresh the user interface with these changes.
* If you rename the generated method `getDepartment` to the more appropriate plural name `getDepartments`, you also need to change the method `getEntityListName` to return "`departments`" instead of "`department`", otherwise the standard AMPA UI refresh code will no longer work. 
* If you have added your own getter list methods to the entity service class to provide multiple filtered views on your set of entity instances, you can override method `setEntityList` to ensure your filtered lists are also refreshed in the user interface when a REST call has been completed. See section [[Using Filtered Entity Lists]] for more information on how to do this.
 
To refresh the user interface in a form layout where only one entity instance is displayed, you need to use property change events as provider change events only refresh list views. While each entity includes the `PropertyChangeSupport` instance to send a property change event as explained above, the generated setter methods in your entity instances do not send change events by default. You are free to add this code yourself, as long as you use the `getPropertyChangeSupport()` method:

    public void setName(String name)
    {
      String oldValue = this.name;
      this.name = name;
      getPropertyChangeSupport().firePropertyChange("name", oldValue, name);;
    }

If you want to refresh all properties (attributes) of an entity instance, you can also use the AMPA convenience method `EntityUtils.refreshEntity` which takes an entity instance as its only argument.

### Sending Data Change Events in a Background Thread
When sending data change events in a background thread, you need to flush these data change events to the UI layer by calling `AdfmfJavaUtilities.flushDataChangeEvent`. Furthermore, MAF requires you to use the MafExecutorService to prevent deadlocks when sending change events in a background thread. The `execute` method of MafExecutorService accepts a runnable as argument and you can use a Java 8 lambda expression to pass in the code:

    public void setName(String name) {
      String oldValue = this.name;
      this.name = name;
      if (AdfmfJavaUtilities.isBackgroundThread()) {
        MafExecutorService.execute(() ->
           {
             getPropertyChangeSupport().firePropertyChange("name", oldValue, name);
             AdfmfJavaUtilities.flushDataChangeEvent();                     
             
           });        
      }
      else {
        getPropertyChangeSupport().firePropertyChange("name", oldValue, name);        
      }
    }

Instead of writing all this code for each attribute you want to refresh, you can also use a convenience method `refreshUI` provided by AMPA to send property change events. This method is available on the entity and takes a list of attributes for which you want to send data change events:

          List<String> attrs = new ArrayList<String>();
          attrs.add("name");
          attrs.add("managerId");
          refreshUI(attrs);

The `refreshUI` method takes care of using the `MafExecutorService` and flush the data change events when running in a background thread. 






   