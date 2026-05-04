# Listening to the Multi-Network Concurrency Status (C/C++)

Starting from version 6.0.2(22), this kit supports the function of listening to the multi-network concurrency status.

#### Use Case

Your app can listen to the multi-network concurrency status to detect any changes on available network paths and select an appropriate strategy for transmitting data through them.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/network-boost-c-module).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

int32\_t HMS\_NetworkBoost\_RegisterMultiPathStateChangeCallback(HMS\_NetworkBoost\_OnMultiPathStateChangecallback, uint32\_t \*callbackId)

 | 

Registers the callback triggered when a multi-network concurrency status change event occurs.

 |
| 

int32\_t HMS\_NetworkBoost\_UnregisterMultiPathStateChangeCallback(uint32\_t callbackId)

 | 

Deregisters the callback triggered when a multi-network concurrency status change event occurs.

 |

#### Development Procedure

1.  Import the Network Boost Kit module.
    
    #include "NetworkBoostKit/network\_boost\_handover.h"
    #include <cstdio>
    
2.  Add the following library to the **CMakeLists.txt** file. For details, please refer to [Preparations for C API Development](../../preparations/document.md#section16821202143413).
    
    libnetwork\_boost.so
    
3.  Call the **HMS\_NetworkBoost\_RegisterMultiPathStateChangeCallback** API to register the callback for obtaining multi-network concurrency status change information.
    
    uint32\_t callbackId = 0;
    void onMultiPathStateChangeCallback(NetworkBoost\_MultiPathStateChange\* result)
    {
        // Callback for multi-network concurrency status changes.
    }
    
    int32\_t RegisterMultiPathStateChange()
    { 
        // Register the callback and obtain the callback ID.
        int32\_t ret = HMS\_NetworkBoost\_RegisterMultiPathStateChangeCallback(onMultiPathStateChangeCallback, &callbackId);
        printf("Result for registering the multi-network concurrency status change callback: %d, Id: %d\\n", ret, callbackId);
        return ret;
    }
    
4.  Deregister the multi-network concurrency status change callback after your app process ends.
    
    int32\_t UnregisterMultiPathStateChange() {
        // Deregister the callback using the callback ID obtained during registration.
        int32\_t ret = HMS\_NetworkBoost\_UnregisterMultiPathStateChangeCallback(callbackId);
        printf("Result for deregistering the multi-network concurrency status change callback: %d\\n", ret);
        return ret;
    }
