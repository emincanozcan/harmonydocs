# Guidelines on Application Data Migration and Adaptation

#### Setting Up the Environment

Before development, the device must be upgraded to HarmonyOS NEXT Developer Beta1 or a later version through OTA.

| 
**Tool**

 | 

**Version**

 | 

**Remarks**

 |
| :-- | :-- | :-- |
| 

Migration debugging tool

 | 

205.0.0.115 and later versions

 | 

Used to simulate and verify data migration.

 |
| 

DevEco Studio

 | 

DevEco Studio NEXT Developer Beta3 and later versions

 | 

For details, see [DevEco Studio User Guide](../../../../../../environment-setup/overview/document.md).

 |
| 

Compatible SDK

 | 

5.0.0(12)

 | 

For details, see [Version Overview](https://developer.huawei.com/consumer/en/doc/harmonyos-releases/overview-510).

 |

#### Process of Application Data Migration and Adaptation

## Creating a Project

This topic describes how to [create a project](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-create-new-project-V5) to connect to the backup and restore framework. You can skip the following if a project has been created.

## Implementing BackupExtensionAbility

You can customize a class in the **BackupExtension.ts** file to inherit **BackupExtensionAbility** and override the **onBackup** and **onRestore** methods to customize application data conversion and migration. In the data migration scenario where the device is upgraded from HarmonyOS to HarmonyOS NEXT, **bundleVersion.name** in the **onRestore** callback API is prefixed with **0.0.0.0**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/-_XNEDKJQJuisDKXO6ckzw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55482077B6509E6982EDDD26483CB316C00FBC17F0FADF753AB5CFA97535F1F0)

**The onRestore API is a synchronous API. All internal asynchronous operations require synchronous waiting.**

The following uses an empty project as an example to describe how to implement **BackupExtensionAbility**:

