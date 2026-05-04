# Crash Event Overview

#### Overview

A crash is an unexpected exit of an application process. Specifically, crash events occur in the following scenarios:

1.  **NativeCrash** events are generated when the native code does not process [crash signals](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#crash-signals).
    
2.  **JsError** events are generated when ArkTS/JS code does not process exceptions.
    

This topic describes the crash event detection principles, field meanings, and specifications. For details about how to use the ArkTs and C/C++ APIs provided by HiAppEvent to subscribe to system crash events, see the following documents: Currently, ArkTS and C/C++ APIs are provided. You can select the APIs as required.

-   [Subscribing to Crash Events (ArkTS)](../subscribing-to-crash-events-arkts/document.md)
    
-   [Subscribing to Crash Events (C/C++)](../subscribing-to-crash-events-c-c/document.md)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/jsQ29DdZSCS8J4SgFpgbzg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F3F7F13FD80648053CAB23836CA1420207AACEE6E89D924C5B1E2FAC650FDD08)

Crash events can be subscribed to using HiAppEvent in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md) and atomic services. Since API version 22, HiAppEvent can be used to subscribe to crash events in [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md)

#### Detection Principles

## NativeCrash

Based on the POSIX signal mechanism, the process crash detection capability of the system is implemented as follows: When a process crashes, it receives a crash signal, enters the system signal registration handling process, collects crash information, generates an event, and reports the event to the crash event subscriber of the application process.

The system detects a process crash as follows:

1.  After a process crashes, it receives a crash signal from the kernel, which is processed by the signal processing module registered by the process during startup.
    
2.  After receiving the crash signal, the process saves the current process context and forks a child process to execute the ProcessDump command to capture crash information.
    
3.  After collecting crash information, the ProcessDump process reports it to the HiView process. The HiView process stores the event information in the [application sandbox](../../../../../../../../application-framework/core-file-kit/application-files/application-sandbox/document.md).
    
4.  The crash event watcher registered by HiAppEvent listens for the file changes in the application sandbox directory and delivers the event callback to the application process.
    

## JsError

In ArkTS, the JsError crash detection detects global exceptions, collects the error object types (such as **Error**, **TypeError**, and **ReferenceError**), and reports them to the HiView process. The HiView process stores the event information in the [application sandbox](../../../../../../../../application-framework/core-file-kit/application-files/application-sandbox/document.md). The crash event watcher registered by HiAppEvent listens for the file changes in the application sandbox directory and delivers the event callback to the application process, helping you quickly locate and rectify faults.

#### Customizing Crash Log Specifications

Since API version 20, crash log specifications can be customized.

The system provides the common NativeCrash log generation feature and allows you to set crash log parameters to meet your requirements.

## **Available APIs**

| Name | Description |
| :-- | :-- |
| setEventConfig(name: string, config: Record<string, ParamType>): Promise<void> | Sets crash log parameters. The **name** parameter must be set to the crash event name constant **hiappevent.event.APP\_CRASH**. This API supports only **NativeCrash**. |

## **Parameters**

You can set the crash log printing specifications in **Record <string, ParamType>** by using the API provided by HiAppEvent. The specific parameter descriptions are as follows.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| extend\_pc\_lr\_printing | boolean | No | 
The value **true** means to print the memory values of the 248 bytes before and 256 bytes after the PC and LR in the 64-bit system, or print the memory values of the 124 bytes before and 128 bytes after the PC and LR in the 32-bit system.

The value **false** means to print the memory values of the 16 bytes before and 232 bytes after the PC and LR in the 64-bit system, or print the memory values of the 8 bytes before and 116 bytes after the PC and LR in the 32-bit system.

Default value: **false**.

 |
| log\_file\_cutoff\_sz\_bytes | number | No | 

The value ranges from 0 to 5242880, in bytes.

The crash log is truncated to the specified size when this parameter is set.

Otherwise, the default value **0** is used, which means no truncation.

 |
| simplify\_vma\_printing | boolean | No | 

The value **true** means to print only the Virtual Memory Area (VMA) mapping information of the addresses in the crash log, that is, **Maps** in the crash log, to reduce the log size.

The value **false** means to print all VMA mapping information.

Default value: **false**.

 |

The following is an example of parameter settings:

let configParams: Record<string, hiAppEvent.ParamType> = {
    "extend\_pc\_lr\_printing": true, // Enable the functionality of printing the memory values near the PC and LR.
    "log\_file\_cutoff\_sz\_bytes": 102400, // Truncate the crash log to 100 KB.
    "simplify\_vma\_printing": true // Enable simplified printing of maps.
};

