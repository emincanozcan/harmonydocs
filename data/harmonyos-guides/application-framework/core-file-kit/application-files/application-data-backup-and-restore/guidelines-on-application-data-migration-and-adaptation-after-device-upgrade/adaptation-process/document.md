# Adaptation Process

The adaptation process includes adaptation preparation, application adaptation, developer verification, application release, and end-to-end (E2E) verification.

**Figure 1** Adaptation process  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/dfl-S1GtTxGp0fKCmW200Q/en-us_image_0000002497914156.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4E89DEE91195A00D25740154ED175E1695AB951AD870DF4166A2F9FDA7EBD717 "Click to enlarge")

#### Adaptation Preparation

During adaptation preparation, you need to analyze the data scope and differences between the APK application in HarmonyOS and the HarmonyOS application in HarmonyOS NEXT.

Before development, the device must be upgraded to HarmonyOS NEXT Developer Preview1 or a later version through OTA.

#### Application Adaptation

In application adaptation, you need to implement **BackupExtensionAbility** in the code of the HarmonyOS application so that the application can be connected to the backup and restore framework to convert and migrate application data. For more information, see [Guidelines on Application Data Migration and Adaptation](../guidelines-on-application-data-migration-and-adaptation/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/6lseQJYKTRmV2MOfdvhc9g/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B6FCDE10CECB891F527D91156FB3FF3FF2F93C44163D9E357695C779D5C26098)

All the required data must be converted and migrated before the execution of **BackupExtensionAbility** is complete, after which the backup and restore framework clears the backup and restore directory.

After that, the HarmonyOS application accesses the HarmonyOS application sandbox to obtain application data.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/PKraILIGRTqSVn-uPyZauw/en-us_image_0000002529714123.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A3E53224ECE7EBF550E2646670EEEDF1AB905C5112F2539E05DC4E1D5EB93CD3 "Click to enlarge")

The following table lists the backup and restore directories.

| 
Backup and Restore Directory

 |
| :-- |
| 

/data/storage/el1/base/.backup/restore/{_APK package name_}/de/

 |
| 

/data/storage/el2/base/.backup/restore/{_APK package name_}/ce/

 |
| 

/data/storage/el2/base/.backup/restore/{_APK package name_}/A/data/

 |
| 

/data/storage/el2/base/.backup/restore/{_APK package name_}/A/obb/

 |

For details about the HarmonyOS application sandbox directory, see [Application Sandbox Directory](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/app-sandbox-directory-V5?catalogVersion=V5).

#### Developer Verification

After completing application adaptation, you need to verify the result of HarmonyOS application data migration and adaptation. For more information, see [Developer Verification](../application-data-migration-verification/developer-verification/document.md).

To obtain the migration debugging tool required for developer verification, perform the following steps:

-   For HarmonyOS NEXT Developer Beta1 and later, partners can submit a service ticket on [IssueReporter](https://issuereporter.developer.huawei.com/my-created) to obtain the migration debugging tool from Huawei technical support to simulate data migration verification. For public developers, visit **HUAWEI Developers** > **Support** and [submit a ticket online](https://developer.huawei.com/consumer/en/support/).
-   For versions earlier than HarmonyOS NEXT Developer Beta1, you can use the preset migration debugging tool to simulate data migration verification.

#### Application Release

After adaption to HarmonyOS, the application has to be released to HUAWEI AppGallery for E2E verification. For details about how to release a HarmonyOS application, see [Releasing an App (APP)](https://developer.huawei.com/consumer/en/doc/app/agc-help-releaseharmony-0000001933963166).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Hez0YpKQTcGOyuTCE9ZehQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7089380EAEAD6D0E1CDD6DE076FAFE9B0EA70CAF126D9DDF736533103766F493)

To release a HarmonyOS application, you need to configure the mapping between the HarmonyOS application and the APK. For details about how to associate a HarmonyOS application with an APK, see [Associating the APK with an App](https://developer.huawei.com/consumer/en/doc/app/agc-help-harmonyos-releaseapp-0000001914554900#section73740451396).

#### E2E Verification

After the HarmonyOS application is released to HUAWEI AppGallery, Huawei technical support personnel will push the rollback version to you. If the device is running HarmonyOS NEXT, you need to roll back the device to HarmonyOS and use the APK application to generate data in HarmonyOS. After the application data is prepared, upgrade the device to HarmonyOS NEXT provided by HUAWEI in OTA mode. Check whether the HarmonyOS application in HarmonyOS NEXT successfully inherits the data of the original APK application.
