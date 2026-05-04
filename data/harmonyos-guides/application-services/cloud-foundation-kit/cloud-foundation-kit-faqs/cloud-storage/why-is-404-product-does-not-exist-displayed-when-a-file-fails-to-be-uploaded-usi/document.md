# Why Is "404:Product does not exist" Displayed When a File Fails to Be Uploaded Using Cloud Storage?

**Problem**

HiLog displays the message "404:Product does not exist" after a file fails to be uploaded using Cloud Storage.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/BtL27vqhSpyUYKgJF7JNng/en-us_image_0000002440934292.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062102Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=90A1479B5CDC7578E76199830015E167C07027FDBDA355DF294FE97D8BADBD38)

**Solution**

This error is returned by the Cloud Storage server because the Cloud Storage service has not been enabled. Therefore, [enable Cloud Storage](../../../getting-started/enabling-cloud-storage/document.md).
