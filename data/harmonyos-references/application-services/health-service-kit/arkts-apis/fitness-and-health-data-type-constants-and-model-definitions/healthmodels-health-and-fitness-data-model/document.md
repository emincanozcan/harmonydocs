# healthModels (Health and Fitness Data Model)

This module provides health and fitness data models.

**Start version**: 5.0.0(12)

#### Module Import

import { healthStore } from '@kit.HealthServiceKit';

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/hg7kGgv8Q_yy7xtvH96hGg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062508Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=22740740517CB1C9915A20C7314464B12EC8660C8162D22A3051976F2DAC4FEC)

This module is a sub-module of **healthStore** and needs to be used in **healthStore.healthModels** mode.

#### Adventures

type Adventures = healthStore.ExerciseSequence<healthFields.AdventuresSummary, healthFields.AdventuresDetail>

Data model for expedition records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.AdventuresSummary](../healthfields-fitness-and-health-data-fields/document.md#section1679513731311), [healthFields.AdventuresDetail](../healthfields-fitness-and-health-data-fields/document.md#section16124059161013)\>

 | 

Data model for expedition records.

 |

#### Basketball

type Basketball = healthStore.ExerciseSequence<healthFields.BasketballSummary, healthFields.BasketballDetail>

Data model for basketball records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.BasketballSummary](../healthfields-fitness-and-health-data-fields/document.md#section10673222193111), [healthFields.BasketballDetail](../healthfields-fitness-and-health-data-fields/document.md#section1351703362917)\>

 | 

Data model for basketball records.

 |

#### Biathlon

type Biathlon = healthStore.ExerciseSequence<healthFields.BiathlonSummary, healthFields.BiathlonDetail>

Data model for biathlon records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.BiathlonSummary](../healthfields-fitness-and-health-data-fields/document.md#section17960123155119), [healthFields.BiathlonDetail](../healthfields-fitness-and-health-data-fields/document.md#section16793944164419)\>

 | 

Data model for biathlon records.

 |

#### BloodOxygenSaturation

type BloodOxygenSaturation = healthStore.SamplePoint<healthFields.BloodOxygenSaturation>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.BloodOxygenSaturation](../healthfields-fitness-and-health-data-fields/document.md#section445762631310)\>

 | 

Data model for SpO2 sampling.

 |

#### BloodOxygenSaturationAggregateRequest

type BloodOxygenSaturationAggregateRequest = healthStore.AggregateRequest<healthFields.BloodOxygenSaturationAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.BloodOxygenSaturationAggregation](../healthfields-fitness-and-health-data-fields/document.md#section1669661225716)\>

 | 

Model for requesting aggregation of SpO2 sampling data.

 |

#### BloodOxygenSaturationAggregateResult

type BloodOxygenSaturationAggregateResult = healthStore.AggregateResult<healthFields.BloodOxygenSaturationAggregation>

Data model for SpO2 aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.BloodOxygenSaturationAggregation](../healthfields-fitness-and-health-data-fields/document.md#section1669661225716)\>

 | 

Data model for SpO2 aggregation results.

 |

#### BloodPressure

type BloodPressure = healthStore.SamplePoint<healthFields.BloodPressure>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.BloodPressure](../healthfields-fitness-and-health-data-fields/document.md#section757514113583)\>

 | 

Data model for blood pressure sampling.

 |

#### Bmx

type Bmx = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

Data model for BMX cycling records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.CyclingSummary](../healthfields-fitness-and-health-data-fields/document.md#section18131342132411), [healthFields.CyclingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1292902313238)\>

 | 

Data model for BMX cycling records.

 |

#### BodyTemperature

type BodyTemperature = healthStore.SamplePoint<healthFields.BodyTemperature>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.BodyTemperature](../healthfields-fitness-and-health-data-fields/document.md#section169357517159)\>

 | 

Data model for body temperature sampling.

 |

#### BodyTemperatureAggregateRequest

type BodyTemperatureAggregateRequest = healthStore.AggregateRequest<healthFields.BodyTemperatureAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.BodyTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section0126118114915)\>

 | 

Model for requesting aggregation of body temperature sampling data.

 |

#### BodyTemperatureAggregateResult

type BodyTemperatureAggregateResult = healthStore.AggregateResult<healthFields.BodyTemperatureAggregation>

Data model for body temperature aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.BodyTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section0126118114915)\>

 | 

