# Real-time Activity Rings Data

#### Scenario

Real-time Activity rings data includes real-time step count, active calories, workout duration, hours active, and workout goals.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/BZ1fqRU2RqqBVRwC42MzTw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8B658DF11498FCB594C0CADFDA0F8D717473245BB318E40BEF5698B9F6E50784)

This API requires the scope to read daily activity data. For details, please refer to [Scope Description](../../../data-types/scope-description/document.md).

#### Constraints

This feature is supported since 5.1.1(19) Release.

#### OAuth Scope

To apply for the required scopes, go to **Activity data** > **Daily activity summary (read)** on the Console of HUAWEI Developers.

#### API Description

| 
API Name

 | 

Description

 |
| :-- | :-- |
| 

[readActivityReport](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthservice#section9432058162017)(): Promise<[ActivityReport](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthservice#section17562157135210)\>

 | 

Reads real-time Activity rings data.

 |

#### Before Getting Started

-   Complete [Applying for Health Service Kit](../../../getting-started/applying-for-health-service-kit/document.md) and [Configuring the Client ID](../../../getting-started/configuring-the-client-id/document.md).
-   Before calling an API for the first time, call the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1571935817328) method to perform initialization.
-   Make sure that you have obtained users' authorization for your app to read daily activity data (refer to [Scope Description](../../../data-types/scope-description/document.md)) by calling [User Authorization](../../../developing-phone-tablet-apps/managing-user-authorization/document.md#section0247115178), before you can read real-time Activity rings data.
-   For details about error codes, refer to [ArkTS API Error Codes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-healthservice). For FAQs, click [FAQs About Health Service Kit](../../../../faqs-about-health-service-kit/document.md).

#### Development Procedure

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthService } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Call [readActivityReport](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthservice#section9432058162017) to read real-time Activity rings data and process the returned result.
    
    try {
      const result: healthService.workout.ActivityReport = await healthService.workout.readActivityReport();
      
      hilog.info(0x0000, 'testTag', 'Succeeded in reading ActivityReport');
      Object.keys(result).forEach(key => {
        hilog.info(0x0000, 'testTag', \`the ${key} is ${result\[key\]}\`);
      });
    } catch(err) {
      hilog.error(0x0000, 'testTag', \`Failed to read ActivityReport. Code: ${err.code}, message: ${err.message}\`);
    }
