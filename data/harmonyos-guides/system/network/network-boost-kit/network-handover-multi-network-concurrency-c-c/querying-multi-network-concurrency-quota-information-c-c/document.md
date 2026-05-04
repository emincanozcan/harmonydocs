# Querying Multi-Network Concurrency Quota Information (C/C++)

Starting from version 6.0.2(22), this kit supports the function of querying multi-network concurrency quota information.

#### Use Case

Since multi-network concurrency for network acceleration is governed by quotas, your app can obtain the remaining quota information and allocate the number of acceleration sessions and acceleration duration accordingly. The quota information is updated every 24 hours. If the quota (number of sessions or duration) is used up, access to multi-network concurrency will be restricted, and an error code will be returned. The quota will be re-allocated 24 hours later.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/network-boost-c-module).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

int32\_t HMS\_NetworkBoost\_GetMultiPathQuotaStats(NetworkBoost\_MultiPathQuota \*quota)

 | 

Obtains the quota information of multi-network concurrency, including the used and remaining quotas.

 |

#### Development Procedure

1.  Import the Network Boost Kit module.
    
    #include "NetworkBoostKit/network\_boost\_handover.h"
    #include <cstdio>
    
2.  Add the following library to the **CMakeLists.txt** file. For details, please refer to [Preparations for C API Development](../../preparations/document.md#section16821202143413).
    
    libnetwork\_boost.so
    
3.  Call the **GetMultiPathQuotaStats** API to obtain multi-network concurrency quota information.
    
    int32\_t GetMultiPathQuotaStats()
    {
        NetworkBoost\_MultiPathQuota quota = { 0 };
        int32\_t ret = HMS\_NetworkBoost\_GetMultiPathQuotaStats(&quota);
        printf("Result for obtaining multi-network concurrency quota information: %d\\n", ret);
        printf("Used quota duration of multi-network concurrency: %d\\n", quota.used.duration);
        printf("Used quota sessions of multi-network concurrency: %d\\n", quota.used.count);
        printf("Remaining quota duration of multi-network concurrency: %d\\n", quota.remaining.duration);
        printf("Remaining quota sessions of multi-network concurrency: %d\\n", quota.remaining.count);
        return ret;
    }
