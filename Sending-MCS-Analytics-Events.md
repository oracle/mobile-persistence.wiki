MCS supports two types of analytics events:
* System events: startSession and endSession
* Custom events

##System Events
To create a system event, you can use the following code:

    AnalyticsService.getInstance().startSession();
    AnalyticsService.getInstance().endSession();

You typically include the `startSession` call in your lifecycle listener `start` or `activate` method, and the `endSession` method in the `stop` or `deactivate` method.

##Custom Events
To create a custom event, you build up a map with key-value pairs and pass this together with the name of your custom event. Here is a sample:

    Map<String,Object> properties = new HashMap<String,Object>();
    properties.put("Application", "Campus Crawler");
    properties.put("BeaconRegion", beacon.getName());
    AnalyticsService.getInstance().addCustomEvent("BeaconRegionEntered", properties);

Custom events are powerful because you can add custom properties that allow you to group the event statistics in the MCS user interface, as shown below.

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/CustomEvents1.png)

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/CustomEvents2.png)

##Sending Events to MCS
If you create a system or custom event it is not sent immediately to MCS. The events are batched up and sent together when you call `AnalyticsService.getInstance().endSession()`. If you want to flush the events to MCS before calling endSession, you can do so by calling `AnalyticsService.getInstance().sendAnalyticsEvents()`.

If you are executing the `endSession` or `sendAnalyticsEvents` in offline mode, the analytics events will be registered as a pending sync action, just like the transactions that you perform on your own entities. See section [[Understanding Offline Transactions and Synchronization]] for more info.

##Adding Location Information to Events
By default, AMPA does not include latitude and longitude of the current device location in the context information of each event. To add this information, you set `analytics.use.location` property in `mobile-persistence-config.properties` to true:

    analytics.use.location=true 