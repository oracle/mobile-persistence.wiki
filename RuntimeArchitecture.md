# Understanding the AMPA Runtime Persistence Architecture

The following diagram shows the runtime architecture of AMPA:

![](https://raw.githubusercontent.com/oracle/mobile-persistence/development/Projects/Framework/DesignTime/icons/ic_action_about.png)

We identify two types of classes in this layer:
- data object classes or entities
- service classes that provide the CRUD actions and other custom actions that operate on the data objects
In addition, this layer contains the following artefacts:
- a SQL DDL file to create the SQLIte database on the fly when running nth app for the first time
- a persistence-mapping XMKL files that holds the information