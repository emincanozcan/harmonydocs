# Main Thread Jank Event Overview

#### Introduction

When an application's main thread executes a time-consuming task, you may detect that the application freezes. However, the freeze time does not reach the threshold specified by [application freeze detection](../../../../../fault-detection/application-freeze-detection/document.md). Therefore, no fault log is generated. To better locate and analyze problems, you can utilize the generated [main thread jank event log specifications](../../../../../fault-detection/task-timeout-detection/document.md#log-specifications) to analyze the execution status of the main thread task by referring to the [main thread jank event detection principles](../../../../../fault-detection/task-timeout-detection/document.md#detection-principles).

This topic describes the main thread jank detection principles, fields, and specifications. You can subscribe to main thread jank events using the ArkTS and C/C++ APIs provided by **HiAppEvent**. For details, see the following documents:

-   [Subscribing to Main Thread Jank Events (ArkTS)](../subscribing-to-main-thread-jank-events-arkts/document.md)
    
-   [Subscribing to Main Thread Jank Events (C/C++)](../subscribing-to-main-thread-jank-events-c-c/document.md)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/VvF1omZlRLuUtfRo5FPC_g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=56D4BA16F43DBEA8926383BB88D9EC4E2447AB6636D151416DBFDFBC59EDB8A9)

Mainthread jank events can be subscribed to using HiAppEvent in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md) and atomic services. Since API version 22, this feature is also supported for [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md).

#### Detection Principles

For details, see [Main Thread Timeout Detection Principles](../../../../../fault-detection/task-timeout-detection/document.md#main-thread-timeout-detection).

#### Custom Parameters

The **setEventConfig** API cannot automatically stop the sampling stack when the main thread timeout event ends. Since API version 22, the **configEventPolicy** API is provided to automatically stop the sampling stack when the main thread timeout event ends.

## setEventConfig

| API | Description |
| :-- | :-- |
| [setEventConfig(name: string, config: Record<string, ParamType>): Promise<void>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventseteventconfig15) | Sets the parameters of the main thread jank event that triggers the stack sampling. |

## Parameters of setEventConfig

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the main thread jank event. The value must be the constant **hiappevent.event.MAIN\_THREAD\_JANK**. |
| config | Record<string, ParamType> | Yes | Configuration parameters for the sampling stack of main thread jank event. |

The following table lists the configuration parameters.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/N4eVxFFTRgiofm0SLTmt8A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F3ABAC98BB103587DB266D374617A3250E11B89C2D6A93837942F019CF1855D5)

**log\_type** is mandatory.

If **log\_type** is set to **0** or **2**, do not set other parameters.

If **log\_type** is set to **1**, all parameters must be set.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| log\_type | string | Yes | 
Type of MAIN\_THREAD\_JANK event logs to collect.

**log\_type=0**: When the main thread experiences two consecutive timeouts between 150 ms and 450 ms, a call stack capture is triggered. When the timeout exceeds 450 ms, a trace capture is triggered. This is the default value.

**log\_type=1**: Only the call stack data is captured.

**log\_type=2**: Only the trace data is captured.

 |
| sample\_interval | string | No | 

Interval for the main thread jank event detection and sampling, in milliseconds.

The default value is **150**. The value range is \[50, 500\].

The system determines the jank event based on the custom **sample\_interval** and uses this **sample\_interval** as the interval for periodic detection.

 |
| ignore\_startup\_time | string | No | 

Time window after thread startup during which no checks are performed, in seconds. The minimum value is **3** and the default value is **10**.

Do not perform timeout detection within a specified period of time after the thread is started. For the process that takes time to start, it is not necessary to capture the full stack. You can set this parameter to prevent the check from being performed within the custom startup time.

 |
| sample\_count | string | No | 

Number of samplings for the main thread jank event. When detecting that the task execution duration of the current main thread reaches the sampling threshold, the system starts to periodically collect stacks, once per interval, for a total of **sample\_count** times.

Default value: **10**.

The minimum value is 1. The maximum value can be calculated based on the custom value of **sample\_interval** as follows:

