# Reading Health and Fitness Sampling Data

#### Scenario

Reads the latest health and fitness sampling data.

#### Constraints

This feature is supported since 5.1.1(19) Release.

#### API Description

| 
API Name

 | 

Description

 |
| :-- | :-- |
| 

[readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section193411928192218)<T extends [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323)\>(request: [SamplePointReadRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1419811172920)): Promise<T\[\]>

 | 

Queries the latest health and fitness sampling data.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/eKur_2gmSumMxB8AkleStQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=663D451D99FB0C91AE9473C0DD45DBF6B369CA3DDC2B7059CEEDC6A51FD2C23A)

Currently, the time parameters in **SamplePointReadRequest** do not take effect. Only the latest data on the watch can be returned. To read real-time daily activity data, use the [Real-time Activity Rings Data](../real-time-activity-rings-data/document.md) API.

#### Before Getting Started

-   Complete [Applying for Health Service Kit](../../../getting-started/applying-for-health-service-kit/document.md) and [Configuring the Client ID](../../../getting-started/configuring-the-client-id/document.md).
-   Before calling an API for the first time, call the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1571935817328) method to perform initialization.
-   Make sure that you have obtained users' authorization for your app to access specific data types by calling [User Authorization](../../../developing-phone-tablet-apps/managing-user-authorization/document.md#section0247115178), before calling the relevant APIs to access those data types.
-   For details about error codes, refer to [ArkTS API Error Codes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-healthservice). For FAQs, click [FAQs About Health Service Kit](../../../../faqs-about-health-service-kit/document.md).

#### Development Procedure

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Create a query request.
    
    let samplePointReadRequest: healthStore.SamplePointReadRequest = {
      samplePointDataType: healthStore.samplePointHelper.bodyTemperature.DATA\_TYPE,
      startTime: 1698633801000,
      endTime: 1698633801000,
      fields: {
        bodyTemperature: 39
      }
    }
    
3.  Call [readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section193411928192218) to query the data and process the returned result.
    
    try {
      let samplePoints = await healthStore.readData(samplePointReadRequest);
      samplePoints.forEach((samplePoint) => {
        hilog.info(0x0000, 'testTag', \`Succeeded in reading data, the bodyTemperature is ${samplePoint.fields.bodyTemperature}.\`);
      });
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to read data. Code: ${err.code}, message: ${err.message}\`);
    }
