# Why Does the App Log Display ""state":65" and the Upload Process Log Display "403 Forbidden" When a File Fails to Be Uploaded Using Cloud Storage?

**Problem**

Two error messages are displayed when a file fails to be uploaded using Cloud Storage:

-   The app log displays ""state":65".
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/SWYNPdNLR2Ke3mAe9YJU7w/en-us_image_0000002474214289.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062102Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D692659365E85390CA3DD24DCF970081F1BD5B5E8632163C27A70B17B24E77D7)
    
-   The upload process log displays "403 Forbidden". (You can set the **No filters** mode and search with keyword **C01C50**.)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/Vr3VOu1fQ52cimGXR847Aw/en-us_image_0000002440774452.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062102Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DBE2E135F4AF7612AF16D7ECD916E86EC8B2DFBE642BB51F4F1AE000E111E1D5)
    

**Solution**

To troubleshoot this issue, perform the following steps:

1.  Verify that the app signing mode is correct. Currently, Cloud Foundation Kit supports two signing modes: [automatically signing an app associated with a registered app](../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section20943184413328) or [manual signing](../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233).
2.  Ensure that you have obtained the user credential through [AuthProvider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/cloudfoundation-cloudcommon#section136610231214). If no user credential has been configured, the server will return the "403 Forbidden" error message.
