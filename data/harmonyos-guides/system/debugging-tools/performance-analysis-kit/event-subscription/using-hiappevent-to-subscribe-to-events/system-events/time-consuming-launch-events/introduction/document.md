# Introduction

#### Overview

Time-consuming launch events occur when an application launches slower than expected after it is tapped. The system collects the time consumed by related processes and generates HiAppEvent events for you to analyze.

For details about how to use the HiAppEvent APIs for subscribing to time-consuming launch events, see:

-   [Event Subscription (ArkTS)](../event-subscription-arkts/document.md)

#### Event Detection Principles

For details, see [Time-Consuming Launch Event Detection](../../../../../performance-detection/document.md).

#### Optimization Guide

For details, see [Reducing Application Cold Start Latency](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-application-cold-start-optimization).

#### params

| 
**Name**

 | 

**Type**

 | 

**Description**

 |
| :-- | :-- | :-- |
| 

time

 | 

number

 | 

Event timestamp, in milliseconds.

 |
| 

bundle\_version

 | 

string

 | 

Bundle version.

 |
| 

bundle\_name

 | 

string

 | 

Bundle name.

 |
| 

process\_name

 | 

string

 | 

Process name.

 |
| 

start\_type

 | 

number

 | 

Start type. **0**: cold start; **1**: hot start.

 |
| 

icon\_input\_time

 | 

number

 | 

Touch-to-release duration on a home-screen icon, in milliseconds.

 |
| 

animation\_finish\_time

 | 

number

 | 

Time required for completing an animation, in milliseconds.

 |
| 

extend\_time

 | 

number

 | 

Time from when the finger leaves the screen to when the [reportDrawnCompleted](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiextensioncontext#reportdrawncompleted12) API is called, in milliseconds.

 |