Data model for body temperature aggregation results.

 |

#### BreathHoldingTest

type BreathHoldingTest = healthStore.ExerciseSequence<healthFields.BreathHoldingTestSummary, healthFields.BreathHoldingTestDetail>

Data model for apnea test records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.BreathHoldingTestSummary](../healthfields-fitness-and-health-data-fields/document.md#section12738114515162), [healthFields.BreathHoldingTestDetail](../healthfields-fitness-and-health-data-fields/document.md#section187211129175913)\>

 | 

Data model for apnea test records.

 |

#### BreathHoldingTrain

type BreathHoldingTrain = healthStore.ExerciseSequence<healthFields.BreathHoldingTrainSummary, healthFields.BreathHoldingTrainDetail>

Data model for apnea training records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.BreathHoldingTrainSummary](../healthfields-fitness-and-health-data-fields/document.md#section12107151151615), [healthFields.BreathHoldingTrainDetail](../healthfields-fitness-and-health-data-fields/document.md#section1169317427910)\>

 | 

Data model for apnea training records.

 |

#### Cycling

type Cycling = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

Data model for outdoor cycling records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.CyclingSummary](../healthfields-fitness-and-health-data-fields/document.md#section18131342132411), [healthFields.CyclingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1292902313238)\>

 | 

Data model for outdoor cycling records.

 |

#### DailyActivities

type DailyActivities = healthStore.SamplePoint<healthFields.DailyActivities>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.DailyActivities](../healthfields-fitness-and-health-data-fields/document.md#en-us_topic_0000001768344397_section19505904120)\>

 | 

Data model for daily activity sampling.

 |

#### DailyActivitiesAggregateRequest

type DailyActivitiesAggregateRequest = healthStore.AggregateRequest<healthFields.DailyActivitiesAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.DailyActivitiesAggregation](../healthfields-fitness-and-health-data-fields/document.md#section21520371218)\>

 | 

Model for requesting aggregation of daily activity sampling data.

 |

#### DailyActivitiesAggregateResult

type DailyActivitiesAggregateResult = healthStore.AggregateResult<healthFields.DailyActivitiesAggregation>

Data model for daily activity aggregation results.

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

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.DailyActivitiesAggregation](../healthfields-fitness-and-health-data-fields/document.md#section21520371218)\>

 | 

Data model for daily activity aggregation results.

 |

#### Diving

type Diving = healthStore.ExerciseSequence<healthFields.DivingSummary, healthFields.DivingDetail>

Data model for freedive records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.DivingSummary](../healthfields-fitness-and-health-data-fields/document.md#section9861815141011), [healthFields.DivingDetail](../healthfields-fitness-and-health-data-fields/document.md#section3831317111117)\>

 | 

Data model for freedive records.

 |

#### Elliptical

type Elliptical = healthStore.ExerciseSequence<healthFields.EllipticalSummary, healthFields.EllipticalDetail>

Data model for elliptical workout records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.EllipticalSummary](../healthfields-fitness-and-health-data-fields/document.md#section161641514131415), [healthFields.EllipticalDetail](../healthfields-fitness-and-health-data-fields/document.md#section593118391380)\>

 | 

Data model for elliptical workout records.

 |

#### Emotion

type Emotion = healthStore.SamplePoint<healthFields.Emotion>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.Emotion](../healthfields-fitness-and-health-data-fields/document.md#section19971754101817)\>

 | 

Data model for emotion sampling.

 |

#### GolfCourseModel

type GolfCourseModel = healthStore.ExerciseSequence<healthFields.GolfCourseModelSummary, healthFields.GolfCourseModelDetail>

Data model for golf (Course mode) records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.GolfCourseModelSummary](../healthfields-fitness-and-health-data-fields/document.md#section639182623118), [healthFields.GolfCourseModelDetail](../healthfields-fitness-and-health-data-fields/document.md#section2652134511912)\>

 | 

Data model for golf (Course mode) records.

 |

#### GolfPractice

type GolfPractice = healthStore.ExerciseSequence<healthFields.GolfPracticeSummary, healthFields.GolfPracticeDetail>

Data model for golf (Driving range mode) records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.GolfPracticeSummary](../healthfields-fitness-and-health-data-fields/document.md#section10209195013439), [healthFields.GolfPracticeDetail](../healthfields-fitness-and-health-data-fields/document.md#section16417153619382)\>

 | 

Data model for golf (Driving range mode) records.

 |

#### HeartRate

type HeartRate = healthStore.SamplePoint<healthFields.HeartRate>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.HeartRate](../healthfields-fitness-and-health-data-fields/document.md#section370919372088)\>

 | 

Data model for dynamic heart rate sampling.

 |

#### HeartRateAggregateRequest

type HeartRateAggregateRequest = healthStore.AggregateRequest<healthFields.HeartRateAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.HeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section16703114311507)\>

 | 

