# Application Installation, Uninstall, and Update

This topic describes application installation, uninstallation, and two update modes.

#### Installing or Uninstalling an Application

You can install and uninstall applications using debug commands, for example, the [install](../../../../../system/debugging-tools/debugging-commands/bundle-manager/document.md#install) and [uninstall](../../../../../system/debugging-tools/debugging-commands/bundle-manager/document.md#uninstall) commands in the bm tool. For details, see the [compilation, release, and deployment process](../../application-package-structure/application-package-structure-in-stage-model/document.md#package-structure-in-the-release-phase) flowchart.

**Figure 1** Process of installing and uninstalling an application (applicable to developers)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/55d-w42ORhKuKmLzN9ZOCQ/en-us_image_0000002537924272.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061912Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9B8112EB0235526B6D1166DE5C550CC94EDF268E5DA11EA243251D6C0903A7AF)

After an application is released to AppGallery, users can install the application on their devices through the AppGallery.

**Figure 2** Process of installing and uninstalling an application (applicable to consumers)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/Ux59WFGdTYuevydwfBJq9A/en-us_image_0000002568684049.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061912Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=52EB467657D4EF11B9F44669C0949A72BB113F52A003163A3FF759C0583D1989)

#### Updating an Application

For developers, you need to first update the **versionCode** field in the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md), package the application using DevEco Studio, and release it on AppGallery. For users, you can update the application in either of the following ways after a new version is released:

-   On AppGallery: AppGallery notifies the user of an available update, and the user can install the update by following the on-screen instructions.
-   In the application: The update reminder can be implemented by following [Update on AppGallery](../../../../../application-services/appgallery-kit/update-on-appgallery/document.md#section316371715233). When the application for which an update is available starts up, it notifies the user of the update, and the user can install the update by following the on-screen instructions.
