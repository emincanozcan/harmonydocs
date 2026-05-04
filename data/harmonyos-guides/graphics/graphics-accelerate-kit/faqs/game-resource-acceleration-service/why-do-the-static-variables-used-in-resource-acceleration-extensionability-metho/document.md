# Why Do the Static Variables Used in Resource Acceleration ExtensionAbility Methods Not Take Effect?

The process of the resource acceleration ExtensionAbility might switch during its operation. Avoid using the app's own context variables, such as class member variables and global static variables, inside the ExtensionAbility methods.

To share variables in different resource acceleration ExtensionAbility methods, use the [data persistence technology](../../../../../application-framework/arkdata/application-data-persistence/application-data-persistence-overview/document.md).
