# Event Subscription Overview

#### Event Description

The HiAppEvent module can be used to subscribe to application events and system events.

## Application Events

Application events are defined by developers. For example, a button click event. The fields contained in the **params** object of an application event come from the application. You can customize the fields through the [write](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventwrite-1) API. You can determine the field meanings as required.

## System Events

System events occur during application running, such as performance, power consumption, and stability issues. The fields contained in the **params** object of system events are defined by the system services. In addition, you can add custom parameters to the **params** object for crash events and application freeze events through the [setEventParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventseteventparam12) API.

For details about the supported system events, detection principles, and fields in **params**, see the related topics.

[Crash Event Overview](../system-events/crash-events/crash-event-overview/document.md)

[Application Freeze Event Overview](../system-events/application-freeze-events/application-freeze-event-overview/document.md)

[Resource Leak Event Overview](../system-events/resource-leak-events/resource-leak-event-overview/document.md)

[Address Sanitizer Event Overview](../system-events/address-sanitizer-events/address-sanitizer-event-overview/document.md)

[Main Thread Jank Event Overview](../system-events/main-thread-jank-events/main-thread-jank-event-overview/document.md)

[Task Execution Timeout Event Overview](../system-events/task-execution-timeout-events/task-execution-timeout-event-overview/document.md)

[Application Killed Event Overview](../system-events/application-killed-events/application-killed-event-overview/document.md)

[Time-Consuming Launch Events Overview](../system-events/time-consuming-launch-events/introduction/document.md)

[Scrolling Frame Loss Events Overview](../system-events/scrolling-frame-loss-events/introduction/document.md)

[High CPU Load Events Overview](../system-events/high-cpu-load-events/introduction/document.md)

[24-Hour Power-Consuming Component Usage Statistics Events Overview](../system-events/24-hour-power-consuming-component-usage-statistics-events/introduction/document.md)

#### Event Subscription Methods

HiAppEvent provides the [addWatcher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventaddwatcher) API for subscribing to system events. The following subscription methods are supported:

Method 1: Set **triggerCondition** to implement the **onTrigger()** callback. When the callback conditions are met, the system automatically triggers the callback.

Method 2: If the **triggerCondition** parameter is not set, use the **holder** object returned by the event subscription to obtain the subscribed event.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/J8r7FJIOQqKwahsgCUb2NQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4EF991EC87DA2769540C6A146A77CE7511E30805AC97E22C47D06C9CC8AC0154)

If the event is not generated or the log information is not captured, the query result may be empty. In this case, you are advised to call the query interface for multiple times.

Method 3: Implement the **onReceive()** callback, which is triggered in real time when the subscribed event occurs.

For details about event subscription using ArkTS APIs, see [hiAppEvent.addWatcher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventaddwatcher). The C/C++ event subscription APIs support only method 1 and method 3. For details, see [Subscribing to an Event](../event-subscription-c-c/document.md#step-2-subscribing-to-an-event).
