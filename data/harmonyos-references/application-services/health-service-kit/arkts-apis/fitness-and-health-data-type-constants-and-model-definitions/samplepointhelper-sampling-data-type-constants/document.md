# samplePointHelper (Sampling Data Type Constants)

This module provides sampling data type constants and data models.

**Start version**: 5.0.0(12)

#### Module Import

import { healthStore } from '@kit.HealthServiceKit';

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/IF3URC44RjGPRmNXAupNNA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062508Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FFF2BEB9B4CEEBBB8C24157B981771C25A9ADA751DF1447333625CA2A13F4159)

This module is a sub-module of **healthStore** and needs to be used in **healthStore.samplePointHelper** mode.

#### bloodOxygenSaturation

SpO2 constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

SpO2 data type.

 |

#### \[h2\]Model

type Model = healthModels.BloodOxygenSaturation

Data model for SpO2 sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BloodOxygenSaturation](../healthmodels-health-and-fitness-data-model/document.md#section4460144920180)

 | 

Data model for SpO2 sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.BloodOxygenSaturation

List of SpO2 sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.BloodOxygenSaturation](../healthfields-fitness-and-health-data-fields/document.md#section445762631310)

 | 

List of SpO2 sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.BloodOxygenSaturationAggregateResult

Model for SpO2 sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BloodOxygenSaturationAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section597231954018)

 | 

Model for SpO2 sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.BloodOxygenSaturationAggregateRequest

Model for requesting aggregation of SpO2 sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BloodOxygenSaturationAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section362414246403)

 | 

Model for requesting aggregation of SpO2 sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.BloodOxygenSaturationAggregation

List of aggregate fields supported by SpO2 sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.BloodOxygenSaturationAggregation](../healthfields-fitness-and-health-data-fields/document.md#section1669661225716)

 | 

List of aggregate fields supported by SpO2 sampling data.

 |

#### bloodPressure

Blood pressure constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Blood pressure data type.

 |

#### \[h2\]Model

type Model = healthModels.BloodPressure

Data model for blood pressure sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BloodPressure](../healthmodels-health-and-fitness-data-model/document.md#section3682114103016)

 | 

Data model for blood pressure sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.BloodPressure

List of blood pressure sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.BloodPressure](../healthfields-fitness-and-health-data-fields/document.md#section757514113583)

 | 

List of blood pressure sampling data fields.

 |

#### bodyTemperature

Body temperature constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Body temperature data type.

 |

#### \[h2\]Model

type Model = healthModels.BodyTemperature

Data model for body temperature sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BodyTemperature](../healthmodels-health-and-fitness-data-model/document.md#section163973109173)

 | 

Data model for body temperature sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.BodyTemperature

List of body temperature sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.BodyTemperature](../healthfields-fitness-and-health-data-fields/document.md#section169357517159)

 | 

List of body temperature sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.BodyTemperatureAggregateResult

Model for body temperature sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BodyTemperatureAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section6662725124415)

 | 

Model for body temperature sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.BodyTemperatureAggregateRequest

Model for requesting aggregation of body temperature sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.BodyTemperatureAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section3663325204419)

 | 

Model for requesting aggregation of body temperature sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.BodyTemperatureAggregation

List of aggregate fields supported by body temperature sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.BodyTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section0126118114915)

 | 

List of aggregate fields supported by body temperature sampling data.

 |

#### dailyActivities

Daily activity constant and data model.

**Atomic service API**: This API can be used in atomic services since API version 5.0.0(12).

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**Atomic service API**: This API can be used in atomic services since API version 5.0.0(12).

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Daily activity data type.

 |

#### \[h2\]Model

type Model = healthModels.DailyActivities

