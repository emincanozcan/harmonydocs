# Extension-Initiated Coordinated Download

The function of extension-initiated coordinated download is supported since version 5.1.1(19).

After a user installs or updates a game on AppGallery or when the user device becomes idle, if the game is not started and the system detects resource package updates, the **app's downloader** is used to automatically download resource packages.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/qnfB_7myQUOcZX2aOdi6Ag/en-us_image_0000002485836212.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2375060A8C366693ED7313415C570C8A0E7D5A8EA2EF2F6A667237BF89BAFF50)

1.  After a user installs or updates a game on AppGallery or when the system detects that the user device becomes idle, the game resource acceleration service enables the resource package background download function.
2.  The game resource acceleration service obtains related resource download configuration information from AppGallery Connect, such as the download type, CDN type, **manifestUrl**, and domain name trustlist. For details about the resource download configuration information, please refer to [Releasing a Resource Package Download Task](../../releasing-a-resource-package-download-task/document.md).
3.  The game resource acceleration service wakes up the ExtensionAbility process and calls the [onDownloadWithAppControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1441671271116) method to pass the resource list **manifestUrl** and other information.
4.  The game implements the [onDownloadWithAppControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1441671271116) method of the resource acceleration ExtensionAbility and calls the app's downloader to download game resource packages. If **manifestUrl** is not empty, the game downloads **manifestUrl** and generates a download task list of resources hosted on a Huawei CDN. If **manifestUrl** is empty, the game generates a download task list of resources hosted on a third-party CDN.
5.  The app's downloader checks whether there are download tasks to be executed. If so, it downloads resource packages asynchronously and returns the result **true** to the game resource acceleration service. If not, it returns the result **false** to the game resource acceleration service and this service will then disable the resource package background download function.
6.  When downloading resource packages, the app's downloader synchronizes the download progress information to the resource acceleration ExtensionAbility.
7.  The resource acceleration ExtensionAbility calls the [reportDownloadProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#section1492357144916) method to report the download progress information to the game resource acceleration service.
8.  After completing the download, the app's downloader synchronizes the download completion information to the resource acceleration ExtensionAbility.
9.  The resource acceleration ExtensionAbility calls the [reportDownloadProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#section1492357144916) method to report the download completion information to the game resource acceleration service.
10.  After receiving the download completion information, the game resource acceleration service calls the [onExtensionWillTerminate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section144241488119) method to notify the resource acceleration ExtensionAbility that the current process will be terminated.
11.  The game resource acceleration service disables the resource package background download function.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[onDownloadWithAppControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1441671271116)(requestType: ContentRequestType, manifestUrl: string, assetAccelerationExtensionInfo: AssetAccelerationExtensionInfo): Promise<boolean>

 | 

Triggers the ExtensionAbility to initiate coordinated download when the app is installed or updated, or when the user device is idle. If there is a resource package download task, **true** is returned. Otherwise, **false** is returned. This API returns the result asynchronously through a promise.

 |
| 

[reportDownloadProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#section1492357144916)(progressInfo: AppDownloadProgress): void

 | 

Reports the download progress information synchronized from the app's downloader.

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
    
2.  Create the **extensionability** folder and **AssetAccelExtAbility.ets** file under **ets**, import **assetDownloadManager**, **AssetAccelerationExtensionAbility**, and other related modules, and add the **AssetAccelExtAbility** class which inherits from **AssetAccelerationExtensionAbility**.
    
    import { BusinessError } from '@kit.BasicServicesKit';
    import { common } from '@kit.AbilityKit';
    import { assetDownloadManager, AssetAccelerationExtensionAbility, AssetAccelerationExtensionInfo, ContentRequestType } from '@kit.GraphicsAccelerateKit';
    
    export default class AssetAccelExtAbility extends AssetAccelerationExtensionAbility {
    };
    
3.  Implement the [onDownloadWithAppControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1441671271116) method and call the app's downloader to download resource packages.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/RbabgEf7TgCTBKuFpGn6Rw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=392785BBE4935F0B27E20F9A3981143CFAD55672332FA7E94B7CBB6BADD2A7B4)
    
    If the API needs to use a context of the common.Context type, you can obtain the context object of the common.ExtensionContext type from **this.context**.
    
    async onDownloadWithAppControl(requestType: ContentRequestType, manifestUrl: string,
      assetAccelerationExtensionInfo: AssetAccelerationExtensionInfo): Promise<boolean> {
      const context = this.context as common.ExtensionContext; // Convert the current context into the common.ExtensionContext type.
      console.info('AssetAccelDemo', \`application file directory = ${context.filesDir}\`);
      console.info('AssetAccelDemo', \`onDownloadWithAppControl enter, requestType: ${requestType}, manifestUrl: ${manifestUrl}.\`);
      // If there is a download task, **true** is returned and the app's downloader is called to download resource packages. Otherwise, **false** is returned.
      // ...
      let hasDownloadTask = true;
      return hasDownloadTask;
    }
    
4.  During the download and after the download is complete, the app's downloader synchronizes the download information to the resource acceleration ExtensionAbility. The resource acceleration ExtensionAbility calls the [reportDownloadProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#section1492357144916) method to report the download progress information and download completion information to the game resource acceleration service.
    
    try {
      let progressInfo: assetDownloadManager.AppDownloadProgress = {
        totalBytesWritten: 0,
        totalExpectedBytes: 0,
        totalFiles: 0,
        successCount: 0,
        failureCount: 0,
        status:assetDownloadManager.AppDownloadStatus.IN\_PROGRESS
      }
      assetDownloadManager.reportDownloadProgress(progressInfo);
      console.info('AssetAccelDemo', \`Succeeded in reporting downloadProgress\`);
    } catch (error) {
      console.error('AssetAccelDemo', \`Failed to report downloadProgress, errCode:${error.code}, errMessage:${error.message}\`);
    }
    
5.  Implement the [onExtensionWillTerminate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section144241488119) method to receive the notification that the game resource acceleration service is about to disable the background download function.
    
    async onExtensionWillTerminate(error?: BusinessError): Promise<void> {
      // Avoid time-consuming operations.
      if (error) {
        console.error('AssetAccelDemo', \`onExtensionWillTerminate enter, TerminateReason: ${error?.code}, msg: ${error?.message}.\`);
        // Add the logic for handling an abnormal termination.
        return;
      }
      // Add handling logic such as resource cleanup.
    }
