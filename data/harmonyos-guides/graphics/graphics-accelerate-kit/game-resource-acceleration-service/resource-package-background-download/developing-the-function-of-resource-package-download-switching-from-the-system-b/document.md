# Developing the Function of Resource Package Download Switching from the System Background to the App Foreground

If the game is launched during silent download in the system background, the app foreground will take over the download task and continue the resource package download.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ObXLdBrYT4CoCYgQZDXgbg/en-us_image_0000002485676480.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9C466141C6EDB04B2DCFCED36B56160F0482A20ED8507B6C0B812EB699E8439D)

1.  After a user installs or updates a game on AppGallery or when the system detects that the user device becomes idle, the game resource acceleration service enables the resource package background download function.
2.  The game resource acceleration service passes the resource list **manifestUrl** to the resource acceleration ExtensionAbility, requesting to obtain a download task list.
3.  The game implements the [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) method of the resource acceleration ExtensionAbility, downloads **manifestUrl**, compares it with local resources, and generates a download task list. If **manifestUrl** is not empty, the resource acceleration ExtensionAbility obtains the download task list from a Huawei CDN. If **manifestUrl** is empty, it obtains the download task list from a third-party CDN.
4.  The resource acceleration ExtensionAbility returns [AssetDownloadConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section14401125712), which is the configuration information list about a maximum of 200 download tasks, to the game resource acceleration service.
5.  The game resource acceleration service downloads resource packages one by one from the Huawei CDN or third-party CDN based on the configuration information list.
6.  Each time a download task is complete, the game resource acceleration service notifies the resource acceleration ExtensionAbility of the download status of this task.
7.  The game implements the [onBackgroundDownloadSucceeded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section7400025191119) method of the resource acceleration ExtensionAbility to receive information about successful download tasks and perform operations on resource files (such as transferring or decompressing the files) in the download path. The game implements the [onBackgroundDownloadFailed](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1348813731114) method of the resource acceleration ExtensionAbility to receive information about failed download tasks and execute specific handling logic based on the failure causes specified in [DownloadFault](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section82071855806).
8.  The user launches the game app when resources are being downloaded in the background.
9.  The game resource acceleration service notifies the resource acceleration ExtensionAbility that the resource package background download function is to be disabled.
10.  The game resource acceleration service disables the resource package background download function.
11.  The game subscribes to download progress and status events from the game resource acceleration service. The [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method is used to listen to the download progress. The [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method is used to listen to whether a download task is paused. The [on('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section165201771441) method is used to listen to whether the download is successful. The [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method is used to listen to whether the download fails.
12.  The game resource acceleration service continues to download resource packages.
13.  Each time a download task is complete, the game resource acceleration service notifies the game of the download progress and status of this task.
14.  When receiving [DownloadCompletedInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section13627145473413) from the [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method, which indicates that the download is successful, the game can perform operations on the resource files (such as transferring or decompressing the files) in the download path. When receiving [DownloadFailedInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section154451056193512) from the [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method, which indicates that the download fails, the game can execute specific handling logic based on [DownloadFault](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section82071855806). When receiving [AssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1639510932819) from the [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method, which indicates that the download task is paused, the game can call the [resumeAssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81011552114216) method, passing **taskId**, to resume the download task.
15.  The game unsubscribes from download progress and status events from the game resource acceleration service. The [off('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section119038965812) method is used to cancel listening to the download progress event. The [off('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1229111411927) method is used to cancel listening to the download task pause event. The [off('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section145731108615) method is used to cancel listening to the download success event. The [off('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section131235411188) method is used to cancel listening to the download failure event.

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
    import { assetDownloadManager, AssetAccelerationExtensionAbility, AssetAccelerationExtensionInfo, ContentRequestType } from '@kit.GraphicsAccelerateKit';
    
    export default class AssetAccelExtAbility extends AssetAccelerationExtensionAbility {
    };
    
3.  Implement the [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) method to obtain a resource package download task list.
    
    async onDownloadContentRequest(requestType: ContentRequestType, manifestUrl: string,
      assetAccelerationExtensionInfo: AssetAccelerationExtensionInfo): Promise<assetDownloadManager.AssetDownloadConfig\[\]> {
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
    
7.  Call the [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method to listen to the download progress. Call the [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method to listen to whether a download task is paused. Call the [on('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section165201771441) method to listen to whether the download is successful. Call the [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method to listen to whether the download fails.
    
    onProgressCallback: (progressArray: assetDownloadManager.DownloadProgressInfo\[\]) => void = (progressArray) => {
      console.info('AssetAccelDemo', \`onProgressCallback progressArray length: ${progressArray.length}\`);
      // Add the handling logic based on the obtained download progress.
    }
    
    onPauseCallback: (downloadTaskInfo: assetDownloadManager.AssetDownloadTask) => void = (downloadTaskInfo) => {
      console.info('AssetAccelDemo', \`task identifier = ${downloadTaskInfo.config.identifier} has paused.\`);
      // Add the logic for handling download pausing.
    }
    
    onCompleteCallback: (completeInfo: assetDownloadManager.DownloadCompletedInfo) => void = async (completeInfo) => {
      console.info('AssetAccelDemo', \`task identifier = ${completeInfo.downloadTask.config.identifier} has completed.\`);
      // Add the logic for handling download success.
    }
    
    onFailedCallback: (failedInfo: assetDownloadManager.DownloadFailedInfo) => void = async (failedInfo) => {
      console.info('AssetAccelDemo', \`task identifier = ${failedInfo.downloadTask.config.identifier} has failed.\`);
      // Add the logic for handling download failure.
    }
    
    // Subscribe to download status and progress events.
    try {
    　assetDownloadManager.on("progress", this.onProgressCallback);
    　assetDownloadManager.on("pause", this.onPauseCallback);
    　assetDownloadManager.on("complete", this.onCompleteCallback);
    　assetDownloadManager.on("fail", this.onFailedCallback);
    } catch (error) {
      console.error('AssetAccelDemo', \`Failed to do assetDownloadManager.on, errCode: ${error.code}, errMessage: ${error.message}\`);
    }
    
8.  Call the [off('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section119038965812) method to cancel listening to the download progress event. Call the [off('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1229111411927) method to cancel listening to the download task pause event. Call the [off('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section145731108615) method to cancel listening to the download success event. Call the [off('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section131235411188) method to cancel listening to the download failure event.
    
    // Unsubscribe from download status and progress events.
    try {
    　assetDownloadManager.off("progress", this.onProgressCallback);
    　assetDownloadManager.off("pause", this.onPauseCallback);
    　assetDownloadManager.off("complete", this.onCompleteCallback);
    　assetDownloadManager.off("fail", this.onFailedCallback);
    } catch (error) {
      console.error('AssetAccelDemo', \`Failed to do assetDownloadManager.off, errCode: ${error.code}, errMessage: ${error.message}\`);
    }