Model for requesting aggregation of dynamic heart rate sampling data.

 |

#### HeartRateAggregateResult

type HeartRateAggregateResult = healthStore.AggregateResult<healthFields.HeartRateAggregation>

Data model for dynamic heart rate aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.HeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section16703114311507)\>

 | 

Data model for dynamic heart rate aggregation results.

 |

#### HeartRateVariability

type HeartRateVariability = healthStore.SamplePoint<healthFields.HeartRateVariability>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.HeartRateVariability](../healthfields-fitness-and-health-data-fields/document.md#section19727135714284)\>

 | 

Data model for heart rate variability sampling.

 |

#### Height

type Height = healthStore.SamplePoint<healthFields.Height>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.Height](../healthfields-fitness-and-health-data-fields/document.md#section8653722114617)\>

 | 

Data model for height sampling.

 |

#### Hiking

type Hiking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

Data model for hiking records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.WalkingSummary](../healthfields-fitness-and-health-data-fields/document.md#section1532671232411), [healthFields.WalkingDetail](../healthfields-fitness-and-health-data-fields/document.md#section57131952192319)\>

 | 

Data model for hiking records.

 |

#### IndoorCycling

type IndoorCycling = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

Data model for indoor cycling records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.CyclingSummary](../healthfields-fitness-and-health-data-fields/document.md#section18131342132411), [healthFields.CyclingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1292902313238)\>

 | 

Data model for indoor cycling records.

 |

#### IndoorRunning

type IndoorRunning = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

Data model for indoor running records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.RunningSummary](../healthfields-fitness-and-health-data-fields/document.md#section13878173115011), [healthFields.RunningDetail](../healthfields-fitness-and-health-data-fields/document.md#section8876931155019)\>

 | 

Data model for indoor running records.

 |

#### IndoorWalking

type IndoorWalking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

Data model for indoor walking records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.WalkingSummary](../healthfields-fitness-and-health-data-fields/document.md#section1532671232411), [healthFields.WalkingDetail](../healthfields-fitness-and-health-data-fields/document.md#section57131952192319)\>

 | 

Data model for indoor walking records.

 |

#### JumpingRope

type JumpingRope = healthStore.ExerciseSequence<healthFields.JumpingRopeSummary, healthFields.JumpingRopeDetail>

Data model for rope jumping records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.JumpingRopeSummary](../healthfields-fitness-and-health-data-fields/document.md#section1247995013914), [healthFields.JumpingRopeDetail](../healthfields-fitness-and-health-data-fields/document.md#section54772508914)\>

 | 

Data model for rope jumping records.

 |

#### MountainHike

type MountainHike = healthStore.ExerciseSequence<healthFields.MountainHikeSummary, healthFields.MountainHikeDetail>

Data model for mountain hike records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.MountainHikeSummary](../healthfields-fitness-and-health-data-fields/document.md#section173151241607), [healthFields.MountainHikeDetail](../healthfields-fitness-and-health-data-fields/document.md#section74201810185820)\>

 | 

Data model for mountain hike records.

 |

#### OpenWaterSwim

type OpenWaterSwim = healthStore.ExerciseSequence<healthFields.OpenWaterSwimSummary, healthFields.OpenWaterSwimDetail>

Data model for open water swimming records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.OpenWaterSwimSummary](../healthfields-fitness-and-health-data-fields/document.md#section6757113111619), [healthFields.OpenWaterSwimDetail](../healthfields-fitness-and-health-data-fields/document.md#section1658118501949)\>

 | 

Data model for open water swimming records.

 |

#### PoolSwim

type PoolSwim = healthStore.ExerciseSequence<healthFields.PoolSwimSummary, healthFields.PoolSwimDetail>

Data model for pool swimming records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.PoolSwimSummary](../healthfields-fitness-and-health-data-fields/document.md#section542225431315), [healthFields.PoolSwimDetail](../healthfields-fitness-and-health-data-fields/document.md#section11261159108)\>

 | 

Data model for pool swimming records.

 |

#### RestingHeartRate

type RestingHeartRate = healthStore.SamplePoint<healthFields.RestingHeartRate>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.RestingHeartRate](../healthfields-fitness-and-health-data-fields/document.md#section126714462018)\>

 | 

Data model for resting heart rate sampling.

 |

#### RestingHeartRateAggregateRequest

type RestingHeartRateAggregateRequest = healthStore.AggregateRequest<healthFields.RestingHeartRateAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.RestingHeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section11821829192414)\>

 | 

