# What should I do when the message "failed to install bundle. install debug type not same " is displayed during HAP installation?

**Cause**

The debugging information of the HAP to be installed is inconsistent with that of the HAP already installed on the device.

**Solution**

1.  Check the **debug** configuration of the application on the device, as shown in the following figure.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/sCH1z-4QQ2aFOZp7OxeMXA/en-us_image_0000002229758797.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062537Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0CA0F690D1C4A07ECD68D2B88D482CBA9E64B26B00B69167BCBABA6A08FBC249 "Click to enlarge")
    
2.  Check whether the value of the **debuggable** field (default value: **false**) in the **build-profile.json5** file of the module is the same as the debug configuration. If they are different, change them to be the same.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/vxW-XVgAQWePMYXdnE6acQ/en-us_image_0000002229604297.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062537Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BC12A28AFAA9519861EFCA5DC090C07E19ECFEDB66A92A538D85B5FA2DA6F570 "Click to enlarge")
