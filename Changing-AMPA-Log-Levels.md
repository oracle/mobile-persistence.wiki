The AMPA runtime includes logging statements at different levels.
To help diagnosing a problem, you might want to lower the logging levels in the MAF logging.properties file

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Loggin.properties.png)

To get the lowest level of logging possible, set properties `oracle.adfmf.util.logging.ConsoleHandler.level` and `oracle.adfmf.application.level` to `FINEST`:

    # default all loggers to use the ConsoleHandler
    .handlers=java.util.logging.ConsoleHandler
    # default all loggers to use the SimpleFormatter
    .formatter=java.util.logging.SimpleFormatter
    # default ConsoleHandler logging level to SEVERE
    oracle.adfmf.util.logging.ConsoleHandler.level=FINEST
    
    oracle.adfmf.util.logging.ConsoleHandler.formatter=oracle.adfmf.util.logging.PatternFormatter
    oracle.adfmf.util.logging.PatternFormatter.pattern=[%LEVEL% - %LOGGER% - %CLASS% - %METHOD%] %MESSAGE%
    
    #configure the framework logger to only use the adfmf ConsoleHandler
    oracle.adfmf.framework.useParentHandlers=false
    oracle.adfmf.framework.handlers=oracle.adfmf.util.logging.ConsoleHandler
    oracle.adfmf.framework.level=SEVERE
    
    #configure the application logger to only use the adfmf ConsoleHandler
    oracle.adfmf.application.useParentHandlers=false
    oracle.adfmf.application.handlers=oracle.adfmf.util.logging.ConsoleHandler
    oracle.adfmf.application.level=FINEST

In the JDeveloper log window you will then see AMPA log messages like this:

    [INFO - oracle.adfmf.application - RestJSONPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.RestJSONPersistenceManager] Cannot find JSON element managerId in payload
    [FINEST - oracle.adfmf.application - RestJSONPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.RestJSONPersistenceManager] Executing getJSONElement
    [INFO - oracle.adfmf.application - RestJSONPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.RestJSONPersistenceManager] Cannot find JSON element employees in payload
    [FINE - oracle.adfmf.application - AbstractPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.AbstractPersistenceManager] Entity with key [Ljava.lang.Object;@760a799d NOT found in entity cache
    [FINE - oracle.adfmf.application - DBPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager] Entity with key [Ljava.lang.Object;@760a799d not found in entity cache, now checking database
    [FINE - oracle.adfmf.application - DBPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager] Executing SQL statement SELECT ID,NAME,LOCATION_ID,MANAGER_ID FROM DEPARTMENT WHERE ID=?
    [FINE - oracle.adfmf.application - DBPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager] Entity with key [Ljava.lang.Object;@760a799d NOT found in database
    [FINE - oracle.adfmf.application - DBPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.DBPersistenceManager] Executing SQL statement SELECT 1 FROM DEPARTMENT WHERE ID=?
    [FINE - oracle.adfmf.application - RestJSONPersistenceManager - oracle.ateam.sample.mobile.v2.persistence.manager.RestJSONPersistenceManager] handleResponse for oracle.ateam.demo.hrmcs.application.model.Department: 140 ms
    [FINE - oracle.adfmf.application - EntityCRUDService - oracle.ateam.sample.mobile.v2.persistence.service.EntityCRUDService] Executing refreshEntityList
    [FINE - oracle.adfmf.application - Entity - oracle.ateam.sample.mobile.v2.persistence.model.Entity] Executing refreshUI
    [FINEST - oracle.adfmf.application - TaskExecutor - oracle.ateam.sample.mobile.util.TaskExecutor] No more background tasks running in TaskExecutor: 0


 To get less excessive logging, you can also set these properties to `FINE` or `INFO`.