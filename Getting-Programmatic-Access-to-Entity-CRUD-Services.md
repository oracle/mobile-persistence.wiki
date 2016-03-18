You typically create a data control for your entity CRUD service classes, so you can create the user interface in a visual way using drag and drop. There are also situations where you want to get hold of an entity CRUD service in Java code, for example in a managed bean or in a lifecycle listener method.

One way to do this, is by simply instantiating a new instance of your service class like this:

    DepartmentService service = new DepartmentService(); 

Note however that this will trigger a REST call if you have set **Auto Query** to true in the [[Runtime Options|Setting Runtime Options]] panel and you specified the **Find All Resource** in the [[CRUD REST Resources|Defining CRUD REST Resources]] panel. If you do not want this auto query to happen for this instance you are creating programmatically, you can use the constructor that takes `autoQuery` as a boolean argument:

    DepartmentService service = new DepartmentService(false); 

If you do want this auto-query to happen, you might be tempted to write code like this:

    DepartmentService service = new DepartmentService(); 
    List<Department> deps = service.getDepartment();
    // do something with the deps

This will not work reliably if the REST call is executed in the background which happens when the **Remote Read in Background** checkbox is checked in the runtime options panel. In that case, the `getDepartment()` method call will only return the departments stored in local DB (if any), as the REST call is still executing in a background thread.

So, typically the safest way is to use the following constructor which is also auto-generated in latest release of AMPA:

    public DepartmentService(boolean doRemoteReadInBackground, boolean doRemoteWriteInBackground)
    {
      super(false);
      setDoRemoteReadInBackground(doRemoteReadInBackground);
      setDoRemoteWriteInBackground(doRemoteWriteInBackground);
    }

This constructor will call super with the `autoQuery` argument set to false, and will set the `remoteReadInBackground` and `remoteWriteInBackground` properties as specified in your constructor call. In other words, using this constructor you can get an instance that ignores the settings made in the runtime options panel (and that are stored in `persistence-mapping.xml`)

    DepartmentService service = new DepartmentService(false,false); 
    // get latest department list from server by making synchronous REST call
    service.findAllDepartmentRemote; 
    // get a handle in the department list
    List<Department> deps = service.getDepartment();
    // do something with the department list

In managed bean Java code, you might need access to the _same entity CRUD instance_ as used by the data control. You can do this using the following convenience method: 

    DepartmentService service = (DepartmentService) EntityUtils.getEntityCRUDService(Department.class);

This method will lookup a data control instance by the name of your entity CRUD service class. Be aware though, if you use this method without the data control being instantiated yet (read: used on an AMX page), it will create a new instance using the default constructor which might trigger an undesirable REST call as explained above. Note that a data control instance lives in the context of a MAF feature, if you have used the same data control in AMX pages of two distinct features, you will have two instances of the underlying service class. The feature context in which you execute the `getEntityCRUDService` method will determine which instance is returned.

Also remember the advice we gave in section [[Overview of Development Process|DevelopmentProcess]]: move as much logic as possible into your service class, this will reduce the need to get a handle on the data control instance in your managed bean code. If you find yourself evaluating lots of value binding and method binding expressions, and subsequently executing lots of these method bindings, you might want to rethink your coding strategy.

Finally, if you only need access to the local SQLite database in your custom Java code and do not require any REST calls to be made, you do not have to create an entity CRUD service instance. You can directly instantiate `DBPersistenceManager` class and query or manipulate any entity type you like. See section [[Accessing the SQLite Database]] for more info.