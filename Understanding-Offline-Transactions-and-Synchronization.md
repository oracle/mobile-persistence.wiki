AMPA allows you to make transactions in offline mode. A transaction in this context is a method invocation on an entity service class that should result in a REST call that creates, modifies or deletes data.   

This is how this works: if you invoke the `save[EntityName]` or `remove[EntityName]` method, or a [[Custom REST Call method|Adding Custom REST Calls]] on your entity service class, then AMPA will first check whether there is a corresponding REST resource that should be called for this. If there isn't then it is simple: the transaction will only be executed against the on-device SQLite database if applicable.

If there is a REST resource that should be called, AMPA creates a so-called _data sync action_. This data sync action holds the type of transaction that should be executed (Insert, Update, Remove or a Custom action) and all data of the entity instance for which the transaction should be executed.
If the device is online, AMPA will directly start a synchronization action, which causes the REST call to be executed. If the device is offline, and offline transactions are enabled for this data object in the [[Runtime Options| Setting Runtime Options]] panel, then the data sync action is registered and stored as a pending sync action. AMPA will synchronize it later when the device is online again, and AMPA will preserve the exact sequence in which the transactions are made while synchronizing. See below for more info on when the AMPA data synchronization is triggered.

If offline transactions are disabled, AMPA will throw an exception "Device is offline" and nothing will happen. You typically should prevent this exception by disabling the user interface controls that trigger a transaction when the device is in offline mode, since you chose to disable offline transactions.

##Understanding How Pending Sync Actions Are Stored
If a data sync action cannot be synchronized because the device is offline, it is stored in a separate DB table in the SQLite database, the PENDING_SYNCH_ACTIONS table. In other words, the table corresponding to the entity of the data sync action (for example DEPARTMENTS table) is NOT used to store this information.
For example, if you deleted a department in offline mode, this row is no longer present in the DEPARTMENTS table. The associated data sync action to remove the row remotely using the corresponding REST call when the device is online again is stored in the PENDING_SYNCH_ACTIONS table. This way, the local SQLite table data always reflect the latest transactions performed by the end user, regardless of whether the REST calls has been executed already.
 
##Understanding When Pending Data Sync Actions Are Synchronized
When the device is online, and the application makes a REST call, then AMPA will **always** automatically synchronize any pending sync actions first. It doesn't matter what type of REST call it is, it can be a read (GET) request, or a write.
This automatic synchronization ensures that if a REST call is made, the REST call will never return obsolete data, any pending changes on your device are sent first to the server.
If the device just got online again, and no REST calls are made yet, then you can also explicitly invoke the data synchronization by calling the `synchronize` method in an entity service class. (This method is actually defined in the `EntityCRUDService` superclass). Note that it doesn't matter on which service class you invoke the `synchronize` method, it will process all pending sync action of all entities (data objects).

