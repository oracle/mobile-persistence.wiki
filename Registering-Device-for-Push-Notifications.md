To enable a device to receive push notifications from MCS, the device needs to be registered with MCS. This registration is application specific, so each MAF application has to register itself with MCS. 
Before you can do this, you need to enable push notifications in your MAF application. See section [24.2 Enabling Push Notifications](http://docs.oracle.com/middleware/maf222/mobile/develop-maf/GUID-B1E22A79-0B6F-49FD-B619-8D6E9D7FFE2E.htm#ADFMF23977) in the MAF Developer's Guide for the steps to do this.

To register the device-application combination with MCS, you can use the following method in `MCSPersistenceManager`:

    public String registerDevice(String token, String appId, String appVersion)

You will typically call this method from your push notification class that implements the EventListener interface. This is the same class as mentioned in step 6 of section [24.2 Enabling Push Notifications](http://docs.oracle.com/middleware/maf222/mobile/develop-maf/GUID-B1E22A79-0B6F-49FD-B619-8D6E9D7FFE2E.htm#ADFMF23977).

In this class, the onOpen method passes in the token that you need to register your device. Here is a code sample:

    public void onOpen(String token) {
      try {
        String result = new MCSPersistenceManager().registerDevice(token, "com.company.MyAmpaApp", "1.0");
      }
      catch (Exception e) {
        throw new AdfException(e.getLocalizedMessage(), AdfException.ERROR);
      }
    }



  public String deregisterDevice(String token, String appId)
