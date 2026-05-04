# Application Freeze Event Overview

#### Overview

AppFreeze (application freeze) means that an application does not respond to user operations (for example, clicking) for a specified period of time. To address application freeze problems, the system provides the application freeze detection, maintenance and debugging log capturing, and log reporting capabilities to help you locate faults.

This topic describes the application freeze detection principles, fields, and specifications. You can subscribe to application freeze events using the ArkTS and C/C++ APIs provided by **HiAppEvent**. For details, see the following documents:

-   [Subscribing to Application Freeze Events (ArkTS)](../subscribing-to-application-freeze-events-arkts/document.md)
    
-   [Subscribing to Application Freeze Events (C/C++)](../subscribing-to-application-freeze-events-c-c/document.md)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/1CaaYxM2QY-_1GGLrYTwSg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DDB5D019F6413CDE87A9B6C9BC44E16AC75B85548351FBB46AF12698B32316D6)

Application freeze events can be subscribed to using HiAppEvent in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md) and atomic services. Since API version 22, this feature is also supported for [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md).

#### Detection Principles

For details, see [Application Freeze Detection Principles](../../../../../fault-detection/application-freeze-detection/document.md#detection-principles).

#### Event Fields

## params

The **params** attribute in the event information is described as follows.

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| foreground | boolean | Whether the application is running in the foreground. The value **true** indicates that the application is in the foreground, and the value **false** indicates the opposite. |
| bundle\_version | string | Application version. |
| bundle\_name | string | Application name. |
| process\_name | string | Process name of the application. |
| pid | number | Process ID of an application. |
| uid | number | User ID of an application. |
| uuid | string | Error ID, which is generated based on fault information and uniquely identifies crash faults of the same type. |
| exception | object | Exception information. For details, see **exception**. |
| hilog | string\[\] | Log information. For the application freeze event, a maximum of 100 lines of faulty process log information can be obtained from the hilog buffer. |
| event\_handler | string\[\] | Events not yet handled by the main thread. |
| event\_handler\_size\_3s | string | Number of tasks in the task stack at 3s during the [THREAD\_BLOCK\_6S event](../../../../../fault-detection/application-freeze-detection/document.md#thread_block_6s-application-main-thread-timeout). This parameter is available only in the application freeze event. |
| event\_handler\_size\_6s | string | Number of tasks in the task stack at 6s during the [THREAD\_BLOCK\_6S event](../../../../../fault-detection/application-freeze-detection/document.md#thread_block_6s-application-main-thread-timeout). This parameter is available only in the application freeze event. |
| peer\_binder | string\[\] | Binder call information. |
| threads | object\[\] | Full thread call stack. For details, see **thread**. |
| memory | object | Memory information. For details, see **memory**. |
| external\_log12+ | string\[\] | Path of the error log file. If the directory files exceed the threshold (for details, see **log\_over\_limit**), new log files may fail to be written. Therefore, delete the log files immediately after they are processed. |
| log\_over\_limit12+ | boolean | Whether the size of generated fault log files and existing log files exceeds the upper limit (5 MB). The value **true** indicates that the upper limit is exceeded and logs fail to be written. The value **false** indicates that the upper limit is not exceeded. |
| process\_life\_time | number | 
Lifetime of the faulty process.

**Note**: This parameter is supported since API version 22.

 |

## exception

| Name | Type | Description |
| :-- | :-- | :-- |
| name | string | Exception type. |
| message | string | Exception cause. |

## thread

| Name | Type | Description |
| :-- | :-- | :-- |
| thread\_name | string | Thread name. |
| tid | number | Thread ID. |
| frames | object\[\] | Thread call stack. For details, see **frame**. |

## frame

Native frame

| Name | Type | Description |
| :-- | :-- | :-- |
| symbol | string | Function name. If the name length exceeds 256 bytes, the name is deleted to prevent unknown issues. |
| file | string | File name. |
| buildId | string | Unique file ID. The file may not contain **buildId**. |
| pc | string | Hexadecimal byte offset of the executed instruction within the file. |
| offset | number | Byte offset of the executed instruction within the function. |

For details, see [Call stack frame](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#common-faults).

JS frame

| Name | Type | Description |
| :-- | :-- | :-- |
| file | string | File name. |
| packageName | string | Package name of the module. |
| symbol | string | Function name. |
| line | number | Code line number. |
| column | number | Code column number. |

For details, see [JS hybrid stack frame](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#common-faults).

## memory

| Name | Type | Description |
| :-- | :-- | :-- |
| rss | number | Size of the memory allocated for a process, in KB. This field corresponds to the **Process Memory(kB)** field in [AppFreeze logs](../../../../../fault-detection/application-freeze-detection/document.md#header-information). |
| vss | number | Size of the virtual memory applied by a process from the system, in KB. |
| pss | number | Size of the physical memory actually used by a process, in KB. |
| sys\_free\_mem | number | Size of free memory, in KB. This field corresponds to **Free** of the **Device Memory(kB)** field in [AppFreeze logs](../../../../../fault-detection/application-freeze-detection/document.md#header-information). |
| sys\_avail\_mem | number | Size of available memory, in KB. This field corresponds to **Available** of the **Device Memory(kB)** field in [AppFreeze logs](../../../../../fault-detection/application-freeze-detection/document.md#header-information). |
| sys\_total\_mem | number | Total memory size, in KB. This field corresponds to **Total** of the **Device Memory(kB)** field in [AppFreeze logs](../../../../../fault-detection/application-freeze-detection/document.md#header-information). |
| vm\_heap\_total\_size | number | 
Total heap memory size of the main VM, in KB.

**Note**: This parameter is supported since API version 22.

 |
| vm\_heap\_used\_size | number | 

Size of the live objects in the main VM during its lifecycle, in KB.

**Note**: This parameter is supported since API version 22.

 |

#### Customizing Parameters for Application Freeze Events

## Available APIs

| Name | Description |
| :-- | :-- |
| setEventParam(params: Record<string, ParamType>, domain: string, name?: string): Promise<void> | Sets custom parameters for application freeze events. |

## Setting Parameters

You can use this API to subscribe to the application freeze event **hiAppEvent.event.APP\_FREEZE**. For details, see [hiAppEvent.setEventParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventseteventparam12).
