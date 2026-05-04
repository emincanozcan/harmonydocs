# What is the difference between extensionAbilities and requestPermissions in the module.json5 file?

-   **requestPermissions**: a set of permissions that the application needs to request from the system for running correctly. Permissions do not take effect if they are not declared in this method.
-   **extensionAbilities.permissions**: permissions customized by the **ExtensionAbility** component. These permissions are required when an application needs to access the **ExtensionAbility** component. This configuration option is used for permission verification only.

**Reference**

[module.json5 Configuration File](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file)
