# Application Configuration Files (Stage Model)

Each application project must have configuration files in its code directory. These configuration files provide basic application information for build tools, operating systems, and application markets.

In the code directory of an application project developed in stage model, there are two types of configuration files: one **app.json5** file and one or more **module.json5** files.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/P2TO54n8T4u9_RFjG-Rehw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061912Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7EC49A515FDF6546227A3E18479C2EE0C916F2E80B567E360694A82077830429)

After the compilation, the contents of **app.json5** and **module.json5** in the build product of a single module will merge into a **module.json** file. For details, see [Package Structure in the Build Phase](../../application-package-fundamentals/application-package-structure/application-package-structure-in-stage-model/document.md#package-structure-in-the-build-phase).

The [app.json5](../app-json5-configuration-file/document.md) file contains the following information:

-   Application-wide configuration, including the bundle name, developer, and version number
    
-   Device-specific configuration
    

The [module.json5](../module-json5-configuration-file/document.md) file contains the following information:

-   Basic [module](../../application-package-fundamentals/application-package-overview/document.md#module-types) configuration, such as the name, type, description, and supported device types of the module
    
-   Application component information, including the descriptions of the [UIAbility](../module-json5-configuration-file/document.md#abilities) and [ExtensionAbility](../module-json5-configuration-file/document.md#extensionabilities) components
    
-   Information about the permissions required during application running