For example, on the 32-bit system, subscribe to crash events and set log configuration parameters by referring to [Subscribing to Crash Events (ArkTS)](../subscribing-to-crash-events-arkts/document.md#how-to-develop) and obtain the **NativeCrash** log content through the [external\_log](#params) field. The following enabled configuration parameters are printed in the log:

...
Build info:HarmonyOS 6.0.0.33
Enabled app log configs:    <- List of enabled configuration parameters. Only the configuration parameters that are not set to the default values are printed.
Extend pc lr printing:true  <- Set extend\_pc\_lr\_printing to true.
Log cut off size:102400B    <- Truncate the crash log to 100 KB.
Simplify maps printing:true <- Set simplify vma\_printing to true.
Timestamp:2025-05-17 19:17:07.000
...

For details about the crash log, see [Application Crash Log Configured by HiAppEvent](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#application-crash-log-configured-by-hiappevent).

#### Fields

## params

**params** is the event parameter object in [AppEventInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#appeventinfo), which consists of a parameter name and a parameter value.

The fields contained in **params** of a system event are defined by the event.

The following table lists the common information predefined in the crash event.

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| crash\_type | string | Crash type, which can be **NativeCrash** (native exception) or **JsError** (JS exception). For details about the detection method, see [C++ Crash (Process Crash) Detection](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md) and [JS Crash (Process Crash) Detection](../../../../../fault-detection/crash-detection/js-crash-process-crash-detection/document.md). |
| foreground | boolean | Whether the application is running in the foreground. The value **true** indicates that the application is in the foreground, and the value **false** indicates the opposite. |
| bundle\_version | string | Application version. |
| bundle\_name | string | Application name. |
| pid | number | Process ID of an application. |
| uid | number | User ID of an application. |
| uuid | string | Error ID, which is generated based on fault information and uniquely identifies crash faults of the same type. |
| exception | object | Exception information in brief. For details, see [exception](#exception). For details about all fault information, see the **external\_log** file. |
| hilog | string\[\] | Log information, which displays a maximum of 100 lines of HiLog logs. For more logs, see the fault log file. |
| process\_life\_time | number | 
Lifetime of the faulty process, in seconds.

Note: This field is supported since API version 22.

 |
| memory | object | 

Memory information. For details, see [memory](#memory).

Note: This field is supported since API version 22.

 |
| threads | object\[\] | Full thread call stack. For details, see [thread](#thread). This field applies only to **NativeCrash** events. |
| external\_log | string\[\] | [Application sandbox path](../../../../../../../../application-framework/core-file-kit/application-files/application-sandbox/document.md) of the fault log file. You can read the fault log file through the path. To avoid failed writing of new log files due to insufficient directory space, delete the log files after they are processed. For details about the threshold, see the **log\_over\_limit** field. |
| log\_over\_limit | boolean | Whether the total size of the generated and existing fault log files exceeds the upper limit 5 MB. The value **true** indicates that the upper limit is exceeded and logs fail to be written. The value **false** indicates that the upper limit is not exceeded. |
| process\_name | string | 

Name of the faulty process.

Note: This field is supported since API version 21.

 |

## exception

**exception** of **JsError**

| Name | Type | Description |
| :-- | :-- | :-- |
| name | string | Exception type. |
| message | string | Exception cause. |
| stack | string | Exception call stack. |
| thread\_name | string | 
Thread name.

Note: This field is supported since API version 21.

 |

**exception** of **NativeCrash**

| Name | Type | Description |
| :-- | :-- | :-- |
| message | string | Exception cause. |
| signal | object | Signal information. For details, see [signal](#signal). |
| thread\_name | string | Thread name. |
| tid | number | Thread ID. |
| frames | object\[\] | Thread call stack. For details, see [frame](#frame). |

## signal

For details, see [C++ Crash (Process Crash) Detection Implementation Principles](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#implementation-principles).

| Name | Type | Description |
| :-- | :-- | :-- |
| signo | number | Signal value. |
| code | number | Level-2 signal category. |
| address | string | Address where an access error occurs. |

## thread

| Name | Type | Description |
| :-- | :-- | :-- |
| thread\_name | string | Thread name. |
| tid | number | Thread ID. |
| frames | object\[\] | Thread call stack. For details, see [frame](#frame). |

## frame

Native **frame**

| Name | Type | Description |
| :-- | :-- | :-- |
| file | string | File name. |
| symbol | string | 
Function name. The symbol may be empty due to the following reasons:

1\. The function name is not saved in the binary file.

2\. The function name is deleted because it contains more than 256 bytes.

 |
| buildId | string | Unique file ID. The file may not contain **buildId**. |
| pc | string | Hexadecimal byte offset of the executed instruction within the file. |
| offset | number | Byte offset of the executed instruction within the function. |

For details, see [Call stack frame](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#common-faults).

Js **frame**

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
| rss | number | Size of the memory allocated for a process, in KB. This field corresponds to the **Process Memory** field in [C++ crash logs](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#log-specifications) or [JS crash logs](../../../../../fault-detection/crash-detection/js-crash-process-crash-detection/document.md#log-specifications) |
| sys\_free\_mem | number | Size of free memory, in KB. This field corresponds to **Free** of the **Device Memory** field in [C++ crash logs](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#log-specifications) or [JS crash logs](../../../../../fault-detection/crash-detection/js-crash-process-crash-detection/document.md#log-specifications). |
| sys\_avail\_mem | number | Size of available memory, in KB. This field corresponds to **Available** of the **Device Memory** field in [C++ crash logs](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#log-specifications) or [JS crash logs](../../../../../fault-detection/crash-detection/js-crash-process-crash-detection/document.md#log-specifications). |
| sys\_total\_mem | number | Total memory size, in KB. This field corresponds to **Total** of the **Device Memory** field in [C++ crash logs](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#log-specifications) or [JS crash logs](../../../../../fault-detection/crash-detection/js-crash-process-crash-detection/document.md#log-specifications). |

#### Customizing Crash Event Parameters

Currently, the crash event reports common system crash information, which may not meet your specific requirements. Therefore, the **setEventParam** method is provided to customize event reporting information.

## APIs

| Name | Description |
| :-- | :-- |
| setEventParam(params: Record<string, ParamType>, domain: string, name?: string): Promise<void> | Sets custom event parameters. |
