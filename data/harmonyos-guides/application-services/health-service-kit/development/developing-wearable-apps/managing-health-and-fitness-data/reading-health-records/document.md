# Reading Health Records

#### Scenario

Reads the latest health record.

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

[readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section85773683317)<T extends [HealthSequence](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1038711561532)\>(request: [HealthSequenceReadRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section11615192919718)): Promise<T\[\]>

 | 

Queries the latest health record.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/iTq5jkgHRfO8MUgb8flJ4Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=16DA921EE3DE76C907CCC9D5983E21F4EFC722E65F48A2D23232490629FCD0B9)

Currently, the time parameters in **HealthSequenceReadRequest** do not take effect. Only the latest data on the watch can be returned.

#### Before Getting Started

-   Complete [Applying for Health Service Kit](../../../getting-started/applying-for-health-service-kit/document.md) and [Configuring the Client ID](../../../getting-started/configuring-the-client-id/document.md).
-   Before calling an API for the first time, call the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1571935817328) method to perform initialization.
-   Make sure that you have obtained users' authorization for your app to access specific data types by calling [User Authorization](../../../developing-phone-tablet-apps/managing-user-authorization/document.md#section0247115178), before calling the relevant APIs to access those data types.
-   For details about error codes, refer to [ArkTS API Error Codes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-healthservice). For FAQs, click [FAQs About Health Service Kit](../../../../faqs-about-health-service-kit/document.md).

#### Development Procedure

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Create a request for querying health records.
    
    let healthSequenceReadRequest: healthStore.HealthSequenceReadRequest = {
      healthSequenceDataType: healthStore.healthSequenceHelper.sleepRecord.DATA\_TYPE,
      startTime: 1695740400000,
      endTime: 1695769200000,
      readOptions: {
        withDetails: true
      }
    }
    
3.  Call [readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section85773683317) to query the data and process the returned result.
    
    try {
      const healthSequences = await healthStore.readData(healthSequenceReadRequest);
      hilog.info(0x0000, 'testTag', 'Succeeded in reading data.'); 
      healthSequences.forEach((healthSequence) => {
        hilog.info(0x0000, 'testTag', \`the start time is ${healthSequence.startTime}.\`);
        hilog.info(0x0000, 'testTag', \`the end time is ${healthSequence.endTime}.\`);
        Object.keys(healthSequence.summaries).forEach((key) => {
          hilog.info(0x0000, 'testTag', \`the summaries of ${key} is ${healthSequence.summaries\[key\]}.\`);
        });
      });
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to read data. Code: ${err.code}, message: ${err.message}\`);
    }
