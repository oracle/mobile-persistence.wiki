AMPA provides you with a comprehensive API to access the on-device SQLite database within your mobile application.
As explained in the section [[Understanding the AMPA Runtime Persistence Architecture | RuntimeArchitecture]], all intercation with the local database is delegated to the [DBPersistenceManager](https://htmlpreview.github.io/?https://raw.githubusercontent.com/oracle/mobile-persistence/development/Projects/Framework/Runtime/javadoc/oracle/ateam/sample/mobile/v2/persistence/manager/DBPersistenceManager.html) class. So, all the methods you need to access the database are present in this class.

You can access the database in two ways:
* Using the entity-based API
* Using SQL statements
  