**sample\_count** ≤ (2500/**sample\_interval** - 4)

 |
| report\_times\_per\_app | string | No | 

Number of sampling reporting times for the main thread jank event of the processes with the same PID of an application. This parameter can be set only once for the processes with the same PID.

Default value: **1**

When the **Developer options** is enabled, the value range is \[1, 3\] per hour.

When the **Developer options** is disabled, the value range is \[1, 3\] per day.

 |

1.  **sample\_count**:
    
    (1) The value **2500** (ms) indicates the maximum time allowed for a main thread jank event to be reported after being detected. Therefore, the value of **sample\_count** cannot be greater than the maximum value calculated based on the formula.
    
    (2) The value **4** indicates the number of check intervals, that is, the first check interval, the twice second check intervals, and the interval for collecting and reporting stack information.
    
    (3) You need to set the parameters as required.
    

The **log\_type** parameter in the **setEventConfig** API can be set to **0**, **1**, or **2**.

(1) Set **log\_type** to **0** to sample the stack or trace.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "log\_type": "0"
};
hiAppEvent.setEventConfig(hiAppEvent.event.MAIN\_THREAD\_JANK, params).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Setting default value successfully.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set default value. Code: ${err.code}, message: ${err.message}\`);
});

(2) Set **log\_type** to **1** to collect only the call stack.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "log\_type": "1",
  "sample\_interval": "100",
  "ignore\_startup\_time": "11",
  "sample\_count": "21",
  "report\_times\_per\_app": "3"
};
hiAppEvent.setEventConfig(hiAppEvent.event.MAIN\_THREAD\_JANK, params).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Successfully set sampling stack parameters.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set sample stack value. Code: ${err.code}, message: ${err.message}\`);
});

(3) Set **log\_type** to **2** to collect only the trace.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "log\_type": "2"
};
hiAppEvent.setEventConfig(hiAppEvent.event.MAIN\_THREAD\_JANK, params).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Set to only collect trace successfully.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set only collect trace. code: ${err.code}, message: ${err.message}\`);
});

## configEventPolicy

| API | Description |
| :-- | :-- |
| [configEventPolicy(policy: EventPolicy): Promise<void>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventconfigeventpolicy22) | Sets the parameters of the main thread jank event that triggers the stack sampling. Sampling automatically stops when the timeout ends. |

## Parameters of configEventPolicy

You can use the APIs provided by HiAppEvent to configure the parameters of the sampling stack API in **EventPolicy**.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| mainThreadJankPolicy | MainThreadJankPolicy | Yes | Configuration policy for the main thread jank event. |

Definition of the main thread timeout event configuration policy.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/jSDfgJTHQyGB46T81F8pcg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E82BBCFDFB084D8F626BAEB6648254C10302151B774619A36EDC4FC008750F86)

All parameters are optional. If they are not set, the default values are used.

When **logType** is set to **0**, you only need to set **autoStopSampling**. Default values are used for other parameters.

When **logType** is set to **2**, other parameters do not take effect and do not need to be set.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| logType | number | No | 
Type of logs to collect. Default value: **0**

**logType = 0**: The default values of other parameters are used. When the main thread experiences two consecutive timeouts between 150 ms and 450 ms, a call stack capture is triggered. When the timeout exceeds 450 ms, a trace capture is triggered.

**logType=1**: Only the call stack is captured, and the threshold for triggering the detection is customized.

**logType=2**: Only traces are captured.

 |
| sampleInterval | number | No | Interval for the main thread jank event detection and sampling, in milliseconds. The default value is **150**. The value range is \[50, 500\]. |
| ignoreStartupTime | number | No | Mainthread jank event detection time ignored during application startup, in seconds. The default value is **10**, and the minimum value is **3**. |
| sampleCount | number | No | 

Number of samplings for the main thread jank event. The default value is **10**. The minimum value is 1.

The maximum value is calculated using the following formula: **sampleCount** ≤ (2500/**sampleInterval** - 4).

 |
| reportTimesPerApp | number | No | 

Number of sampling reporting times for the main thread jank event of the processes with the same PID of an application. This parameter can be set only once for the processes with the same PID.

The default value is **1**.

The number of times that the sampling is reported per minute ranges from 1 to 3.

 |
| autoStopSampling | boolean | No | 

Whether to automatically stop sampling the main thread stack when the main thread jank event ends.

The value **true** means to stop sampling when the main thread jank event ends or the number of samplings reaches the specified value.

The value **false** means to stop sampling when the number of samplings reaches the specified value.

The default value is **false**.

 |

1.  **sampleCount**:
    
    (1) The value **2500** (ms) indicates the maximum time allowed for a main thread jank event to be reported after being detected. Therefore, the value of **sampleCount** cannot be greater than the maximum value calculated based on the formula.
    
    (2) The value **4** indicates the number of check intervals, that is, the first check interval, the twice second check intervals, and the interval for collecting and reporting stack information.
    
    (3) You need to set the parameters as required.
    

The **logType** parameter in the **configEventPolicy** API can be set to **0**, **1**, or **2**.

(1) Set **logType** to **0** to sample the stack or trace.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let policy: hiAppEvent.EventPolicy = {
  "mainThreadJankPolicy" : {
    "logType": 0,
    "autoStopSampling": true
  }
};
hiAppEvent.configEventPolicy(policy).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Setting default value successfully.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set default value. Code: ${err.code}, message: ${err.message}\`);
});

(2) Set **logType** to **1** to collect only the call stack.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let policy: hiAppEvent.EventPolicy = {
  "mainThreadJankPolicy" : {
    "logType": 1,
    "sampleInterval": 70,
    "ignoreStartupTime": 11,
    "sampleCount": 20,
    "reportTimesPerApp": 3,
    "autoStopSampling": true
  }
};
hiAppEvent.configEventPolicy(policy).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Successfully set sampling stack parameters.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set sample stack value. Code: ${err.code}, message: ${err.message}\`);
});

(3) Set **logType** to **2** to collect only the trace.

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog, hiAppEvent } from '@kit.PerformanceAnalysisKit';

let policy: hiAppEvent.EventPolicy = {
  "mainThreadJankPolicy" : {
    "logType": 2
  }
};
hiAppEvent.configEventPolicy(policy).then(() => {
  hilog.info(0x0000, 'hiAppEvent', \`Set to only collect trace successfully.\`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', \`Failed to set only collect trace. code: ${err.code}, message: ${err.message}\`);
});

## OH\_HiAppEvent\_SetEventConfig

| API | Description |
| :-- | :-- |
| [int OH\_HiAppEvent\_SetEventConfig(const char\* name, HiAppEvent\_Config\* config)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h#oh_hiappevent_seteventconfig) | Sets the parameters of the main thread jank event that triggers the stack sampling. |

## Parameters of OH\_HiAppEvent\_SetEventConfig

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | const char\* | Yes | Name of the main thread jank event. The value is the predefined macro **EVENT\_MAIN\_THREAD\_JANK** or **EVENT\_MAIN\_THREAD\_JANK\_V2**. |
| config | HiAppEvent\_Config\* | Yes | Configuration parameters for the sampling stack of main thread jank event. You can use the [OH\_HiAppEvent\_SetConfigItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h#oh_hiappevent_setconfigitem) function to set the configuration items of the **config** parameter. |

**name**: **EVENT\_MAIN\_THREAD\_JANK**

The API does not provide the functionality of automatically stoping the sampling stack when the main thread jank event ends. The **config** parameters are configured as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/xCt0HMAsTXuBZMu1lXR2ZQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C5B267852A485E4FBAAA87D837167453C1CA439604C5FE8F625C8AED4F01DE1B)

**MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** is mandatory.

When **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** is set to **0** or **2**, no other configuration item is required.

When **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** is set to **1**, all configuration items must be set.

The value of each configuration item is a string literal or character pointer that can be converted into an integer.

For API version 21 and earlier versions, the configuration item name can contain only related strings.

Since API version 22, predefined macros and related strings can be used as configuration item names. Macros are recommended to avoid unexpected results caused by manually written strings.

The following value ranges are described based on the variable types after conversion.

| Item | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| 
Macro: **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE**

String: **log\_type**

 | const char\* | Yes | 

Type of logs to collect.

**"0"**: When the main thread experiences two consecutive timeouts between 150 ms and 450 ms, a call stack capture is triggered. When the timeout exceeds 450 ms, a trace capture is triggered. This is the default value.

**"1"**: Only call stacks are captured.

**"2"**: Only traces are captured.

 |
| 

Macro: **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL**

String: **sample\_interval**

 | const char\* | No | 

Interval for the main thread jank event detection and sampling, in milliseconds.

The default value is **150**. The value range is \[50, 500\].

The system determines the jank event based on the custom **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** and uses this value as the interval for periodic detection.

 |
| 

Macro: **MAIN\_THREAD\_JANK\_PARAM\_IGNORE\_STARTUP\_TIME**

String: **ignore\_startup\_time**

 | const char\* | No | 

Time window after thread startup during which no checks are performed, in seconds.

The minimum value is **3** and the default value is **10**.

Do not perform timeout detection within a specified period of time after the thread is started. For the process that takes time to start, it is not necessary to capture the full stack. You can set this parameter to prevent the check from being performed within the custom startup time.

 |
| 

Macro: **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT**

String: **sample\_count**

 | const char\* | No | 

Number of samplings for the main thread jank event. When detecting that the task execution duration of the current main thread reaches the sampling threshold, the system starts to periodically collect stacks, once per interval, for a total of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** times.

Default value: **10**.

The minimum value is 1. The maximum value can be calculated based on the custom value of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** as follows:

**MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** ≤ (2500/**MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** - 4)

 |
| 

Macro: **MAIN\_THREAD\_JANK\_PARAM\_REPORT\_TIMES\_PER\_APP**

String: **report\_times\_per\_app**

 | const char\* | No | 

Number of sampling reporting times for the main thread jank event of the processes with the same PID of an application. This parameter can be set only once for the processes with the same PID.

Default value: **1**

When the **Developer options** is enabled, the value range is \[1, 3\] per hour.

When the **Developer options** is disabled, the value range is \[1, 3\] per day.

 |

1.  Description of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT**:
    
    (1) The value **2500** (ms) indicates the maximum time allowed for a main thread jank event to be reported after being detected. Therefore, the value of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** cannot be greater than the maximum value calculated based on the formula.
    
    (2) The value **4** indicates the number of check intervals, that is, the first check interval, the twice second check intervals, and the interval for collecting and reporting stack information.
    
    (3) You need to set the parameters as required.
    

The following shows examples of setting **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** of the **config** parameter in the **OH\_HiAppEvent\_SetEventConfig** API:

(1) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"0"** to sample the stack or trace.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "0");
int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK, config);
if (ret == HIAPPEVENT\_SUCCESS) {
    OH\_LOG\_INFO(LogType::LOG\_APP, "Setting default value successfully.");
}
OH\_HiAppEvent\_DestroyConfig(config);

(2) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"1"** to collect the call stack.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "1");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL, "100");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_IGNORE\_STARTUP\_TIME, "11");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT, "21");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_REPORT\_TIMES\_PER\_APP, "3");

int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK, config);
if (ret == HIAPPEVENT\_SUCCESS) {
    OH\_LOG\_INFO(LogType::LOG\_APP, "Successfully set sampling stack parameters.");
}
OH\_HiAppEvent\_DestroyConfig(config);

(3) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"2"** to collect trace data.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "2");

int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK, config);
if (ret == HIAPPEVENT\_SUCCESS) {
    OH\_LOG\_INFO(LogType::LOG\_APP, "Set to only collect trace successfully");
}
OH\_HiAppEvent\_DestroyConfig(config);

**name**: **EVENT\_MAIN\_THREAD\_JANK\_V2**

Since API version 22, you can set name to **EVENT\_MAIN\_THREAD\_JANK\_V2**. In this case, the API provides the functionality of automatically stopping the sampling stack when the main thread jank event ends. The configuration of the **config** parameter is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/9ufs0BxJROu9o1SZEtaYkQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C671C229CF769F36B9F9D561B38988F9844E33EE88EA0F00D590D2F071DC0660)

The configuration item names are predefined macros.

All configuration items of **config** are optional. If the items are not set or left empty, the default values are used.

When **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** is set to **"0"**, you only need to set **MAIN\_THREAD\_JANK\_PARAM\_AUTO\_STOP\_SAMPLING**. Other configuration items use the default values.

When **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** is set to **"2"**, other configuration items do not take effect and do not need to be set.

If **MAIN\_THREAD\_JANK\_PARAM\_AUTO\_STOP\_SAMPLING** is set to **"true"** or **"false"**, the value is converted to the Boolean type. The values of other configuration items are string literals or character pointers that can be converted into integers.

The following value ranges are described based on the variable types after conversion.

| Item | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE | const char\* | No | 
Type of logs to collect.

**"0"**: When the main thread experiences two consecutive timeouts between 150 ms and 450 ms, a call stack capture is triggered. When the timeout exceeds 450 ms, a trace capture is triggered. This is the default value.

**"1"**: Only call stacks are captured.

**"2"**: Only traces are captured.

 |
| MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL | const char\* | No | 

Interval for the main thread jank event detection and sampling, in milliseconds.

The default value is **150**. The value range is \[50, 500\].

The system determines the jank event based on the custom **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** and uses this value as the interval for periodic detection.

 |
| MAIN\_THREAD\_JANK\_PARAM\_IGNORE\_STARTUP\_TIME | const char\* | No | 

Time window after thread startup during which no checks are performed, in seconds.

The minimum value is **3** and the default value is **10**.

Do not perform timeout detection within a specified period of time after the thread is started. For the process that takes time to start, it is not necessary to capture the full stack. You can set this parameter to prevent the check from being performed within the custom startup time.

 |
| MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT | const char\* | No | 

Number of samplings for the main thread jank event. When detecting that the task execution duration of the current main thread reaches the sampling threshold, the system starts to periodically collect stacks, once per interval, for a total of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** times.

Default value: **10**.

The minimum value is 1. The maximum value can be calculated based on the custom value of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** as follows:

**MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** ≤ (2500/**MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL** - 4)

 |
| MAIN\_THREAD\_JANK\_PARAM\_REPORT\_TIMES\_PER\_APP | const char\* | No | 

Number of sampling reporting times for the main thread jank event of the processes with the same PID of an application. This parameter can be set only once for the processes with the same PID.

Default value: **1**

When the **Developer options** is enabled, the value range is \[1, 3\] per hour.

When the **Developer options** is disabled, the value range is \[1, 3\] per day.

 |
| MAIN\_THREAD\_JANK\_PARAM\_AUTO\_STOP\_SAMPLING | const char\* | No | 

Whether to automatically stop sampling the main thread stack when the main thread jank event ends.

The value **true** means to stop sampling when the main thread jank event ends or the number of samplings reaches the specified value.

The value **false** means to stop sampling when the number of samplings reaches the specified value.

The default value is **false**.

 |

1.  Description of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT**:
    
    (1) The value **2500** (ms) indicates the maximum time allowed for a main thread jank event to be reported after being detected. Therefore, the value of **MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT** cannot be greater than the maximum value calculated based on the formula.
    
    (2) The value **4** indicates the number of check intervals, that is, the first check interval, the twice second check intervals, and the interval for collecting and reporting stack information.
    
    (3) You need to set the parameters as required.
    

The following shows examples of setting **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** of the **config** parameter in the **OH\_HiAppEvent\_SetEventConfig** API:

(1) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"0"** to sample the stack or trace.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "0");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_AUTO\_STOP\_SAMPLING, "true");
int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK\_V2, config);
if (ret == HIAPPEVENT\_SUCCESS) {
    OH\_LOG\_INFO(LogType::LOG\_APP, "Setting default value successfully.");
}
OH\_HiAppEvent\_DestroyConfig(config);

(2) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"1"** to collect the call stack.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "1");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_INTERVAL, "100");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_IGNORE\_STARTUP\_TIME, "11");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_SAMPLE\_COUNT, "21");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_REPORT\_TIMES\_PER\_APP, "3");
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_AUTO\_STOP\_SAMPLING, "true");

int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK\_V2, config);
if (ret == HIAPPEVENT\_SUCCESS) {{
    OH\_LOG\_INFO(LogType::LOG\_APP, "Successfully set sampling stack parameters.");
}
OH\_HiAppEvent\_DestroyConfig(config);

(3) Set **MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE** to **"2"** to collect trace data.

#include "napi/native\_api.h"
#include "hilog/log.h"
#include "hiappevent/hiappevent.h"

#undef LOG\_TAG
#define LOG\_TAG "testTag"

HiAppEvent\_Config\* config = OH\_HiAppEvent\_CreateConfig();
OH\_HiAppEvent\_SetConfigItem(config, MAIN\_THREAD\_JANK\_PARAM\_LOG\_TYPE, "2");

int ret = OH\_HiAppEvent\_SetEventConfig(EVENT\_MAIN\_THREAD\_JANK\_V2, config);
if (ret == HIAPPEVENT\_SUCCESS) {
    OH\_LOG\_INFO(LogType::LOG\_APP, "Set to only collect trace successfully");
}
OH\_HiAppEvent\_DestroyConfig(config);

#### Event Fields

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| bundle\_version | string | Application version. |
| bundle\_name | string | Application name. |
| pid | number | Process ID of the application. |
| uid | number | User ID of the application. |
| begin\_time | number | Begin time of a task in the main thread. |
| end\_time | number | End time of a task in the main thread. |
| external\_log | string\[\] | Path of the generated log files. If the directory files exceed the threshold (for details, see **log\_over\_limit**), new log files may fail to be written. Therefore, delete the log files immediately after they are processed. |
| log\_over\_limit | boolean | Whether the size of generated log files and existing log files exceeds the upper limit (10 MB). The value **true** indicates that the upper limit is exceeded and logs fail to be written. The value **false** indicates that the upper limit is not exceeded. |
| app\_start\_jiffies\_time | number | Start time of the task when the main thread jank event occurs. The information is printed in the sampling stack. |
| heaviest\_stack | string | Call stack that is generated multiple times in the log file. The information is printed in the sampling stack. |
