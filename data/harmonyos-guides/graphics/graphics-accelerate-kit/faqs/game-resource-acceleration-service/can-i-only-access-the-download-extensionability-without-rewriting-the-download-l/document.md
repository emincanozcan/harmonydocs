# Can I Only Access the Download ExtensionAbility Without Rewriting the Download Logic or Middleware in the Game Engine?

Yes. Only accessing the download ExtensionAbility is allowed.

However, it is recommended that you use [removeAllAssetDownloadTasks](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section2809432393) to remove all download tasks from the system when the app starts running in the foreground. Download tasks that have been completed can be reused to avoid repeated download. For unfinished download tasks, you are advised to use the app's own downloader for redownload.