Model for requesting aggregation of resting heart rate sampling data.

 |

#### RestingHeartRateAggregateResult

type RestingHeartRateAggregateResult = healthStore.AggregateResult<healthFields.RestingHeartRateAggregation>

Data model for resting heart rate aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.RestingHeartRateAggregation](../healthfields-fitness-and-health-data-fields/document.md#section11821829192414)\>

 | 

Data model for resting heart rate aggregation results.

 |

#### Rower

type Rower = healthStore.ExerciseSequence<healthFields.RowerSummary, healthFields.RowerDetail>

Data model for rower workout records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.RowerSummary](../healthfields-fitness-and-health-data-fields/document.md#section1604202162518), [healthFields.RowerDetail](../healthfields-fitness-and-health-data-fields/document.md#section958022142216)\>

 | 

Data model for rower workout records.

 |

#### Rowing

type Rowing = healthStore.ExerciseSequence<healthFields.RowingSummary, healthFields.RowingDetail>

Data model for rowing records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.RowingSummary](../healthfields-fitness-and-health-data-fields/document.md#section653019515312), [healthFields.RowingDetail](../healthfields-fitness-and-health-data-fields/document.md#section4348954172819)\>

 | 

Data model for rowing records.

 |

#### Running

type Running = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

Data model for outdoor running records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.RunningSummary](../healthfields-fitness-and-health-data-fields/document.md#section13878173115011), [healthFields.RunningDetail](../healthfields-fitness-and-health-data-fields/document.md#section8876931155019)\>

 | 

Data model for outdoor running records.

 |

#### ScubaDiving

type ScubaDiving = healthStore.ExerciseSequence<healthFields.ScubaDivingSummary, healthFields.ScubaDivingDetail>

Data model for scuba diving records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.ScubaDivingSummary](../healthfields-fitness-and-health-data-fields/document.md#section318411033320), [healthFields.ScubaDivingDetail](../healthfields-fitness-and-health-data-fields/document.md#section989110199238)\>

 | 

Data model for scuba diving records.

 |

#### Skiing

type Skiing = healthStore.ExerciseSequence<healthFields.SkiingSummary, healthFields.SkiingDetail>

Data model for skiing records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.SkiingSummary](../healthfields-fitness-and-health-data-fields/document.md#section37524095920), [healthFields.SkiingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1119141665514)\>

 | 

Data model for skiing records.

 |

#### SkinTemperature

type SkinTemperature = healthStore.SamplePoint<healthFields.SkinTemperature>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.SkinTemperature](../healthfields-fitness-and-health-data-fields/document.md#section1987717196217)\>

 | 

Data model for skin temperature sampling.

 |

#### SkinTemperatureAggregateRequest

type SkinTemperatureAggregateRequest = healthStore.AggregateRequest<healthFields.SkinTemperatureAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.SkinTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section140143554319)\>

 | 

Model for requesting aggregation of skin temperature sampling data.

 |

#### SkinTemperatureAggregateResult

type SkinTemperatureAggregateResult = healthStore.AggregateResult<healthFields.SkinTemperatureAggregation>

