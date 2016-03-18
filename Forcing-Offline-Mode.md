AMPA allows you to configure it as if the device is offline while in reality it is connected to the internet.
This can be helpful to prevent REST calls over slow network connections, for example you might use it to prevent REST calls over 3G connections and only allow them over WIFI connections.

To force offline mode, you use the following method:

    new ConnectivityBean().setForceOffline(true);

Note that while you create a new instance of the `ConnectivityBean`, the value of `forceOffline` flag is saved in a static variable, shared across all instances.

This allows us to use the `ConnectivityBean` class as a managed bean and then force/unforce offline mode from the user interface. This might be helpful for demos where you want to show AMPA data synchronization capabilities.
To do this, define the managed bean in `adfc-mobile-config.xml` like this:

    <managed-bean id="__3">
      <managed-bean-name>Connectivity</managed-bean-name>
      <managed-bean-class>oracle.ateam.sample.mobile.controller.bean.ConnectivityBean</managed-bean-class>
      <managed-bean-scope>application</managed-bean-scope>
    </managed-bean>

You can then add a "force offline" toggle option in your AMX pages like this:

    <amx:commandLink id="menFo" text="#{Connectivity.forceOffline ? 'Unforce offline' : 'Force offline'}">
      <amx:setPropertyListener id="menfospl" from="#{!Connectivity.forceOffline}" to="#{Connectivity.forceOffline}"/>
    </amx:commandLink>

If you want to force offline mode based on the strength of the network connection, you need to use the [Cordova network plugin](https://github.com/apache/cordova-plugin-network-information) which is pre-installed with Oracle MAF to set up a JavaScript callback handler which in turn can call the `ConnectivityBean.forceOffline` method.


