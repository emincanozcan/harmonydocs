# Task Execution Timeout Event Overview

#### Overview

Task execution timeout indicates that the execution duration of the monitored service code logic exceeds the expected duration. To better locate and analyze problems, use the [Task Execution Timeout Detection](../../../../../fault-detection/task-timeout-detection/document.md#task-execution-timeout-detection) mechanism and analyze task execution timeout based on the [log specifications](../../../../../fault-detection/task-timeout-detection/document.md#log-specifications).

This topic describes the task execution timeout detection principles, fields, and specifications. You can subscribe to task execution timeout events using the ArkTS and C/C++ APIs provided by **HiAppEvent**. For details, see the following documents:

-   [Subscribing to Task Execution Timeout Events (ArkTS)](../subscribing-to-task-execution-timeout-events-arkts/document.md)
    
-   [Subscribing to Task Execution Timeout Events (C/C++)](../subscribing-to-task-execution-timeout-events-c-c/document.md)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/r2k9-efuQ4m2TYMTFMpZpg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0E540FAF5E9527A1E2B06C8C692204AE327DCCC886A111013F029EA49F97DCC2)

Task execution timeout events can be subscribed to via **HiAppEvent** in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md), but not in atomic services. Since API version 22, task execution timeout events can be subscribed to using **HiAppEvent** in [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md).

#### Detection Principles

For details, see [Task Execution Timeout Detection Principles](../../../../../fault-detection/task-timeout-detection/document.md#task-execution-timeout-detection).

#### Event Fields

## params

The **params** parameter in the event information is described as follows:

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| foreground | boolean | Whether the application is running in the foreground. The value **true** indicates that the application is in the foreground, and the value **false** indicates the opposite. |
| bundle\_version | string | Application version. |
| process\_name | string | Process name of the application. |
| pid | number | Process ID of an application. |
| uid | number | User ID of an application. |
| uuid | string | Error ID, which is generated based on fault information and uniquely identifies crash faults of the same type. |
| exception | object | Exception information. For details, see **exception**. |
| hilog | string\[\] | Log information. |
| peer\_binder | string\[\] | Binder call, binder call chain, and related stack capture information. |
| memory | object | Memory information. For details, see **memory**. |
| external\_log | string\[\] | Path of the error log file. If the directory files exceed the threshold (for details, see **log\_over\_limit**), new log files may fail to be written. Therefore, delete the log files immediately after they are processed. |
| log\_over\_limit | boolean | Whether the size of generated fault log files and existing log files exceeds the upper limit (5 MB). The value **true** indicates that the upper limit is exceeded and logs fail to be written. The value **false** indicates that the upper limit is not exceeded. |

## exception

| Name | Type | Description |
| :-- | :-- | :-- |
| name | string | Exception type. |
| message | string | Exception cause. |

## memory

| Name | Type | Description |
| :-- | :-- | :-- |
| rss | number | Size of the memory allocated for a process, in KB. |
| vss | number | Size of the virtual memory applied by a process from the system, in KB. |
| pss | number | Size of the physical memory actually used by a process, in KB. |
| sys\_free\_mem | number | Size of free memory, in KB. |
| sys\_avail\_mem | number | Size of available memory, in KB. |
| sys\_total\_mem | number | Total memory size, in KB. |