Data model for daily activity sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.DailyActivities](../healthmodels-health-and-fitness-data-model/document.md#section1950102725213)

 | 

Data model for daily activity sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.DailyActivities

List of daily activity sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.DailyActivities](../healthfields-fitness-and-health-data-fields/document.md#en-us_topic_0000001768344397_section19505904120)

 | 

List of daily activity sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.DailyActivitiesAggregateResult

Model for daily activity sampling data aggregation results.

**Atomic service API**: This API can be used in atomic services since API version 5.0.0(12).

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.DailyActivitiesAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section197361850135310)

 | 

Model for daily activity sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.DailyActivitiesAggregateRequest

Model for requesting aggregation of daily activity sampling data.

**Atomic service API**: This API can be used in atomic services since API version 5.0.0(12).

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.DailyActivitiesAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section96562416465)

 | 

Model for requesting aggregation of daily activity sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.DailyActivitiesAggregation

List of aggregate fields supported by daily activity sampling data.

**Atomic service API**: This API can be used in atomic services since API version 5.0.0(12).

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.DailyActivitiesAggregation](../healthfields-fitness-and-health-data-fields/document.md#section21520371218)

 | 

List of aggregate fields supported by daily activity sampling data.

 |

#### emotion

Emotion constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Emotion data type.

 |

#### \[h2\]Model

type Model = healthModels.Emotion

Data model for emotion sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Type

 | 

**Description**

 |
| :-- | :-- |
| 

[healthModels.Emotion](../healthmodels-health-and-fitness-data-model/document.md#section1360442913818)

 | 

Data model for emotion sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.Emotion

List of emotion sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Type

 | 

**Description**

 |
| :-- | :-- |
| 

[healthFields.Emotion](../healthfields-fitness-and-health-data-fields/document.md#section19971754101817)

 | 

List of emotion sampling data fields.

 |

#### heartRate

Dynamic heart rate constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Dynamic heart rate data type.

 |

#### \[h2\]Model

type Model = healthModels.HeartRate

Data model for dynamic heart rate sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.HeartRate](../healthmodels-health-and-fitness-data-model/document.md#section158575417544)

 | 

Data model for dynamic heart rate sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.HeartRate

List of dynamic heart rate sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.HeartRate](../healthfields-fitness-and-health-data-fields/document.md#section370919372088)

 | 

List of dynamic heart rate sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.HeartRateAggregateResult

Model for dynamic heart rate sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.HeartRateAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section1618986154718)

 | 

Model for dynamic heart rate sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.HeartRateAggregateRequest

Model for requesting aggregation of dynamic heart rate sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.HeartRateAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section419015624713)

 | 

Model for requesting aggregation of dynamic heart rate sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.HeartRateAggregation

List of aggregate fields supported by dynamic heart rate sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.HeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section16703114311507)

 | 

List of aggregate fields supported by dynamic heart rate sampling data.

 |

#### heartRateVariability

Heart rate variability constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Heart rate variability data type.

 |

#### \[h2\]Model

type Model = healthModels.HeartRateVariability

Data model for heart rate variability sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Type

 | 

**Description**

 |
| :-- | :-- |
| 

[healthModels.HeartRateVariability](../healthmodels-health-and-fitness-data-model/document.md#section476295519419)

 | 

Data model for heart rate variability sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.HeartRateVariability

List of heart rate variability sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.1.0(18)

| 
Type

 | 

**Description**

 |
| :-- | :-- |
| 

[healthFields.HeartRateVariability](../healthfields-fitness-and-health-data-fields/document.md#section19727135714284)

 | 

List of heart rate variability sampling data fields.

 |

#### height

Height constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Height data type.

 |

#### \[h2\]Model

type Model = healthModels.Height

Data model for height sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.Height](../healthmodels-health-and-fitness-data-model/document.md#section53612024115018)

 | 

Data model for height sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.Height

List of height sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.Height](../healthfields-fitness-and-health-data-fields/document.md#section8653722114617)

 | 

List of height sampling data fields.

 |

#### restingHeartRate

Resting heart rate constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Resting heart rate data type.

 |

#### \[h2\]Model

type Model = healthModels.RestingHeartRate

Data model for resting heart rate sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.RestingHeartRate](../healthmodels-health-and-fitness-data-model/document.md#section15611411402)

 | 

Data model for resting heart rate sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.RestingHeartRate

List of resting heart rate sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.RestingHeartRate](../healthfields-fitness-and-health-data-fields/document.md#section126714462018)

 | 

List of resting heart rate sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.RestingHeartRateAggregateResult

Model for resting heart rate sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.RestingHeartRateAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section179020215478)

 | 

Model for resting heart rate sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.RestingHeartRateAggregateRequest

Model for requesting aggregation of resting heart rate sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.RestingHeartRateAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section690314211475)

 | 

