# Initiating and Releasing Multi-Network Concurrency (C/C++)

Starting from version 6.0.2(22), this kit supports the function of initiating and releasing multi-network concurrency.

#### Use Case

Your app can initiate multi-network concurrency for network acceleration based on the service needs and relevant suggestions provided by the device, and promptly release it when the use is complete. Wi-Fi–cellular and primary–secondary SIM combinations are supported for concurrency. Connection paths cannot be freely combined. All combinations are determined by the device.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/7CXeKH69QfWSzulynBoMhA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062017Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2E2EAA921ED98B2D66C066575793614ACA88ADBC53577E689A59F04F147A4E4C)

-   Primary–secondary SIM concurrency requires that **Smart Data Switch** be enabled and depends on the frequency bands of the networks the two SIMs reside on. If concurrency conditions are not met, such as both SIMs using the same carrier, multi-network concurrency initiation will fail.
-   Due to hardware restrictions, some devices do not support multi-network concurrency in dual-SIM scenarios. You can check the returned error code for details.
-   If the current transmission protocol does not support a specific network to be added for multi-network concurrency, that network cannot be used. For example, if [HTTP](../../../network-kit/network-access/using-http-for-network-access/document.md) supports only the default network, but does not support the added network, multi-network concurrency is not available.

#### Preparations

To initiate multi-network concurrency, ensure that the network acceleration switch must be enabled under **Settings** > **Mobile network** > **Network acceleration** on the device. If you cannot find this switch on a device, the device/ROM does not support multi-network concurrency.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/network-boost-c-module).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

int32\_t HMS\_NetworkBoost\_RequestMultiPath(HMS\_NetworkBoost\_OnMultiPathRequestResult result)

 | 

Initiates a multi-network concurrency request.

 |
| 

int32\_t HMS\_NetworkBoost\_ReleaseMultiPath()

 | 

Releases multi-network concurrency.

 |

#### Development Procedure

1.  Import the Network Boost Kit module.
    
    #include "NetworkBoostKit/network\_boost\_handover.h"
    #include <cstdio>
    
2.  Add the following library to the **CMakeLists.txt** file. For details, please refer to [Preparations for C API Development](../../preparations/document.md#section16821202143413).
    
    libnetwork\_boost.so
    
3.  Initiate a multi-network concurrency request and listen to any changes on the multi-network concurrency status.
    
    void onMultiPathRequestResultCallback(NetworkBoost\_MultiPathRequestResult\* result)
    {
        // Process the multi-network concurrency request result.
    }
    
    int32\_t ReleasetMultipath()
    { 
        // Initiate a multi-network concurrency request.
        int32\_t ret = HMS\_NetworkBoost\_RequestMultiPath(onMultiPathRequestResultCallback);
        printf("Result for registering the multi-network concurrency suggestion change callback: %d, Id: %d\\n", ret, callbackId);
        return ret;
    }
    
4.  Call the **ReleasetMultipath** API to release multi-network concurrency after your app process ends.
    
    int32\_t ReleasetMultipath() 
    {
        // Release multi-network concurrency.
        int32\_t ret = HMS\_NetworkBoost\_ReleaseMultiPath();
        printf("Result for releasing multi-network concurrency: %d\\n", ret);
        return ret;
    }
