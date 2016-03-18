In section [[Understanding Offline Transactions and Synchronization]] we have explained how AMPA registers transactions made in offline mode, as well as transactions that fail in online mode, as a pending data sync action.
Although AMPA will automatically try to sync these actions (again) when online, there might be situations where you want to expose the pending data sync actions to the user so he/she understands what is going on, and can act on it, for example, he might remove a pending sync action that was based on stale data, and then re-execute the transaction on the latest data.

AMPA provides you with two ways two view the currently pending sync actions:
* A reusable feature archive that you can add to your application
* A data sync service class that you can use to create a data control to build your own user interface to view pending sync actions

AMPA also provides two EL expressions you can use to show a visual indicator when there are pending sync actions:

    #{applicationScope.ampa_hasDataSyncActions}
    #{applicationScope.ampa_dataSyncActionsCount}

##Using the Data Sync Feature Archive
The reusable feature archive is very convenient during development, you can add it to your application very quickly.
Here are the steps to do so:
* In JDeveloper go to **Application** menu, and then choose **Application Properties...**. 
* Click on **Libraries and Classpath** option in the **Application Properties** dialog that shows up
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/ApplicationProperties.png)
* Click on **Add JAR/Directory...** button
* In the **Add Archive or Directory** dialog that shows up, navigate to the directory where you installed JDeveloper. Then from the JDeveloper home directory, navigate to `jdeveloper/jdev/extensions/oracle.ateam.mobile.persistence` and select the DataSyncFeature.jar file and click the **Open** button.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/SelectDataSyncJar.png)
* The `DataSynchFeature.jar` now shows up under **Classpath entries**.
* Click **OK** to save and dismiss the **Application Properties** dialog
* Open the `maf-application.xml` overview editor 
* Click on the **Feature References** tab.
* Click on the green plus icon and select `oracle.ateam.sample.mobile.datasynch` from the **Feature ID** dropdown list.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/AddDataSyncFeatureRef.png)
If you now restart the app, you can navigate to the data sync feature that you just added. 
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/ViewPendingSyncActions.png)
Clicking on one of the pending sync action rows shows a popup with the details of the sync action.

##Creating Data Sync Data Control
To build your own user interface to view pending sync actions you can create a data control as follows:
* In JDeveloper, go to **File -> New** gallery.
* In the **New Gallery** dialog, click on **Data Controls** under **Business Tier**.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/NewBeanDC.png)
* The **Bean Data Control** is already selected, just click **OK**.
* In step 1 of the Create Bean Data Control wizard, you should select the AMPA DataSynchService class as shown below. The name of the data controll will change automatically when you select this class.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/CreateDataSyncDC.png)
* Click **Next** and then **Finish**

The `DataSynchService` data control now appears in your data control palette, allowing you to drag and drop the dataSynchActions collection element on any page you like.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/DataSynchDC.png)
