# Reading Workout Records

#### Scenario

Reads the latest workout record.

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

[readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section410015582312)<T extends [ExerciseSequence](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section17704373316)\>(request: [ExerciseSequenceReadRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section17500162113363)): Promise<T\[\]>

 | 

Queries the latest workout record.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/d4vqpRFJTBq-oZMKygH_dA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=87DEFF2D07B00965FBBDDD08E40C3B28742C54073AB6F753FB5E7CF246136A94)

Currently, the time parameters in **ExerciseSequenceReadRequest** do not take effect. Only the latest data on the watch can be returned.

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
    
    // Query running records.
    const sequenceReadRequest: healthStore.ExerciseSequenceReadRequest<healthStore.exerciseSequenceHelper.running.DetailFields> = {
      startTime: 1698040800000,
      endTime: 1698042600000,
      exerciseType: healthStore.exerciseSequenceHelper.running.EXERCISE\_TYPE,
      count: 1,
      sortOrder: 1,
      readOptions: {
        withPartialDetails: \['exerciseHeartRate', 'altitude'\] 
     }
    };
    
3.  Call [readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section410015582312) to query the data and process the returned result.
    
    try {
      const runningSequences = await healthStore.readData<healthStore.exerciseSequenceHelper.running.Model>(sequenceReadRequest);
      hilog.info(0x0000, 'testTag', 'Succeeded in reading data.');
      runningSequences.forEach((runningSequence) => {
        hilog.info(0x0000, 'testTag', \`the start time is ${runningSequence.startTime}.\`);
        hilog.info(0x0000, 'testTag', \`the end time is ${runningSequence.endTime}.\`);
        Object.keys(runningSequence.summaries).forEach((key) => {
          Object.keys(runningSequence.summaries\[key\]).forEach((fieldName) => {
            hilog.info(0x0000, 'testTag', \`the summaries of ${key} field ${fieldName} is ${runningSequence.summaries\[key\]\[fieldName\]}.\`);
          });
        });
      });
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to read data. Code: ${err.code}, message: ${err.message}\`);
    }
