# Developing the Function of Resource Package Download in the App Foreground

After being launched, the game app itself can create and manage resource package download tasks.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/2vJeOXLjQaypSKyVmxd5og/en-us_image_0000002485836352.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=76496E81324120B499B8CCE5E44531EF6433F4656620D9B3EB59DDA18374D974)

1.  A user launches the game app.
2.  The game calls the [fetchManifestUrl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81101219425) method to obtain the resource list **manifestUrl** from the game resource acceleration service.
3.  The game obtains a download task list based on **manifestUrl**. If **manifestUrl** is not empty, the game obtains the download task list from a Huawei CDN. If **manifestUrl** is empty, it obtains the download task list from a third-party CDN.
4.  The game subscribes to download progress and status events from the game resource acceleration service. The [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method is used to listen to the download progress. The [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method is used to listen to whether a download task is paused. The [on('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section165201771441) method is used to listen to whether the download is successful. The [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method is used to listen to whether the download fails.
5.  The game calls the [addAssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section104771151219) method to add download tasks in **manifestUrl**.
6.  The game resource acceleration service downloads resource packages one by one based on the download task list.
7.  Each time a download task is complete, the game resource acceleration service notifies the game of the download progress and status of this task.
8.  When receiving [DownloadCompletedInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section13627145473413) from the [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method, which indicates that the download is successful, the game can perform operations on the resource files (such as transferring or decompressing the files) in the download path. When receiving [DownloadFailedInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section154451056193512) from the [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method, which indicates that the download fails, the game can execute specific handling logic based on [DownloadFault](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section82071855806). When receiving [AssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1639510932819) from the [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method, which indicates that the download task is paused, the game can call the [resumeAssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81011552114216) method, passing **taskId**, to resume the download task.
9.  The game unsubscribes from download progress and status events from the game resource acceleration service. The [off('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section119038965812) method is used to cancel listening to the download progress event. The [off('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1229111411927) method is used to cancel listening to the download task pause event. The [off('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section145731108615) method is used to cancel listening to the download success event. The [off('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section131235411188) method is used to cancel listening to the download failure event.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[fetchManifestUrl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81101219425)(): Promise<string>

 | 

Obtains the list of resource packages to be downloaded. This API returns the result asynchronously through a promise.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391)(type: 'progress', callback: Callback<DownloadProgressInfo\[\]>): void

 | 

Subscribes to download progress events. This API returns the result through a callback.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013)(type: 'pause', callback: Callback<AssetDownloadTask>): void

 | 

Subscribes to download pause events. This API returns the result through a callback.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section165201771441)(type: 'complete', callback: Callback<DownloadCompletedInfo>): void

 | 

Subscribes to download success events. This API returns the result through a callback.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979)(type: 'fail', callback: Callback<DownloadFailedInfo>): void

 | 

Subscribes to download failure events. This API returns the result through a callback.

 |
| 

[addAssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section104771151219)(context: common.BaseContext, downloadConfig: AssetDownloadConfig): Promise<string>

 | 

Adds a resource package download task. This API returns the result asynchronously through a promise.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section119038965812)(type: 'progress', callback?: Callback<DownloadProgressInfo\[\]>): void

 | 

Unsubscribes from download progress events. This API returns the result through a callback.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1229111411927)(type: 'pause', callback?: Callback<AssetDownloadTask>): void

 | 

Unsubscribes from download pause events. This API returns the result through a callback.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section145731108615)(type: 'complete', callback?: Callback<DownloadCompletedInfo>): void

 | 

Unsubscribes from download success events. This API returns the result through a callback.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section131235411188)(type: 'fail', callback?: Callback<DownloadFailedInfo>): void

 | 

Unsubscribes from download failure events. This API returns the result through a callback.

 |

#### Development Procedure

1.  Import the **assetDownloadManager** module.
    
    import { assetDownloadManager } from '@kit.GraphicsAccelerateKit';
    import { common } from '@kit.AbilityKit';
    
2.  Call the [fetchManifestUrl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81101219425) method to obtain the resource list **manifestUrl**. Then, obtain a download task list based on **manifestUrl**. If **manifestUrl** is not empty, the game obtains the download task list from a Huawei CDN. If **manifestUrl** is empty, the game obtains the download task list from a third-party CDN.
    
    async fetchManifestUrl() {
      let manifestUrl : string = '';
      try {
        manifestUrl = await assetDownloadManager.fetchManifestUrl();
        console.info('AssetAccelDemo', \`Succeeded in fetching manifestUrl, manifestUrl = ${manifestUrl}\`);
      } catch (error) {
        console.error('AssetAccelDemo', \`Failed to fetch manifestUrl, errCode: ${error.code}, errMessage: ${error.message}\`);
        return;
      }
      // Obtain the download task list from a Huawei CDN when **manifestUrl** is not empty or from a third-party CDN when **manifestUrl** is empty.
    }
    
3.  Call the [on('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section171317233391) method to listen to the download progress. Call the [on('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section93468227013) method to listen to whether a download task is paused. Call the [on('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section165201771441) method to listen to whether the download is successful. Call the [on('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section22331871979) method to listen to whether the download fails.
    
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
    
4.  Call the [addAssetDownloadTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section104771151219) method to add a resource package download task.
    
    async addAssetDownloadTask() {
      // Construct the download task configuration information.
      let assetDownload: assetDownloadManager.AssetDownloadConfig = {
        fileName: 'fileName', // File name of a resource to be downloaded.
        url: 'url', // URL of a resource to be downloaded.
        isEssential: false, // Indicates whether the resource to be downloaded is essential.
        identifier: 'identifier', // Identifier information.
        groupId: 'groupId' // Group ID, which is used to identify the resource version information.
      }
      try {
        // Add a resource package download task.
        // Pass a proper context based on the code context.
        const taskId: string = await assetDownloadManager.addAssetDownloadTask(this.getUIContext().getHostContext() as common.Context, assetDownload);
        console.info('AssetAccelDemo', \`Succeeded in adding assetDownloadTask\`);
      } catch (error) {
        console.error('AssetAccelDemo', \`Failed to add assetDownloadTask, errCode:${error.code}, errMessage:${error.message}\`);
      }
    }
    
5.  Call the [off('progress')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section119038965812) method to cancel listening to the download progress event. Call the [off('pause')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section1229111411927) method to cancel listening to the download task pause event. Call the [off('complete')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section145731108615) method to cancel listening to the download success event. Call the [off('fail')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section131235411188) method to cancel listening to the download failure event.
    
    // Unsubscribe from download status and progress events.
    try {
    　assetDownloadManager.off("progress", this.onProgressCallback);
    　assetDownloadManager.off("pause", this.onPauseCallback);
    　assetDownloadManager.off("complete", this.onCompleteCallback);
    　assetDownloadManager.off("fail", this.onFailedCallback);
    } catch (error) {
      console.error('AssetAccelDemo', \`Failed to do assetDownloadManager.off, errCode: ${error.code}, errMessage: ${error.message}\`);
    }
