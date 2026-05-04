# Introduction

High CPU load events occur when the CPU usage of the application-related processes exceeds the system threshold, resulting in overheating.

For details about how to use the HiAppEvent APIs to subscribe to high CPU load events, see the following topic. Currently, only the ArkTS APIs are provided.

-   [Event Subscription (ArkTS)](../event-subscription-arkts/document.md)

#### Event Detection Principles

For details, see [Power Consumption Detection](../../../../../power-consumption-detection/document.md).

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

foreground

 | 

boolean

 | 

Whether the application is in the foreground. The value **true** indicates that the application is in the foreground, and **false** indicates the opposite.

 |
| 

usage

 | 

number

 | 

Average usage of a single-core CPU, in percentage. The value ranges from 0 to 100.

 |
| 

begin\_time

 | 

number

 | 

Collection start time, in milliseconds.

 |
| 

end\_time

 | 

number

 | 

Collection end time, in milliseconds.

 |
| 

fault\_type

 | 

number

 | 

Fault types, including:

-   **1**: High foreground CPU load
-   **2**: High background CPU load
-   **3**: High thread load

 |
| 

external\_log

 | 

string\[\]

 | 

Path of the fault log file. The log file name is in the format of **CPU\_USAGE\_HIGH\_ time\_number.log.**. For details, see [Log Specifications](../../../../../power-consumption-detection/document.md). To write new log files into the directory successfully, delete the log files after they are processed to prevent the directory space usage from exceeding the threshold.

 |
| 

log\_over\_limit

 | 

boolean

 | 

Whether the size of generated log files and existing log files exceeds the upper limit (5 MB). The value **true** indicates that the upper limit is exceeded and logs fail to be written, and **false** indicates the opposite.

 |
| 

threads

 | 

object\[\]

 | 

Call stack of the top 5 threads. For details, see **threads**.

 |

## threads

| 
Name

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

name

 | 

string

 | 

Thread name.

 |
| 

tid

 | 

number

 | 

Thread ID.

 |
| 

usage

 | 

number

 | 

High CPU load events in the foreground and background: average load of multiple cores. To calculate the load of a single core, multiply the load by the number of cores.

High thread load events: average load of a single core.

 |

**threads** indicates the top 5 threads in the last 10 seconds before the warning event is reported. If the CPU load of the process decreases at the time when the event is reported, the top threads and logs may be inaccurate.
