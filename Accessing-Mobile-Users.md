AMPA provides methods to login and logout and to retrieve and update MCS mobile user information.

##Login and Logout
To do a programmatic login against MCS you can use the following method call:

    String response = new MCSPersistenceManager().login(userName, password);

This method returns the response payload from MCS.
We do not recommend usage of this method, it is better to use the [MAF declarative support for user authentication](http://docs.oracle.com/middleware/maf220/mobile/develop-maf/GUID-3975EBAB-DB9E-4BC2-B814-619F30AF897D.htm#ADFMF1024). This allows you to use basic authentication or OAuth, and provides options to remember the username and password in a secure way. In addition, by securing a MAF feature the login screen will automatically appear when you access a secured feature for the first time. MAF includes a default login page but you can also create a [custom login page](http://docs.oracle.com/middleware/maf220/mobile/develop-maf/GUID-3975EBAB-DB9E-4BC2-B814-619F30AF897D.htm#ADFMF1565). 

To logout, you can use the following method call:

    String response = new MCSPersistenceManager().logout();

Again, there should be no need to use this method. When you use MAF declarative support for securing your application, you should use the following MAF API call to logout:

    AdfmfJavaUtilities.logout();

##Retrieving Mobile User Information
To retrieve all the attributes of a mobile user stored in MCS, you can use the following method call:

    String response = new MCSPersistenceManager().findUser(userName);

The response payload will look like this:

    {
      "id": "a8acf41f-50a7-473e-8376-d6346cf188be",
      "username": "GEVANS",
      "email": "george.evans@ebsss.com",
      "firstName": "George",
      "lastName": "Evans",
      "jobTitle": "Cloud Solutions Architect",
      "links": [
        {
          "rel": "canonical",
          "href": "/mobile/platform/users/GEVANS"
        },
        {
          "rel": "self",
          "href": "/mobile/platform/users/GEVANS"
        }
      ]
    }

Note that you if you have defined custom attributes for your user realm in MCS, these custom attributes are also returned. In the above example, `jobTitle` is an example of such a custom attribute.

##Updating User Information
To update mobile user attributes you can make a call like this:

    String response = new MCSPersistenceManager().updateUser(userName, payload);

The payload you pass in is simply a list of the attributes you want to change, for example:

    {
      "email" : "gevans@ebsss.com",    
      "jobTitle": "Senior Cloud Solutions Architect"
    }