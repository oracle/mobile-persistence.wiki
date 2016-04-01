AMPA provides a convenient wrapper class `ADFMobileLogger` around the MAF logging classes to reduce the amount of code you have to write to add logging statements to your code.
To use ADFMobileLogger in your own classes, you simply instantiate a static variable at the top of your class like this:

    private static ADFMobileLogger sLog = ADFMobileLogger.createLogger(DepartmentService.class);

And then you can add log statements like this:

    sLog.info("Executing saveDepartment");

For every log level there is a corresponding method available on the `ADFMobileLogger` instance.
To see your log messages in the JDeveloper console, you need to change your application log level, see section [[Changing AMPA Log Levels]] for more info.
 