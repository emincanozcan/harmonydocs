# Resource Leak Event Overview

#### Overview

Resource leaks occur when resources, such as handles, threads, or memory, are not properly released during application running. As a result, the resources are occupied for a long time and cannot be used by other applications. If a certain type of resource is exhausted, the system may crash or restart.

This topic describes the fields of the resource leak event. For details about how to use the ArkTs and C/C++ APIs provided by HiAppEvent to subscribe to system resource leak events, see the following documents:

-   -   [Subscribing to Resource Leak Events (ArkTS)](../subscribing-to-resource-leak-events-arkts/document.md)
-   -   [Subscribing to Resource Leak Events (C/C++)](../subscribing-to-resource-leak-events-c-c/document.md)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/E5KQDLLGRT6Z2NUfGxWphA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9DA2044615CADFB9E92F2394D913DC584374CEEEE1BC63951B5F772B4AB63FE8)

Resource leak events can be subscribed to using HiAppEvent in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md) and atomic services. Since API version 22, resource leak events can be subscribed to using HiAppEvent in [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md).

#### Detection Principles

For details about the detection principles, see [Resource Leak Detection](../../../../../fault-detection/resource-leak-detection/document.md).

#### Customizing Specifications

## Available APIs

| Name | Description |
| :-- | :-- |
| setEventConfig(name: string, config: Record<string, ParamType>): Promise<void> | 
Sets the specifications of the resource leak log. **name** must be the resource leak event name constant **hiappevent.event.RESOURCE\_OVERLIMIT**. Only JS memory leak is supported.

Note: This API is supported since API version 20.

 |

## Parameters

You can use the HiAppEvent APIs to set the log and callback event specifications of **RESOURCE\_OVERLIMIT** in **Record<string, ParamType>**. The specific parameter descriptions are as follows.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| js\_heap\_logtype | string | No | 
**event**: No heap snapshot is transferred when an OOM error occurs.

**event\_rawheap**: The system generates and transfers a heap snapshot when an OOM error occurs.

Note: Only the preceding two values are supported. If other values are passed in, the API fails to be called and takes no effect.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/_G6JneVzS1q_XaeMm0mlyQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7D2FB3A25A7BC442E851E8FE3FD5263180012C112222BAA696FB6E2920C6DC6B)

Even if the **js\_heap\_logtype** parameter is set to **event\_rawheap**, the heap snapshot file may not be generated because the application may exit in advance due to a freeze event triggered by a performance problem.

Parameter configuration example:

let configParams: Record<string, hiAppEvent.ParamType> = {
    "js\_heap\_logtype": "event", // Obtain only events.
    // "js\_heap\_logtype": "event\_rawheap", // Obtain heap snapshots.
};

hiAppEvent.setEventConfig(hiappEvent.event.RESOURCE\_OVERLIMIT, configParams);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/UD3as5dETbi6vPQJxtxqiw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D9928006C33590179C2C1DF3F993A17A95DB179E539A7B8BE4F2BC9623283710)

When the **setEventConfig** API is called, it takes effect only in the current application lifecycle. After the application restarts, you need to call the **setEventConfig** API again.

You can call the **setEventConfig** API multiple times within the same application lifecycle. The last successful call takes effect.

During debugging and self-testing, if the OOM error occurs too many times in a single day, you may fail to receive the JS memory leak event returned by the HiAppEvent. You can adjust the system time to one day later to avoid this issue.

#### params

The **params** parameter in the event information is described as follows.

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| bundle\_version | string | Application version. |
| bundle\_name | string | Application name. |
| pid | number | Process ID of an application. |
| uid | number | User ID of an application. |
| resource\_type | string | Resource type. For details, see **resource\_type**. |
| memory | object | Memory information (only available for **pss\_memory** and **js\_heap**). For details, see **memory**. |
| fd | object | File descriptor information (only available for **fd**). For details, see **fd**. |
| thread | object | Thread information (only available for **thread**). For details, see **thread**. |
| external\_log | string\[\] | Path of the error log file. If the directory files exceed the threshold (for details, see **log\_over\_limit**), new log files may fail to be written. Therefore, delete the log files immediately after they are processed. |
| log\_over\_limit | boolean | Whether the size of generated fault log files and existing log files exceeds the upper limit (2 GB). The value **true** indicates that the upper limit is exceeded and logs fail to be written. The value **false** indicates that the upper limit is not exceeded. |

## resource\_type

| Value | Description |
| :-- | :-- |
| pss\_memory | PSS memory leak. |
| ion\_memory | 
ION memory leak.

Note: This field is supported since API version 20.

 |
| gpu\_memory | 

GPU memory leak.

Note: This field is supported since API version 20.

 |
| js\_heap | JS memory leak. |
| fd | Handle leak. |
| thread | Thread leak. |

## memory

| Name | Type | Description |
| :-- | :-- | :-- |
| rss | number | Size of the memory allocated for a process (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| vss | number | Size of the virtual memory applied by a process from the system (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| pss | number | Size of the physical memory actually used by a process (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| ion | number | 
Size of the ION memory actually used by a process (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB.

Note: This field is supported since API version 20.

 |
| gpu | number | 

Size of the GPU memory actually used by a process (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB.

Note: This field is supported since API version 20.

 |
| sys\_free\_mem | number | Size of the free memory (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| sys\_avail\_mem | number | Size of the available memory (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| sys\_total\_mem | number | Size of the total memory (only available for **pss\_memory**, **ion\_memory**, and **gpu\_memory**), in KB. |
| limit\_size | number | Limit of memory size (only available for **js\_heap**), in KB. |
| live\_object\_size | number | Size of the used memory (only available for **js\_heap**), in KB. |

## fd

| Name | Type | Description |
| :-- | :-- | :-- |
| num | number | Total number of FDs. |
| top\_fd\_type | string | FD type that is most frequently used. |
| top\_fd\_num | number | Number of FDs that are most frequently used. |

## thread

| Name | Type | Description |
| :-- | :-- | :-- |
| num | number | Total number of threads. |

#### Customizing params

Currently, the resource leak event reports the JS memory leak event information, which may not meet your personal requirements. Therefore, the **setEventParam** method is provided to customize event reporting information.

## Available APIs

| Name | Description |
| :-- | :-- |
| setEventParam(params: Record<string, ParamType>, domain: string, name?: string): Promise<void> | 
Sets custom event parameters.

Note: This API is supported since API version 20.

 |