Model for requesting aggregation of resting heart rate sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.RestingHeartRateAggregation

List of aggregate fields supported by resting heart rate sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.RestingHeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section11821829192414)

 | 

List of aggregate fields supported by resting heart rate sampling data.

 |

#### skinTemperature

Skin temperature constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Skin temperature data type.

 |

#### \[h2\]Model

type Model = healthModels.SkinTemperature

Data model for skin temperature sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.SkinTemperature](../healthmodels-health-and-fitness-data-model/document.md#section20161955257)

 | 

Data model for skin temperature sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.SkinTemperature

List of skin temperature sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.SkinTemperature](../healthfields-fitness-and-health-data-fields/document.md#section1987717196217)

 | 

List of skin temperature sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.SkinTemperatureAggregateResult

Model for skin temperature sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.SkinTemperatureAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section196931933174713)

 | 

Model for skin temperature sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.SkinTemperatureAggregateRequest

Model for requesting aggregation of skin temperature sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.SkinTemperatureAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section17694123374713)

 | 

Model for requesting aggregation of skin temperature sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.SkinTemperatureAggregation

List of aggregate fields supported by skin temperature sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.SkinTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section140143554319)

 | 

List of aggregate fields supported by skin temperature sampling data.

 |

#### stress

Stress constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Stress data type.

 |

#### \[h2\]Model

type Model = healthModels.Stress

Data model for stress sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.Stress](../healthmodels-health-and-fitness-data-model/document.md#section91515324419)

 | 

Data model for stress sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.Stress

List of stress sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.Stress](../healthfields-fitness-and-health-data-fields/document.md#section1199164115227)

 | 

List of stress sampling data fields.

 |

#### \[h2\]AggregateResult

type AggregateResult = healthModels.StressAggregateResult

Model for stress sampling data aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.StressAggregateResult](../healthmodels-health-and-fitness-data-model/document.md#section9313947104710)

 | 

Model for stress sampling data aggregation results.

 |

#### \[h2\]AggregateRequest

type AggregateRequest = healthModels.StressAggregateRequest

Model for requesting aggregation of stress sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.StressAggregateRequest](../healthmodels-health-and-fitness-data-model/document.md#section2031411477477)

 | 

Model for requesting aggregation of stress sampling data.

 |

#### \[h2\]AggregateFields

type AggregateFields = healthFields.StressAggregation

List of aggregate fields supported by stress sampling data.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.StressAggregation](../healthfields-fitness-and-health-data-fields/document.md#section58707765616)

 | 

List of aggregate fields supported by stress sampling data.

 |

#### weight

Weight constant and data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

#### \[h2\]Constant

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

DATA\_TYPE

 | 

[healthStore.DataType](../../healthstore-health-and-fitness-data-services/document.md#en-us_topic_0000001768344397_section136147472298)

 | 

Weight data type.

 |

#### \[h2\]Model

type Model = healthModels.Weight

Data model for weight sampling.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.Weight](../healthmodels-health-and-fitness-data-model/document.md#section82991615171110)

 | 

Data model for weight sampling.

 |

#### \[h2\]Fields

type Fields = healthFields.Weight

List of weight sampling data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.Weight](../healthfields-fitness-and-health-data-fields/document.md#section1534182411503)

 | 

List of weight sampling data fields.

 |
