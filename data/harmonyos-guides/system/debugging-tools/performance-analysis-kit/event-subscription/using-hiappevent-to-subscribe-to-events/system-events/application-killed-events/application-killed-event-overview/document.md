# Application Killed Event Overview

#### Overview

Since API version 20, HiAppEvent provides APIs for subscribing to application killed events.

The killed event refers to a phenomenon that an application is forced to exit by the system. Unlike an application crash, an application killed event is triggered not by an exception in the application's own code, but by the system's resource-management policy.

HiAppEvent APIs for subscribing to application killed events:

-   [Subscribing to Application Killed Events (ArkTS)](../subscribing-to-application-killed-events-arkts/document.md)
-   [Subscribing to Application Killed Events (C/C++)](../subscribing-to-application-killed-events-c-c/document.md)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/EttXcs5DSA-za0zXbBrWWQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062029Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1D02880C77DF44AEBA60DE9DDF4C429A4B7F6A402F87DC94C94C7B0118F64A3C)

Application killed events can be subscribed to using HiAppEvent in [application clones](../../../../../../../../getting-started/development-fundamentals/typical-scenarios-development/creating-an-application-clone/document.md) and atomic services. Since API version 22, application killed events can be subscribed to using HiAppEvent in [input method applications](../../../../../../../../application-framework/ime-kit/implementing-an-input-method-application/document.md).

The **params** attribute in the application killed event is described as follows.

#### Field Description

## params

The **params** attribute in the application killed event is described as follows.

| Name | Type | Description |
| :-- | :-- | :-- |
| time | number | Event triggering time, in ms. |
| reason | string | Killed reason. For details, see [reason](#reason). |
| foreground | boolean | Whether the application is in the foreground. The value **true** indicates that the application is in the foreground, and the value **false** indicates the opposite. |

## reason

| Type | Description |
| :-- | :-- |
| IllegalAudioRendererBySuspend | No proper background task is applied for the application, but a large amount of audio is played in the background. |
| LowMemoryKill | Low system memory. |
| OomKiller | The system memory is used up and cannot be allocated. |
| PowerSaveClean | The device is switched to the power saving mode or emergency mode. |
| ResourceLeak(AshmemLeak) | The Ashmem memory usage of the application exceeds the threshold. |
| ResourceLeak(GpuLeak) | The GPU memory usage of the application exceeds the threshold. |
| ResourceLeak(GpuRsLeak) | The GPU memory usage of the application in the Render Service process exceeds the threshold. |
| ResourceLeak(IonLeak) | The ION memory usage of the application exceeds the threshold. |
| RssThresholdKiller | The Resident Size Set (RSS) usage of the application exceeds the threshold. |
| SwapFull | The swap space of the system is used up. |
