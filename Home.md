# A-Team Mobile Persistence Accelerator
The A-Team Mobile Persistence Accelerator (AMPA) is a lightweight persistence and data synchronization framework developed by the [Oracle Mobile A-TEAM](http://www.ateam-oracle.com/?cat=1447). 
AMPA works on top of the Oracle Mobile Application Framework (MAF).
It eases the consumption of RESTful services, and provides a complete persistence layer that allows you to use the mobile application in offline mode. 
You can read and write data while not connected to the internet, and synchronize any pending data changes later when you are online again.
The design-time wizards that are integrated with JDeveloper enable you to build a fully functional mobile application within minutes.

## Installation Instructions
These instructions assume you already installed JDeveloper 12.1.3 with the Oracle Mobile Application Framework extension.
* Use the Download Zip button on the [GitHub  Home Page](https://github.com/oracle/mobile-persistence) to download the sources to your computer. 
* Unzip the zip file to a directory of your choice.
* Start JDeveloper 12.1.3.
* Choose File -> Open and select file MobilePersistenceAccelerator.jws, located under \mobile-persistence-master\Projects\Framework.
* Right-mouse-click on the `DataSynchFeature` project and choose **Deploy...**.
* Click **Finish** in the **Deploy DataSynchFeature** dialog that appears.
* Click on the `DesignTime` project node in the application navigator.
* In the JDeveloper menu bar, choose **Build** -> **Run Ant on DesignTime.jpr**
* In about 10-20 seconds the JDeveloper install zip file is created in directory \mobile-persistence-master\Projects\Framework\stage.
* In the JDeveloper menu bar, choose **Help** -> **Check for Updates**
* In the **Check for Updates** dialog that appears, select the radio button **Install from Local File**.
* Use the **Browse..** button to select the install zip file ateam-mobile-persistence.12.1.3.0.53-install.zip you just created.
* Click **Next** and **Finish** and click **Yes** in the **Confirm Exit** dialog to restart JDeveloper.
* After JDeveloper has restarted the A-Team Mobile Accelerator read-me file should appear and you are ready to go!

For further instructions on getting started and documentation links, see this [A-Team chronicles article](http://www.ateam-oracle.com/getting-started-with-the-a-team-mobile-persistence-accelerator/).