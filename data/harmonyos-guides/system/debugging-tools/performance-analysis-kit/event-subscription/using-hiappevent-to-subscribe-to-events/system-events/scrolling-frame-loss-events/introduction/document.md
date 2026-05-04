# Introduction

#### Overview

Scrolling frame loss events occur when frames are lost during list scrolling for a period of time. In this case, HiAppEvent logs are generated for you to analyze.

For details about how to use the HiAppEvent APIs for subscribing to time-consuming launch events, see:

-   [Event Subscription (ArkTS)](../event-subscription-arkts/document.md)

#### Event Detection Principles

For details, see [Scrolling Event Detection](../../../../../performance-detection/document.md).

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

ability\_name

 | 

string

 | 

Name of an application UI.

 |
| 

begin\_time

 | 

number

 | 

Scrolling start time, in milliseconds.

 |
| 

duration

 | 

number

 | 

Scrolling duration, in milliseconds.

 |
| 

total\_app\_frames

 | 

number

 | 

Total number of frames drawn by an application thread.

 |
| 

total\_app\_missed\_frames

 | 

number

 | 

Total number of lost frames in an application thread.

 |
| 

max\_app\_frametime

 | 

number

 | 

Maximum duration of a single frame in an application thread, in milliseconds.

 |
| 

max\_app\_seq\_frames

 | 

number

 | 

Maximum consecutive frame loss of an application thread.

 |
| 

total\_render\_frames

 | 

number

 | 

Total number of frames drawn by a graphics thread.

 |
| 

total\_render\_missed\_frames

 | 

number

 | 

Total number of frames lost by a graphics thread.

 |
| 

max\_render\_frametime

 | 

number

 | 

Maximum duration of a single frame in a graphics thread, in milliseconds.

 |
| 

max\_render\_seq\_frames

 | 

number

 | 

Maximum consecutive frame loss of a graphics thread.

 |
| 

external\_log

 | 

string\[\]

 | 

File path of the call stack of the application main thread. The collection is performed once a day within the lifecycle of the application. (The number of collections is reset when the application is restarted.) Detection collection is not triggered within the first 10 seconds after the application is started. To write new log files into the directory successfully, delete the log files after they are processed to prevent the directory space usage from exceeding the limit (for details, see **log\_over\_limit**).

 |
| 

log\_over\_limit

 | 

boolean

 | 

Whether the size of generated log files and existing log files exceeds the upper limit (10 MB). The value **true** indicates that the upper limit is exceeded and logs fail to be written, and **false** indicates the opposite.

 |
