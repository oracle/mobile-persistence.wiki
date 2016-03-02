On this wizard page, the attributes of each selected data object are presented.
![](https://raw.githubusercontent.com/oracle/mobile-persistence/doc/doc/images/Step6.png)
You can set/change the key, required, attribute name, name in payload, Java type and DB column type of each attribute as desired. For an attribute carrying very sensitive data you can choose to not persist it, which causes the attribute value to be null when running the app in offline mode. When using sample resources, you usually need to modify the Java type for the attributes as they typically will show up as java.lang.String. Some attributes may show up as java.math.BigDecimal when the payload value is not enclosed in double quotes. You can easily change the Java types using the class picker, and the DB column type will automatically be updated based on the Java type you selected.
Typical type changes include changing numeric attributes from String or BigDecimal to Long or Integer, and date attributes should be set to `java.util.Date`.

If you have used a RAML file or ADF BC REST Describe to discover the data objects, the default attribute type is usually correct and does not need modification.

### Setting the Key Attribute(s)
It is very important that the key attribute(s) are truly unique. The persistence runtime uses an entity (data object) cache based on the key specified here. If you have multiple data object instances with the same key then they will all show up with the same attribute values: the attribute values of the last instance processed with this key. For a child data object, the reference attribute(s) to the parent might be part of the key. If your payload does not contain such reference attribute(s) you can create them in step 7 of the wizard. You then need to go back to step 6 to mark these 
“parent-populated” attributes as key attribute.

[[Next|Specifying Parent-Child Relations]]
