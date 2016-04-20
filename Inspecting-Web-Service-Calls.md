AMPA provides a reusable feature archive that you can add to your application to quickly view the request and response details of every REST call made by the application. 

Here are the steps to add this feature to your application
* In JDeveloper go to **Application** menu, and then choose **Application Properties...**. 
* Click on **Libraries and Classpath** option in the **Application Properties** dialog that shows up
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/ApplicationProperties.png)
* Click on **Add JAR/Directory...** button
* In the **Add Archive or Directory** dialog that shows up, navigate to the directory where you installed JDeveloper. Then from the JDeveloper home directory, navigate to `jdeveloper/jdev/extensions/oracle.ateam.mobile.persistence` and select the `WebServiceCallsFeature.jar` file and click the **Open** button.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/SelectWSCallsJar.png)
* The `WebServiceCallsFeature.jar` now shows up under **Classpath entries**.
* Click **OK** to save and dismiss the **Application Properties** dialog
* Open the `maf-application.xml` overview editor 
* Click on the **Feature References** tab.
* Click on the green plus icon and select `oracle.ateam.sample.mobile.wscalls` from the **Feature ID** dropdown list.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/AddWSCallsFeatureRef.png)
If you now restart the app, you can navigate to the view REST calls feature that you just added. 
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/ViewRestCalls.png)
Clicking on one of the REST call items in the list navigates to a detail page with all request and response details:
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/RestCallDetails.png)
