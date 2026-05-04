# Introduction to Application Data Migration

#### Application Scenarios

When a device is upgraded from HarmonyOS 3.1 Release API 9 or earlier (HarmonyOS for short) to HarmonyOS NEXT Developer Preview1 or later (HarmonyOS NEXT for short), the APK applications running on HarmonyOS must be switched to the HarmonyOS applications in HarmonyOS NEXT after a system upgrade. Some data of the APK applications can be accessed by the HarmonyOS applications only after it is converted and migrated to the specified storage path. HarmonyOS NEXT provides a data migration framework and a backup and restore framework to enable developers to migrate and convert application data. After the adaptation is complete and an APK application is switched to a HarmonyOS application, the APK application data can be inherited for the adaption to the HarmonyOS application.

As shown in the following figure, the data required by the application includes the data in the cloud server, data in the local application sandbox, and data in the local public media library. To ensure that the application data can be inherited, the cloud data definition must be compatible with APK applications and HarmonyOS applications so that data of the same account can be identified after the system upgrade.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wEkaAQY8Tcikq8UNkxxbqg/en-us_image_0000002497914158.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=276D8B0E10F17DC5A8A2A3E5662ECFC5ACEEDD2CF74A7061148B6F8F55901C4E "Click to enlarge")

#### Data Migration Mechanism

## Application Sandbox Data Migration

After a device is upgraded from HarmonyOS to HarmonyOS NEXT, the APK application sandbox data is migrated to the intermediate directory. For application sandbox data, HarmonyOS NEXT provides a data migration framework to schedule application data migration tasks in a unified manner.

An application data migration task involves application installation, data migration, and data restoration.

1.  **Application installation:**
    1.  The data migration framework sends HarmonyOS application download and installation requests to HUAWEI AppGallery.
    2.  The HarmonyOS application is downloaded from HUAWEI AppGallery and installed.
2.  **Data migration:**
    
    After the HarmonyOS application is installed, the data migration framework migrates the application sandbox data from the intermediate directory to the backup and restore directory.
    
3.  **Data restoration:**
    1.  After the application data is migrated to the backup and restore directory, the data migration framework sends an application data restoration request to the backup and restore framework.
    2.  The backup and restore framework starts the **BackupExtensionAbility** independent process of the application to restore application data.
    3.  The application calls **BackupExtensionAbility** to load APK application data from the backup and restore directory, process the data, and save the processed data to the HarmonyOS application sandbox for restoration.
    4.  After the application data is restored, the backup and restore framework clears the backup and restore directory.

After that, the HarmonyOS application accesses the HarmonyOS application sandbox to obtain application data.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/V9uIx2g3TIOLjZ10g_Vr0g/en-us_image_0000002529594157.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E6D2113356C922261DB864AC31749119ED99C10B7F1B5F647FA973D087644037 "Click to enlarge")

## Data Migration Mechanism in the Public Media Library

Data in the public media library will be migrated and inherited after devices are upgraded from HarmonyOS to HarmonyOS NEXT. Applications can access data in the public media library using the APIs provided by HarmonyOS NEXT. For details about how to use the media library, see [Media File Management Service](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/photoaccesshelper-overview-V5?catalogVersion=V5).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/k-KSRn2FTias6aNUq-78gw/en-us_image_0000002497754180.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C1DD8356145508BC11C31F8A9F15D370841532F40B9A4CFC38695200CD1DB274)
