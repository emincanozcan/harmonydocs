# Listening to Multi-Network Concurrency Suggestions (C/C++)

Starting from version 6.0.2(22), this kit supports the function of listening to multi-network concurrency suggestions.

#### Use Case

When the device detects that an app may need to use multi-network concurrency for network acceleration in specific scenarios such as weak signal and network handover, it provides relevant suggestions. Your app can listen to these suggestions and decide whether to initiate a multi-network concurrency request.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/network-boost-c-module).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

int32\_t HMS\_NetworkBoost\_RegisterMultiPathRecommendationCallback(HMS\_NetworkBoost\_OnMultiPathRecommendationcallback, uint32\_t \*callbackId)

 | 

Registers the callback triggered when the multi-network concurrency suggestion provided by the device changes.

 |
| 

int32\_t HMS\_NetworkBoost\_UnregisterMultiPathRecommendationCallback(uint32\_t callbackId)

 | 

Deregisters the callback triggered when the multi-network concurrency suggestion provided by the device changes.

 |

#### Development Procedure

1.  Import the Network Boost Kit module.
    
    #include "NetworkBoostKit/network\_boost\_handover.h"
    #include <cstdio>
    
2.  Add the following library to the **CMakeLists.txt** file. For details, please refer to [Preparations for C API Development](../../preparations/document.md#section16821202143413).
    
    libnetwork\_boost.so
    
3.  Call the **HMS\_NetworkBoost\_RegisterMultiPathRecommendationCallback** API to register the callback for obtaining multi-network concurrency suggestion change information.
    
    uint32\_t callbackId = 0;
    void onMultiPathRecommendationCallback(NetworkBoost\_MultiPathRecommendation\* recommendation)
    {
        // Callback for multi-network concurrency suggestion changes.
    }
    
    int32\_t RegisterMultiPathRecommendation()
    { 
        // Register the callback and obtain the callback ID.
        int32\_t ret = HMS\_NetworkBoost\_RegisterMultiPathRecommendationCallback(onMultiPathRecommendationCallback, &callbackId);
        printf("Result for registering the multi-network concurrency suggestion change callback: %d, Id: %d\\n", ret, callbackId);
        return ret;
    }
    
4.  Deregister the multi-network concurrency suggestion change callback after your app process ends.
    
    int32\_t UnregisterMultiPathRecommendation() {
        // Deregister the callback using the callback ID obtained during registration.
        int32\_t ret = HMS\_NetworkBoost\_UnregisterMultiPathRecommendationCallback(callbackId);
        printf("Result for deregistering the multi-network concurrency suggestion change callback: %d\\n", ret);
        return ret;
    }