Data model for skin temperature aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.SkinTemperatureAggregation](../healthfields-fitness-and-health-data-fields/document.md#section140143554319)\>

 | 

Data model for skin temperature aggregation results.

 |

#### Sled

type Sled = healthStore.ExerciseSequence<healthFields.SledSummary, healthFields.SledDetail>

Data model for sledding records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.SledSummary](../healthfields-fitness-and-health-data-fields/document.md#section1652592714511), [healthFields.SledDetail](../healthfields-fitness-and-health-data-fields/document.md#section14520143010413)\>

 | 

Data model for sledding records.

 |

#### SleepNapRecord

type SleepNapRecord = healthStore.HealthSequence<healthFields.SleepNap, healthFields.SleepDetail>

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

[healthStore.HealthSequence](../../healthstore-health-and-fitness-data-services/document.md#section1038711561532)<[healthFields.SleepNap](../healthfields-fitness-and-health-data-fields/document.md#section149051398168), [healthFields.SleepDetail](../healthfields-fitness-and-health-data-fields/document.md#section16105838111514)\>

 | 

Data model for nap records.

 |

#### SleepRecord

type SleepRecord = healthStore.HealthSequence<healthFields.Sleep, healthFields.SleepDetail>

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

[healthStore.HealthSequence](../../healthstore-health-and-fitness-data-services/document.md#section1038711561532)<[healthFields.Sleep](../healthfields-fitness-and-health-data-fields/document.md#section11560114121214), [healthFields.SleepDetail](../healthfields-fitness-and-health-data-fields/document.md#section16105838111514)\>

 | 

Data model for nighttime sleep records.

 |

#### Snowboarding

type Snowboarding = healthStore.ExerciseSequence<healthFields.SnowboardingSummary, healthFields.SnowboardingDetail>

Data model for snowboarding records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.SnowboardingSummary](../healthfields-fitness-and-health-data-fields/document.md#section41271158985), [healthFields.SnowboardingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1593115514711)\>

 | 

Data model for snowboarding records.

 |

#### Spinning

type Spinning = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

Data model for spinning records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.CyclingSummary](../healthfields-fitness-and-health-data-fields/document.md#section18131342132411), [healthFields.CyclingDetail](../healthfields-fitness-and-health-data-fields/document.md#section1292902313238)\>

 | 

Data model for spinning records.

 |

#### Sports

type Sports = healthStore.ExerciseSequence<healthFields.SportsSummary, healthFields.SportsDetail>

General exercise record data model.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.SportsSummary](../healthfields-fitness-and-health-data-fields/document.md#section15586141212712), [healthFields.SportsDetail](../healthfields-fitness-and-health-data-fields/document.md#section758116127273)\>

 | 

General exercise record data model.

 |

#### Stress

type Stress = healthStore.SamplePoint<healthFields.Stress>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.Stress](../healthfields-fitness-and-health-data-fields/document.md#section1199164115227)\>

 | 

Data model for stress sampling.

 |

#### StressAggregateRequest

type StressAggregateRequest = healthStore.AggregateRequest<healthFields.StressAggregation>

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

[healthStore.AggregateRequest](../../healthstore-health-and-fitness-data-services/document.md#section599483722019)<[healthFields.StressAggregation](../healthfields-fitness-and-health-data-fields/document.md#section58707765616)\>

 | 

Model for requesting aggregation of stress sampling data.

 |

#### StressAggregateResult

type StressAggregateResult = healthStore.AggregateResult<healthFields.StressAggregation>

Data model for stress aggregation results.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.AggregateResult](../../healthstore-health-and-fitness-data-services/document.md#section19656142151412)<[healthFields.StressAggregation](../healthfields-fitness-and-health-data-fields/document.md#section58707765616)\>

 | 

Data model for stress aggregation results.

 |

#### TrailRunning

type TrailRunning = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

Data model for trail running records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.RunningSummary](../healthfields-fitness-and-health-data-fields/document.md#section13878173115011), [healthFields.RunningDetail](../healthfields-fitness-and-health-data-fields/document.md#section8876931155019)\>

 | 

Data model for trail running records.

 |

#### Walking

type Walking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

Data model for outdoor walking records.

**System capability**: SystemCapability.Health.HealthStore

**Start version**: 5.0.0(12)

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

[healthStore.ExerciseSequence](../../healthstore-health-and-fitness-data-services/document.md#section17704373316)<[healthFields.WalkingSummary](../healthfields-fitness-and-health-data-fields/document.md#section1532671232411), [healthFields.WalkingDetail](../healthfields-fitness-and-health-data-fields/document.md#section57131952192319)\>

 | 

Data model for outdoor walking records.

 |

#### Weight

type Weight = healthStore.SamplePoint<healthFields.Weight>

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

[healthStore.SamplePoint](../../healthstore-health-and-fitness-data-services/document.md#section341712418323)<[healthFields.Weight](../healthfields-fitness-and-health-data-fields/document.md#section1534182411503)\>

 | 

Data model for weight sampling.

 |
