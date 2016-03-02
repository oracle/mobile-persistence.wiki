To start the wizard, choose _File -> New..._ from the JDeveloper menu, and then select the _Mobile Application Framework_ category under _Business Tier_. Note that this category and the associated wizard options only show up once you have installed the AMPA extension in JDeveloper.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/WizardLaunch.png)

After clicking _Next_ on the welcome page you get a page with a security warning:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step2.png)

Be aware that by running this wizard you create a mobile application that stores potentially sensitive data on the mobile device. If the device is lost or stolen, this data might fall into hands of people who might abuse it. Although all data is stored encrypted in the on-device SQLite database, you might want to exclude specific data objects, or individual attributes from on-device storage. This can be done by unchecking the _Persist_ checkbox as you will see in subsequent wizard pages.

[[Next|Specifying the REST Connection]] 