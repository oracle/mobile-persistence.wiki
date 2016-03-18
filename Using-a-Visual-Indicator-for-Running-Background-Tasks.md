AMPA uses the[TaskExecutor](https://htmlpreview.github.io/?https://raw.githubusercontent.com/oracle/mobile-persistence/development/Projects/Framework/Runtime/javadoc/oracle/ateam/sample/mobile/util/TaskExecutor.html) class to execute tasks in the background. This class manages multiple thread pools used for various types of tasks. All background REST calls are made through a thread pool that maintains a boolean flag that returns true when at least one task is currently being executed by one of the threads in the pool. You can use the following expression to access the value of this flag:

    #{applicationScope.ampa_bgtask_running}

This allows you to conditionally render an animated gif that shows a spinning wheel while a background REST call is being made:

    <amx:image id="bgRunImg" source="/images/reloading.gif" 
               rendered="#{applicationScope.ampa_bgtask_running}"/>

This can be useful to inform the user that network traffic is going on to retrieve the latest server data.

If you are writing custom Java code that should be executed in the background, and you want to leverage this boolean flag to provide a visual indicator like above, then you should use the `TaskExecutor` API yourself as well.
Here is a skeleton code snippet to do this:

    TaskExecutor.getInstance().execute(true, () -> 
    {
      // your logic goes here      
    });

The first argument is a boolean to execute the task in the background, the second argument is a `Runnable`. We use the handy Java 8 lambda notation to specify this `Runnable`.