So, as you will understand from the above explanation, AMPA will NOT automatically start the data synchronization when the device goes online again. The reason for this is simple: Oracle MAF does not provide a Java hook when this "go-online" event happens. However, you could create this hook yourself: using the [Cordova network plugin](https://github.com/apache/cordova-plugin-network-information) you can set up a JavaScript callback handler which in turn can call your Java class where you can trigger AMPA data synchronization using the following statement:

      new DataSynchService().synchronize(true);

Note that this plugin is pre-installed with Oracle MAF.

### Switching Off Automatic Data Synchronization
It is possible to switch off automatic data synchronization and have the user explicitly start a synchronization action.
However, we do not recommend this as it can lead to stale data shown in your application. Here is a use case that would result in stale data:
* The user is online and gets the latest list of departments when starting the app
* The user modifies the name of department 10 in offline mode
* The user removes department 20 in offline mode
* The user create a new department 280 in offline mode
* The user leaves the app
* The user starts the app again in online mode and the latest list of departments is retrieved from the server while the 3 pending sync actions are not yet processed
* The user will now see the old department name of department 10 
* The user will now see department 20 again although he already removed it
* If checkbox **Delete Local Rows** was checked for the **Find All Resource** for department data object, then the new department 280 that he created has disappeared again.

Only when the user manually starts the synchronization action, will he see the latest data again including the changes he made in offline mode once he refreshes the department list again with latest data from the server (through a UI control or by restarting the app). Needless to say that this will lead to a confusing user experience. 

So, as a rule of thumb, you should only switch off automatic data synchronization for entities (data objects) that do not have GET REST calls specified that might override the latest "offline-only" data.

If you still want to switch off automatic data synchronization after having read the above, then here are the steps to do so:
* Create a new abstract Java class that extends the AMPA `EntityCRUDService` class. 
* Override method `synchronize` and comment out the call to `super.synchronize`, this method will do just nothing
* Have all your entity service classes extend from the subclass you just created, instead of directly subclassing `EntityCRUDService`
  
To explicitly trigger data synchronization, you can use the following statement:

      new DataSynchService().synchronize(true);

The boolean argument determines whether the synchronization happens in the background (value=true) or in the foreground (value=false).

##What Happens When a Data Sync Action Fails to Synchronize
When AMPA tries to synchronize pending sync actions by calling the corresponding REST resource, the REST call may return an error response for various reasons, for example, the server might be down, or some server-side business rule is violated. If this happens, AMPA will keep the data sync action, and will update it with the timestamp of the last synchronization attempt, as well as the latest synchronization error. It will then continue with the next data sync action in the list. So, when one data sync action fails, the other ones are still processed.  
When a new synchronization cycle is started, AMPA will retry to synchronize the previously failing data sync actions again. In theory, this can go on forever, there is no maximum number of retries.

AMPA deliberately applies this simple approach to failed sync actions. The reason is that the synchronization requirements of every mobile app are different, and AMPA cannot predict how the failed sync action should be handled. Maybe it should be removed automatically after x number of tries, maybe you want to inform the user of this removal, maybe the action to take depends on the error message returned by the server, maybe it should be removed after a fixed number of days, maybe you want to leave it to the user of your mobile app to remove failed sync actions, etc.

###Adding Custom Logic to Handle Failed Sync Actions
Once you have determined your policy for failed data sync actions, you might want to implement this policy in Java code. 
Here are the steps to do this:
* Create a Java class that extends from [DataSynchManager](https://htmlpreview.github.io/?https://raw.githubusercontent.com/oracle/mobile-persistence/development/Projects/Framework/Runtime/javadoc/oracle/ateam/sample/mobile/v2/persistence/service/DataSynchManager.html).
* Override method `dataSynchFinished`, this method has two arguments: a list of succeeded sync actions and a list of failed sync actions.
* Add the Java code you need to implement your synchronization policy to this method. Here is a very simple example that informs the user about the number of successful and failed sync actions:

.

     package application.model.service;
    
    import java.util.List;    
    import oracle.adfmf.framework.exception.AdfException;
    import oracle.ateam.sample.mobile.util.MessageUtils;
    import oracle.ateam.sample.mobile.v2.persistence.service.DataSynchAction;
    import oracle.ateam.sample.mobile.v2.persistence.service.DataSynchManager;
    
    public class MyDataSynchManager extends DataSynchManager {
    
      public DataSynchManager() {
        super();
      }
    
      @Override
      protected void dataSynchFinished(List<DataSynchAction> succeededDataSynchActions,
                                       List<DataSynchAction> failedDataSynchActions)  {
        int ok = succeededDataSynchActions.size();
        int fails = failedDataSynchActions.size();
        int total = ok + fails;
        MessageUtils.handleMessage(AdfException.INFO,
           total + " data synch actions completed. Successful: " + ok + ", Failed: " + fails);
      }
    
    }

* To instruct AMPA to use your own `MyDataSynchManager` subclass, you register this class in `mobile-persistence-config.properties`, which you can find in the `META-INF` folder of the `ApplicationController` project:    

    `datasync.manager.class=application.model.service.MyDataSynchManager`

##How AMPA Handles Data Synchronization Conflicts
Let's first clarify what we mean with synchronization conflicts. Data synchronization conflicts can occur when one device synchronizes transactions made before in offline mode while in the meantime the same data has been updated by somebody else. This "somebody else" might be another user using the same mobile app, but it also might be a user using a web application or legacy application that support transactions on the same data set.
Let's say we updated the name of department 10 in offline mode, then somebody else changed the name of that same department (or some other attribute of department) before our offline transaction was synchronized. Our transaction is now based on stale data, when we made the change we were not aware of the changes made in the meantime by this other person. What should happen? Well, actually this question is not relevant at all: there is no way AMPA can detect such a conflict in the first place, so no reason to bother about how such conflict should be handled!

So, AMPA will always try to synchronize the data sync action, regardless of whether it is now based on stale data. 

Now, while this hopefully makes sense to you, you are probably not satisfied with this solution, and right so. 
If you are building a mobile app where there is indeed a chance that multiple users work on the same data, then you need to identify and solve data synchronization conflicts at the _server side_.
And with _server side_ we mean the layer in your architecture that is "hit" by all your front-end applications that work on the same data set. For example, If you have a multi-channel solution with a mobile app, a web application and some back office application that all use and manipulate the same data, then you should implement the data synchronization policies in your [system of record](https://en.wikipedia.org/wiki/System_of_record) that stores the transactions. 
Implementing data synchronization policies in a mobile backend layer that is not used by all front-end applications would not be safe, as transactions made by front-end apps that do not use this layer would become "invisible" and could lead to concurrent updates that should have been prevented. The only way to make this scenario safe is to have the mobile backend first retrieve the latest data from the system of record so it can check whether the transaction it is about to send through is based on stale data or not.

However, most likely your system of record already has a mechanism in place to prevent updates based on stale data, so there is no need to implement data synchronization policies in the mobile backend layer. A common technique used in transactional multi-user systems is optimistic locking, also known as [optimistic concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control):

_**Optimistic Locking** is a strategy where you read a record, take note of a version number (other methods to do this involve dates, timestamps or checksums/hashes) and check that the version hasn't changed before you write the record back._

This technique can easily be extended to your mobile application, you need to include the record change indicator attribute (like version number or timestamp) in the payload when reading the data from your system of record, and also include it when writing data back. The system of record is then responsible for accepting or refusing the transaction based on the value of the record change indicator. If the transaction is refused, you can handle the error response anyway you like, as described in the above section [Adding Custom Logic to Handle Failed Sync Actions](#adding-custom-logic-to-handle-failed-sync-actions).