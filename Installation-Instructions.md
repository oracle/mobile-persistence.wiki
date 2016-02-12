# Installation Instructions
These instructions assume you already installed JDeveloper 12.1.3 with Oracle Mobile Application Framework (MAF) 2.1 (or later) extension. If you install the latest build from development branch, you should at leat be using MAF 2.2.1.
* Use the Download Zip button on the [GitHub  Home Page](https://github.com/oracle/mobile-persistence) to download the sources to your computer. If you want to get latest development build, then switch the branch drop down list to "development" before clicking on the Download Zip button.
* Unzip the zip file to a directory of your choice.
* Start JDeveloper 12.1.3.
* Choose File -> Open and select file MobilePersistenceAccelerator.jws, located under \mobile-persistence-master\Projects\Framework.
* Click on the `RunTime` project node in the application navigator.
* In the JDeveloper menu bar, choose **Build** -> **Run Ant on RunTime.jpr**
* Click on the `DesignTime` project node in the application navigator.
* In the JDeveloper menu bar, choose **Build** -> **Run Ant on DesignTime.jpr**
* In about 10-20 seconds the JDeveloper install zip file is created in directory \mobile-persistence-master\Projects\Framework\stage.
* In the JDeveloper menu bar, choose **Help** -> **Check for Updates**
* In the **Check for Updates** dialog that appears, select the radio button **Install from Local File**.
* Use the **Browse..** button to select the install zip file ateam-mobile-persistence.12.1.3.2.32-install.zip you just created. (If you downloaded development build the version number in the zip file name will be different).
* Click **Next** and **Finish** and click **Yes** in the **Confirm Exit** dialog to restart JDeveloper.
* After JDeveloper has restarted the A-Team Mobile Accelerator read-me file should appear and you are ready to go!
