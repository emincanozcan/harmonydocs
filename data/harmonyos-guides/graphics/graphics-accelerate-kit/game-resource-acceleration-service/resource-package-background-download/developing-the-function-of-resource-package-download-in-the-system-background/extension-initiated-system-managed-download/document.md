# Extension-Initiated System-Managed Download

After a user installs or updates a game on AppGallery or when the user device becomes idle, if the game is not started and the system detects resource package updates, the **system's downloader** (that is, the game resource acceleration service) is used to automatically download resource packages.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/SCbdbGM9TwyFhOWoE-uFWA/en-us_image_0000002518036043.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF8DC11F770CFE52550994940058DE4D5F152B3AC2FAEC7A41AF7C06F07C92AA)

1.  After a user installs or updates a game on AppGallery or when the system detects that the user device becomes idle, the game resource acceleration service enables the resource package background download function.
2.  The game resource acceleration service obtains related resource download configuration information from AppGallery Connect, such as the download type, CDN type, **manifestUrl**, and domain name trustlist. For details about the resource download configuration information, please refer to [Releasing a Resource Package Download Task](../../releasing-a-resource-package-download-task/document.md).
3.  The game resource acceleration service wakes up the ExtensionAbility process and calls the [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) method to pass the resource list **manifestUrl** and other information, to obtain the configuration information list about download tasks.
4.  The game implements the [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) method of the resource acceleration ExtensionAbility to generate a resource package download task list. If **manifestUrl** is not empty, the game downloads **manifestUrl** and generates a download task list of resources hosted on a Huawei CDN. If **manifestUrl** is empty, the game generates a download task list of resources hosted on a third-party CDN.
5.  The resource acceleration ExtensionAbility returns [AssetDownloadConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section14401125712), which is the configuration information list about a maximum of 200 download tasks, to the game resource acceleration service.
6.  The game resource acceleration service downloads resource packages one by one from the Huawei CDN or third-party CDN based on the configuration information list.
7.  Each time a download task is complete, the game resource acceleration service notifies the resource acceleration ExtensionAbility of the download status of this task.
8.  The game implements the [onBackgroundDownloadSucceeded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section7400025191119) method of the resource acceleration ExtensionAbility to receive information about successful download tasks and perform operations on resource files (such as transferring or decompressing the files) in the download path. The game implements the [onBackgroundDownloadFailed](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1348813731114) method of the resource acceleration ExtensionAbility to receive information about failed download tasks and execute specific handling logic based on the failure causes specified in [DownloadFault](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section82071855806).
9.  After completing all download tasks, the game resource acceleration service calls the [onExtensionWillTerminate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section144241488119) method to notify the resource acceleration ExtensionAbility.
10.  The game resource acceleration service disables the resource package background download function.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014)(requestType: ContentRequestType, manifestUrl: string, assetAccelerationExtensionInfo: AssetAccelerationExtensionInfo): Promise<assetDownloadManager.AssetDownloadConfig\[\]>

 | 

Obtains the resource package download task list when the app is installed or updated, or when the user device is idle. The number of returned tasks cannot exceed 200. This API returns the result asynchronously through a promise.

 |
| 

[onBackgroundDownloadSucceeded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section7400025191119)(downloadTask: assetDownloadManager.AssetDownloadTask, filePath: string): Promise<void>

 | 

Notifies the resource acceleration ExtensionAbility of download success. The API is executed when a system background download task is successful. This API returns the result asynchronously through a promise.

 |
| 

[onBackgroundDownloadFailed](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1348813731114)(downloadTask: assetDownloadManager.AssetDownloadTask, fault: assetDownloadManager.DownloadFault): Promise<void>

 | 

Notifies the resource acceleration ExtensionAbility of download failure. The API is executed when a system background download task fails. This API returns the result asynchronously through a promise.

 |
| 

[onExtensionWillTerminate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section144241488119)(error?: BusinessError<void>): Promise<void>

 | 

