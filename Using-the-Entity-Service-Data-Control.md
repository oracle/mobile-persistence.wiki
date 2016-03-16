In this section we will discuss how you can use the bean data control that you created on top of your entity service classes to build AMX pages with complete CRUD functionality. 

## Creating a List Layout
To create a list view page you can drag and drop the collection element named after the entity from the data control palette onto your page as a **MAF List View**. 

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/DCListView.png)

Note that by default the list view will only show data if you have checked the **Auto-Query** checkbox on the [[Runtime Options|Setting Runtime Options]] panel in the wizard and the **Find All Resource** has been defined in the [[CRUD Rest Resources|Defining CRUD REST Resources]] panel. If this is not the case, it is your own responsibility to execute a data control method that triggers a REST call that receives the data you want to show in the list view. 
You can do this by executing a method activity in your task flow before you navigate to the list view page, or you can add a button to the page that executes such a method.

### Filtering the List
To filter the rows shown in the list view, you have the following options:
* Use the AMPA standard quick search functionality
* Add your own custom filter method to the entity service class. 

To use the standard AMPA quick search functionality, you drag and drop the `find[EntityName]` method as a **MAF parameter Form** into your AMX page.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/DCQuickSearch.png)

This will create both a quick search input field and a button to execute the `find[EntityName]` method.
The value entered in the quick search field is then used to query rows in the underlying table in the SQLite database. The query is case-insensitive and by default AMPA will search each VARCHAR column in the table that has a value that starts with the quick search value. If at least one column has a match, the row is added to the query result.
You can instruct AMPA to only search a specific set of columns rather than all VARCHAR columns. You can do this by overriding method `getQuickSearchAttributeNames` in your entity service class. Here is an example that only searches for employee first name and last name:

    @Override
    protected List<String> getQuickSearchAttributeNames()
    {
      List<String> attrs = new ArrayList<String>();
      attrs.add("lastName");
      attrs.add("firstName");
      return attrs;
    }

Note that we specify the entity attribute names, not the underlying table columns names.

If you want to create a custom search area in your page, for example, you want two search fields to filter on employee last name and job title, then you can create a custom method like this in your service class:

    public void findEmployees(String lastName, String jobTitle)
    {
      DBPersistenceManager pm = new DBPersistenceManager();
      Map<String,String> searchAttrs = new HashMap<String,String>();
      searchAttrs.put("lastName",lastName);
      searchAttrs.put("jobId",jobTitle);
      List<Employee> result = pm.find(Employee.class,searchAttrs); 
      setEntityList(result);
    }

You can then drag and drop this method from the data control as a **MAF Parameter Form** to get the two search fields.
For more filter options see section [[Using Filtered Entity Lists]].

##Creating a Form Layout