1.  In the **entry/src/main/ets/** directory, choose **New** > **Directory** to create the **backupExtension** directory.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/fu2k_RV6Tca8vhMtH_ukyQ/en-us_image_0000002497754184.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4BBFF9BDC7E64B91310A46DE92F24BF97D3C53E6A70EE981CE95F709F40A683D "Click to enlarge")
    
2.  Click the **entry/src/main/ets/****backupExtension/** directory and choose **New** > **File** to create the **BackupExtension.ets** file.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/17pFk9o-Rke1nXkiRKS8zQ/en-us_image_0000002497754182.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72D1A33E07C07B0D5AF396FF1208D1FEEE61658E53D3A9D1C8C66D7F7833DE97 "Click to enlarge")
    
3.  Implement **BackupExtensionAbility** by referring to the following sample code. Fill the application data conversion and migration logic in the specified position.
    
    When a device is upgraded from HarmonyOS to HarmonyOS NEXT, files in the original APK sandbox directory are stored in the HarmonyOS backup and restore directory. For details, see [Mapping Between APK Sandbox Directories and Backup and Restore Directories](#section14434142512513).
    
    import { BackupExtensionAbility, BundleVersion } from '@kit.CoreFileKit';
    
    const TAG = \`BackupExtensionAbility\`;
    
    /\*\*
     \* serviceExt _Process entry_
     \*/
    export default class BackupExtension extends  BackupExtensionAbility {
      onBackup () {
        console.log(TAG,\`onBackup ok\`);
      }
    
      /\*\*
       \* _API used for data restoration_. It is a synchronous API. All internal asynchronous operations require synchronous waiting.
       \*
       \* @param bundleVersion _Version information_
       \*/
      async onRestore (bundleVersion : BundleVersion): Promise<void> {
        console.log(TAG, \`onRestore ok ${JSON.stringify(bundleVersion)}\`);
        // If the prefix of bundleVersion.name is 0.0.0.0, the device is upgraded from HarmonyOS to HarmonyOS NEXT.
        if (bundleVersion.name.startsWith("0.0.0.0")){
          // Convert and migrate application data after the device is upgraded from HarmonyOS 4.x to HarmonyOS NEXT.
          // If asynchronous operations are involved, perform synchronous waiting.
          console.log(TAG, \`HarmonyOS to HarmonyOS NEXT scenario\`);
        } else {
          // Implement data processing after migration between HarmonyOS NEXT devices. If no special handling is required, leave empty as a stub implementation.
          // If asynchronous operations are involved, perform synchronous waiting.
          console.log(TAG, \`Other scenario\`);
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/cEiqD7ukSU6mGL16uqohbg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5B4CE0C038E808A9370C87C5552C13D8B8DAB427A2657408D6B4693B5EE654CA)
    
    1\. The maximum data migration duration of a single application is 15 minutes. If the application data migration is not complete within 15 minutes, the task will fail.
    
    2\. All the required data must be converted and migrated before the execution of **BackupExtensionAbility** is complete, after which the backup and restore framework clears the backup and restore directory.
    

## Performing Metadata Resource Configuration File Adaptation

You can use the metadata resource configuration file **backup\_config.json** to enable backup and restoration and define the files to be transferred by the backup and restore framework.

The following uses an empty project as an example to describe how to configure metadata resource files:

1.  In the **entry/src/main/resources/base/****profile/** directory, choose **New** > **File** to create the **backup\_config.json** file.
    
2.  Configure the metadata resource file by referring to the sample code.
    
    {
      "allowToBackupRestore": true,
      "extraInfo": {
        "supportScene": \[
          "hmos2next"
        \]
      }
    }
    

## Performing module.json5 Adaptation

You need to register the metadata resource in the application configuration file **module.json5**. Set **type** to **backup** and add an entry named **ohos.extension.backup** to **metadata**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Y9E7Yhe7RpiuMO00W-D8PQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F393DDB449869C65657EB993A2874162D25626A20917485300562E49B7C2C51F)

**extensionAbilities can be accessed only when it is configured in the entry-level module.json5.**

The following uses an empty project as an example to describe how to configure the [module.json5](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/module-configuration-file-V5#extensionabilities) file.

1.  You need to register the metadata resource in the entry-level **module.json5** and configure the metadata resource file by referring to the sample code.
    
    "extensionAbilities": \[
      {
        "description": "DemoBackupExtension",
        "icon": "$media:app\_icon",
        "name": "BackupExtensionAbility",
        "srcEntry": "./ets/backupExtension/BackupExtension.ets",  // Path of BackupExtension.ets in the code repository
        "type": "backup",                                         // Set type to backup.
        "exported": false,
        "metadata": \[                                             // Registered metadata resource
          {
            "name": "ohos.extension.backup",
            "resource": "$profile:backup\_config"
          }
        \]
      }
    \]
    

#### Mapping Between APK Sandbox Directories and Backup and Restore Directories

The following table lists the mapping between the APK sandbox directories and the backup and restore directories.

| 
APK Sandbox Directory

 | 

Backup and Restore Directory

 | 

How to Obtain

 |
| :-- | :-- | :-- |
| 

/data/user\_de/{userId}/{_APK package name_}/

 | 

/data/storage/el1/base/.backup/restore/{_APK package name_}/de/

 | 

this.context.area = contextConstant.AreaMode.EL1;

let deSourcePath = this.context.backupDir + "restore/{_APK package name_}/de/"

 |
| 

/data/user/{userId}/{_APK package name_}/

 | 

/data/storage/el2/base/.backup/restore/{_APK package name_}/ce/

 | 

this.context.area = contextConstant.AreaMode.EL2;

let ceSourcePath = this.context.backupDir + "restore/{_APK package name_}/ce/"

 |
| 

/data/media/{userId}/Android/data/{_APK package name_}/

 | 

/data/storage/el2/base/.backup/restore/{_APK package name_}/A/data/

 | 

this.context.area = contextConstant.AreaMode.EL2;

let dataSourcePath = this.context.backupDir + "restore/{_APK package name_}/A/data/"

 |
| 

/data/media/{userId}/Android/obb/{_APK package name_}/

 | 

/data/storage/el2/base/.backup/restore/{_APK package name_}/A/obb/

 | 

this.context.area = contextConstant.AreaMode.EL2;

let obbSourcePath = this.context.backupDir + "restore/{_APK package name_}/A/obb/"

 |