Notifies the resource acceleration ExtensionAbility that the resource package background download function is to be disabled. The API is executed when the resource acceleration ExtensionAbility will terminate, either normally or due to a scheduling error. You are advised to perform operations such as resource cleanup in this API. Avoid time-consuming operations. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Add information about the resource acceleration ExtensionAbility under **extensionAbilities** in the **src/main/module.json5** file.
    
    "extensionAbilities": \[
      {
        "name": "AssetAccelExtAbility", // Name of the resource acceleration ExtensionAbility component.
        "srcEntry": "./ets/extensionability/AssetAccelExtAbility.ets", // Code path of the resource acceleration ExtensionAbility component.
        "type": "assetAcceleration"
      }
    \]
    
2.  Create the **extensionability** folder and **AssetAccelExtAbility.ets** file, import **assetDownloadManager**, **AssetAccelerationExtensionAbility**, and other related modules, and add the **AssetAccelExtAbility** class which inherits from **AssetAccelerationExtensionAbility**.
    
    import { BusinessError } from '@kit.BasicServicesKit';
    import { common } from '@kit.AbilityKit';
    import { assetDownloadManager, AssetAccelerationExtensionAbility, AssetAccelerationExtensionInfo, ContentRequestType } from '@kit.GraphicsAccelerateKit';
    
    export default class AssetAccelExtAbility extends AssetAccelerationExtensionAbility {
    };
    
3.  Implement the [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) method to obtain a resource package download task list.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/4g3BzMroR3i-5me8OeQvbg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9752218E84AE0B39B823FD5A5DDFE4C0ECF2B7309BF67BEDACA06EDB1D4613FA)
    
    If the API needs to use a context of the common.Context type, you can obtain the context object of the common.ExtensionContext type from **this.context**.
    
    async onDownloadContentRequest(requestType: ContentRequestType, manifestUrl: string,
      assetAccelerationExtensionInfo: AssetAccelerationExtensionInfo): Promise<assetDownloadManager.AssetDownloadConfig\[\]> {
      const context = this.context as common.ExtensionContext; // Convert the current context into the common.ExtensionContext type.
      console.info('AssetAccelDemo', \`application file directory = ${context.filesDir}\`);
      console.info('AssetAccelDemo', \`onDownloadContentRequest enter, requestType: ${requestType}, manifestUrl: ${manifestUrl}.\`);
      // 1. Obtain the download task list based on **manifestUrl**. 2. If **manifestUrl** is not empty, obtain the list from a Huawei CDN. If **manifestUrl** is empty, obtain the list from a third-party CDN. 3. Return the download task list.
      let downloadConfigArr: Array<assetDownloadManager.AssetDownloadConfig> = \[\];
      return downloadConfigArr;
    }
    
4.  Implement the [onBackgroundDownloadSucceeded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section7400025191119) method to receive information about successful download tasks and perform operations on resource files (such as transferring or decompressing the files) in the download path.
    
    async onBackgroundDownloadSucceeded(downloadTask: assetDownloadManager.AssetDownloadTask,
      filePath: string): Promise<void> {
      console.info('AssetAccelDemo', \`onBackgroundDownloadSucceeded enter, taskId is ${downloadTask.taskId}, filePath = ${filePath}\`);
      // Add the logic for performing operations such as transferring downloaded resource packages.
    }
    
5.  Implement the [onBackgroundDownloadFailed](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1348813731114) method to receive information about failed download tasks and execute specific handling logic based on the failure causes specified in [DownloadFault](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section82071855806).
    
    async onBackgroundDownloadFailed(downloadTask: assetDownloadManager.AssetDownloadTask,
      fault: assetDownloadManager.DownloadFault): Promise<void> {
      console.info('AssetAccelDemo', \`onBackgroundDownloadFailed enter, download url: ${downloadTask.config.url}, err: ${fault}\`);
      // Add the logic for handling download failure.
    }
    
6.  Implement the [onExtensionWillTerminate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section144241488119) method to receive the notification that the game resource acceleration service is about to disable the background download function.
    
    async onExtensionWillTerminate(error?: BusinessError): Promise<void> {
      // Avoid time-consuming operations.
      if (error) {
        console.error('AssetAccelDemo', \`onExtensionWillTerminate enter, TerminateReason: ${error?.code}, msg: ${error?.message}.\`);
        // Add the logic for handling an abnormal termination.
        return;
      }
      // Add handling logic such as resource cleanup.
    }
