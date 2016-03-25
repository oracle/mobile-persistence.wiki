To enable a device to receive push notifications from MCS, the device needs to be registered with MCS. This registration is application specific, so each MAF application has to register itself with MCS. 
Before you can do this, you need to enable push notifications in your MAF application. See section [24.2 Enabling Push Notifications](http://docs.oracle.com/middleware/maf222/mobile/develop-maf/GUID-B1E22A79-0B6F-49FD-B619-8D6E9D7FFE2E.htm#ADFMF23977) in the MAF Developer's Guide for the steps to do this.

To register the device-application combination with MCS, you can use the following method in `MCSPersistenceManager`:

    public String registerDevice(String token, String appId, String appVersion)

You can call this method from your push notification class that implements the EventListener interface. This is the same class as mentioned in step 6 of section [24.2 Enabling Push Notifications](http://docs.oracle.com/middleware/maf222/mobile/develop-maf/GUID-B1E22A79-0B6F-49FD-B619-8D6E9D7FFE2E.htm#ADFMF23977).

In this class, the `onOpen` method is automatically called by MAF and this method passes in the token that you need to register your device. Here is a code sample:

    public void onOpen(String token) {
      try {
        String result = new MCSPersistenceManager().registerDevice(token, "com.company.MyAmpaApp", "1.0");
      }
      catch (Exception e) {
        throw new AdfException(e.getLocalizedMessage(), AdfException.ERROR);
      }
    }

To check whether the registration was succesful, you can click on the **Device Registry** button in the MCS UI:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/DeviceRegistry.png)

As you can see the registration also includes the username that was used to authenticate against MCS. This means that if you register the device directly in the `onOpen` method as shown above, the registration will use the anonymous user specified through the anonymous access key in the [[REST Connection|Specifying the REST Connection]] panel because the MAF login screen only appears once you try to access a secured feature. And this feature access takes place after the lifecycle listener `start` method fired which in turn triggered the `onOpen` method to fire.
This is not a problem as long as you only want to send push notifications to all registered devices. However, if you want to send push notifications to targeted devices based on usernames, you need to postpone the registration after MAF login.
This means that in the `onOpen` method you need to store the token in application-scoped variable, and then within the first secured feature you make the call to register the device.

To deregister the device, you can use the following method in the `MCSPersistenceManager` class:

    public String deregisterDevice(String token, String appId)