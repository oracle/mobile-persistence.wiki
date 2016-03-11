AMPA allows you to make transactions in offline mode. A transaction in this context is a method invocation on an entity service class that should result in a REST call that create, modifies or deletes data.   

This is how this works: if you invoke the `save[EntityName]` or `remove[EntityName]` method, or a [[Custom REST Call method|Adding Custom REST Calls]] on your entity service class, then AMPA will first check whether there is a corresponding REST resource that should be called for this. If there isn't then it is simple: the transaction will only be executed against the on-device SQLite database if applicable.

If there is a REST resource that should be called, AMPA creates a so-called _data sync action_. This data sync action holds the type of transaction that should be executed (Insert, Update, Remove or a Custom action) and all data of the entity instance for which the transaction should be executed.
If the device is online, AMPA will directly start a synchronization action, which causes the REST call to be executed. If the device is offline, and offline transactions are enabled for this data object in the [[Runtime Options| Setting Runtime Options]] panel, then the data sync action is registered and stored as a pending sync action. AMPA will synchronize it later when the device is online again, see below for more info on when AMPA performs this synchronization.

If offline transactions are disabled, AMPA will throw an exception "Device if offline" and nothing will happen. You typically should prevent this exception to be thrown by disabling the user interface controls that trigger a transaction when the device is in offline mode, since you do not want support for offline transactions.


##Understanding How Pending Sync Actions Are Stored
 
##Understanding How Pending Data Sync Actions Are Synchronized

##What Happens with 