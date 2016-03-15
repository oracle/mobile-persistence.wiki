Every entity (data object) must have a primary key. This is required to ensure that rows in the SQLite database can be uniquely identified. The primary key is also used to managed the entity cache. AMPA runtime uses an entity cache to minimize object creation and to prevent that multiple instances of the same entity are created.

To retrieve a specific entity instance from the cache, you can use the following method:

`EntityCache.getInstance().findByUID(Class entityClass, Object[] key)`

To retrieve an entity from either the cache or the DB if it is not yet cached, you can use the following method in `DBPersistenceManager` class:

`findByKey(Class entityClass, Object[] key)`

The primary key can be a composite key consisting of multiple attributes/columns. This is why the `key` argument in the above methods takes an object array.

If the primary key is a single numeric attribute, you can have AMPA auto-generate a primary key for you by checking the **Generate Primary Key** checkbox in the [[Runtime Options|Setting Runtime Options]] panel of the wizard.
AMPA will query the SQLite DB for the current maximum value and increment this value with 1 when the insertEntity method on the DBPersistenceManager is called, either by the framework, or by your custom code.

You can also generate a primary key yourself, by using the following method:

`EntityUtils.generatePrimaryKey(Entity entity, int increment)`

Note that this method will only work if you checked the **Generate Primary Key** checkbox for the data object as it checks this flag in persistence-mapping.xml.

##How AMPA Handles Server-Derived Primary Key Values
The primary key value that you must create or generate for new entity instances can be regarded as a _temporary_ primary key. Obviously, this primary key is not guaranteed to be unique at the server-side. Typically, when you invoke a REST service that inserts the entity to the remote server (the **Create Resource** you specified in the wizard), the remote server will generate a truly unique primary key. 

_If the REST call that inserts the entity returns the entity with the new server-derived values in the response, then AMPA will automatically update the temporary primary key with the server-derived key. It will delete the database row with the temporary primary key and insert a new row with the server-derived key, and it will update the entity cache as well._

So, to benefit from this AMPA feature you should make sure that the **Create Resource** endpoint does return the full entity in the response. 

##SQLite Auto-Increment Functionality
SQLite also provides a facility to [auto-increment the primary key](https://www.sqlite.org/autoinc.html).
However, as explained above, AMPA uses the primary key to identify the instance in the entity cache, and to update existing rows in SQLite when the latest data are fetched from the server. So, it is better to specify the primary key using one or more attributes that are included in the payload coming from the remote server, and not use the auto-increment functionality. 
For entities where no existing entity instances are retrieved from the server, in other words, there is no GET resource called to load data into SQLite, it is fine to the SQLite auto-increment functionality.
