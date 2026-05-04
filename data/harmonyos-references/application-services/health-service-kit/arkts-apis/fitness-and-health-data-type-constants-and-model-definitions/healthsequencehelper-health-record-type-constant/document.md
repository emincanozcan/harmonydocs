# healthSequenceHelper (Health Record Type Constant)

This module provides data type constants and data models of health records.

**Start version**: 5.0.0(12)

#### Module Import

import { healthStore } from '@kit.HealthServiceKit';

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/U9bkDvjpQT21pwCk9BDJew/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062508Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F47D6DB6F6B5E5BADFBC970AA6E3A17D97717A84369F99200F86EE58675BE1B8)

This module is a sub-module of **healthStore** and needs to be used in **healthStore.healthSequenceHelper** mode.

#### sleepRecord

Nighttime sleep constant and data model.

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

Nighttime sleep data type.

 |

#### \[h2\]Model

type Model = healthModels.SleepRecord

Data model for nighttime sleep records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.SleepRecord](../healthmodels-health-and-fitness-data-model/document.md#section84904481925)

 | 

Data model for nighttime sleep records.

 |

#### \[h2\]Fields

type Fields = healthFields.Sleep

List of data fields about nighttime sleep records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.Sleep](../healthfields-fitness-and-health-data-fields/document.md#section11560114121214)

 | 

List of data fields about nighttime sleep records.

 |

#### \[h2\]DetailFields

type DetailFields = healthFields.SleepDetail

List of data fields about sleep details.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.SleepDetail](../healthfields-fitness-and-health-data-fields/document.md#section16105838111514)

 | 

List of data fields about sleep details.

 |

#### sleepNapRecord

Nap constant and data model.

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

Nap data type.

 |

#### \[h2\]Model

type Model = healthModels.SleepNapRecord

Data model for nap records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthModels.SleepNapRecord](../healthmodels-health-and-fitness-data-model/document.md#section1247085812019)

 | 

Data model for nap records.

 |

#### \[h2\]Fields

type Fields = healthFields.SleepNap

List of nap record data fields.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.SleepNap](../healthfields-fitness-and-health-data-fields/document.md#section149051398168)

 | 

List of nap record data fields.

 |

#### \[h2\]DetailFields

type DetailFields = healthFields.SleepDetail

List of data fields about sleep details.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthFields.SleepDetail](../healthfields-fitness-and-health-data-fields/document.md#section16105838111514)

 | 

List of data fields about sleep details.

 |
