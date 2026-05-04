# Health and Fitness Sampling Data

#### Scenario

**SamplePoint** indicates the samples of a specific data type collected at a certain time (or within a period of time). It consists of the time, sample value, and data source and supports operations such as saving, reading, and deleting.

#### API Description

| 
API Name

 | 

Description

 |
| :-- | :-- |
| 

[saveData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section16752162611317)(sampleData: [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323)\[\] | [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323)): Promise<void>

 | 

Saves health and fitness sampling data. The input parameter is a [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323) or a [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323) array.

 |
| 

[readData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section193411928192218)<T extends [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323)\>(request: [SamplePointReadRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1419811172920)): Promise<T\[\]>

 | 

Queries health and fitness sampling data. You can use [SamplePointReadRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1419811172920) to set query conditions and query data by data type, field, or time range.

 |
| 

[deleteData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section17146141511121)(samplePoint: [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323) | [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323)\[\]): Promise<void>

 | 

Deletes health and fitness sampling data based on the input parameter, which can be a [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323) or a [SamplePoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section341712418323) array.

 |
| 

[deleteData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section1502957143419)(request: [SamplePointDeleteRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1680218365918) | [SamplePointDeleteRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1680218365918)\[\]): Promise<void>

 | 

Deletes health and fitness sampling data by [SamplePointDeleteRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1680218365918). You can delete data by data type, time range, or data source.

 |
| 

[aggregateData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section4878142184216)<T extends [AggregateResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section19656142151412)\>(request: [AggregateRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section599483722019) | [AggregateRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section599483722019)\[\]): Promise<T\[\]>

 | 

Aggregates and queries health and fitness sampling data. You can set the data type and aggregation metrics by calling [AggregateRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section599483722019).

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/jwEaH6eBSyOv04F7lcra2w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0B840BE03C886DDBD4E46B7AB4B6F71E68EA89EF2089B153A715C6015B65C881)

There is a delay in data reporting when you call **aggregateData** to read daily activity data. Therefore, you are advised to use the API for [Real-time Activity Rings Data](../real-time-activity-rings-data/document.md) instead to read real-time daily activity data.

#### Before Getting Started

-   Complete [Applying for Health Service Kit](../../../getting-started/applying-for-health-service-kit/document.md) and [Configuring the Client ID](../../../getting-started/configuring-the-client-id/document.md).
-   Before calling an API for the first time, call the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section1571935817328) method to perform initialization.
-   Make sure that you have obtained users' authorization for your app to access specific data types by calling [User Authorization](../../managing-user-authorization/document.md#section0247115178), before calling the relevant APIs to access those data types.
-   For details about error codes, refer to [ArkTS API Error Codes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-healthservice). For FAQs, click [FAQs About Health Service Kit](../../../../faqs-about-health-service-kit/document.md).

#### Development Procedure

## Saving Health and Fitness Data

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Obtain **dataSourceId**. Refer to [Managing Data Sources](../../managing-data-sources/document.md) to insert a new data source or read an existing data source.
3.  Create health and fitness sampling data.
    
    let samplePoint: healthStore.samplePointHelper.bodyTemperature.Model = {
      dataType: healthStore.samplePointHelper.bodyTemperature.DATA\_TYPE,
      startTime: 1698633801000,
      endTime: 1698633801000,
      localDate: '10/30/2023',
      timeZone: '+0800',
      modifiedTime: 1698633801000,
    // Pass the value of **dataSourceId** returned when you call **insertDataSource** to insert a new data source, or read the value of **dataSourceId** of an existing data source.
      dataSourceId: 'xxx',
      fields: {
        bodyTemperature: 39
      }
    }
    
4.  Call [saveData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#en-us_topic_0000001768344397_section16752162611317) to save the data and process the returned result.
    
    try {
      await healthStore.saveData(samplePoint);
      hilog.info(0x0000, 'testTag', 'Succeeded in saving data.');
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to save data. Code: ${err.code}, message: ${err.message}\`);
    }
    

## Reading Health and Fitness Data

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
    

## Deleting Specific Health and Fitness Sampling Data

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    

2.  Query the health and fitness sampling data to be deleted.
    
    let samplePointReadRequest: healthStore.SamplePointReadRequest = {
      samplePointDataType: healthStore.samplePointHelper.bodyTemperature.DATA\_TYPE,
      startTime: 1698633801000,
      endTime: 1698633801000
    }
    let samplePoints: healthStore.SamplePoint\[\] = await healthStore.readData(samplePointReadRequest);
    
3.  Call [deleteData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section17146141511121) to delete the data and process the returned result.
    
    try {
      for (let index = 0; index < samplePoints.length; index++) {
        const samplePoint = samplePoints\[index\];
        await healthStore.deleteData(samplePoint);
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in deleting data.');
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to delete data. Code: ${err.code}, message: ${err.message}\`);
    }
    

## Deleting Health and Fitness Data as Requested

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Create a deletion request.
    
    let samplePointDeleteRequest: healthStore.SamplePointDeleteRequest = {
      dataType: healthStore.samplePointHelper.bodyTemperature.DATA\_TYPE,
      startTime: 1698633801000,
      endTime: 1698633801000
    }
    
3.  Call [deleteData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section17146141511121) to delete the data and process the returned result.
    
    try {
      await healthStore.deleteData(samplePointDeleteRequest);
      hilog.info(0x0000, 'testTag', 'Succeeded in deleting data.');
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to delete data. Code: ${err.code}, message: ${err.message}\`);
    }
    

## Aggregation Query

1.  Import the Health Service Kit functional module and related public modules.
    
    import { healthStore } from '@kit.HealthServiceKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Create an aggregation query request.
    
    let aggregateRequest: healthStore.AggregateRequest<healthStore.samplePointHelper.dailyActivities.AggregateFields> = {
      dataType: healthStore.samplePointHelper.dailyActivities.DATA\_TYPE,
      metrics: {
        step: \['sum'\],
        calorie: \['sum'\],
        distance: \['sum'\],
        climbHighAltitude:\['sum'\],
        isIntensity: \['sum'\],
        isStand: \['sum'\]
     },
      groupBy: {
        unitType: healthStore.GroupUnitType.DAY
      },
      startLocalDate: '10/30/2023',
      endLocalDate: '10/30/2023'
    }
    
3.  Call [aggregateData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/health-api-healthstore#section4878142184216) to query the data and process the returned result.
    
    try {
      const aggregateResults = await healthStore.aggregateData<healthStore.samplePointHelper.dailyActivities.AggregateResult>(aggregateRequest);
      hilog.info(0x0000, 'testTag', 'Succeeded in reading data.');
      aggregateResults.forEach((aggregateResult) => {
        hilog.info(0x0000, 'testTag', \`the start time is ${aggregateResult.startTime}.\`);
        hilog.info(0x0000, 'testTag', \`the end time is ${aggregateResult.endTime}.\`);
        Object.keys(aggregateResult.fields).forEach((fieldName) => {
          hilog.info(0x0000, 'testTag', \`the sum of ${fieldName} is ${aggregateResult.fields\[fieldName\].sum}.\`);
        });
      });
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to read data. Code: ${err.code}, message: ${err.message}\`);
    }
