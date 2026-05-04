# Subscribing to Application Freeze Events (ArkTS)

#### Overview

This topic describes how to subscribe to application freeze events by using the ArkTS APIs provided by HiAppEvent. For details about the APIs (including parameter restrictions and value ranges), see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

#### Available APIs

| API | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds a watcher to listen for application events. |
| removeWatcher(watcher: Watcher): void | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

The following walks you through on how to subscribe to the application freeze events.

1.  Create an ArkTS application project. In the **entry/src/main/ets/entryability/EntryAbility.ets** file of the project, import the dependent modules. The sample code is as follows:
    
    import { BusinessError } from '@kit.BasicServicesKit';
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
2.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, set the custom parameters in **onCreate()**. The sample code is as follows:
    
     // Assign a value to params, which is a key-value pair.
     let params: Record<string, hiAppEvent.ParamType> = {
       "test\_data": 100,
     };
     // Set custom parameters for the application freeze event.
     hiAppEvent.setEventParam(params, hiAppEvent.domain.OS, hiAppEvent.event.APP\_FREEZE).then(() => {
       hilog.info(0x0000, 'testTag', \`HiAppEvent success to set event param\`);
     }).catch((err: BusinessError) => {
       hilog.error(0x0000, 'testTag', \`HiAppEvent code: ${err.code}, message: ${err.message}\`);
     });
    
3.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
      hiAppEvent.addWatcher({
       // Set the watcher name. The system identifies different watchers based on their names.
       name: "watcher",
       // You can subscribe to system events that you are interested in. Here, the application freeze event is subscribed to.
       appEventFilters: \[
         {
           domain: hiAppEvent.domain.OS,
           names: \[hiAppEvent.event.APP\_FREEZE\]
         }
       \],
       // Implement a callback for the registered system event so that you can apply custom processing to the event data obtained.
       onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
         hilog.info(0x0000, 'testTag', \`HiAppEvent onReceive: domain=${domain}\`);
         for (const eventGroup of appEventGroups) {
           // The event name uniquely identifies a system event.
           hilog.info(0x0000, 'testTag', \`HiAppEvent eventName=${eventGroup.name}\`);
           for (const eventInfo of eventGroup.appEventInfos) {
             // Apply custom processing to the event data obtained, for example, print the event data in the log.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.domain=${eventInfo.domain}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.name=${eventInfo.name}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.eventType=${eventInfo.eventType}\`);
             // Obtain the timestamp when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.time=${eventInfo.params\['time'\]}\`);
             // Obtain the foreground/background status of the application when it freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.foreground=${eventInfo.params\['foreground'\]}\`);
             // Obtain the version information of the application when it freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_version=${eventInfo.params\['bundle\_version'\]}\`);
             // Obtain the bundle name of the application when it freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_name=${eventInfo.params\['bundle\_name'\]}\`);
             // Obtain the process name of the application when it freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.process\_name=${eventInfo.params\['process\_name'\]}\`);
             // Obtain the process ID of the application when it freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.pid=${eventInfo.params\['pid'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uid=${eventInfo.params\['uid'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uuid=${eventInfo.params\['uuid'\]}\`);
             // Obtain the exception type and cause of the application freeze event.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.exception=${JSON.stringify(eventInfo.params\['exception'\])}\`);
             // Obtain the log information when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.hilog.size=${eventInfo.params\['hilog'\].length}\`);
             // Obtain the messages that are not yet processed by the main thread when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.event\_handler.size=${eventInfo.params\['event\_handler'\].length}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.event\_handler\_size\_3s=${eventInfo.params\['event\_handler\_size\_3s'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.event\_handler\_size\_6s=${eventInfo.params\['event\_handler\_size\_6s'\]}\`);
             // Obtain the synchronous binder call information when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.peer\_binder.size=${eventInfo.params\['peer\_binder'\].length}\`);
             // Obtain the full thread call stack when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.threads.size=${eventInfo.params\['threads'\].length}\`);
             // Obtain the memory information when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.memory=${JSON.stringify(eventInfo.params\['memory'\])}\`);
             // Obtain the fault log file when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.external\_log=${JSON.stringify(eventInfo.params\['external\_log'\])}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.log\_over\_limit=${eventInfo.params\['log\_over\_limit'\]}\`);
             // Obtain the custom test\_data of the application freeze event.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.test\_data=${eventInfo.params\['test\_data'\]}\`);
             // Obtain the lifetime of the faulty process when the application freezes.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.process\_life\_time=${eventInfo.params\['process\_life\_time'\]}\`);
           }
         }
       }
     });
    
4.  In the **entry/src/main/ets/pages/index.ets** file, add a button and construct an application freeze scenario for triggering an application freeze event in **onClick()**. The sample code is as follows:
    
     Button("appFreeze").onClick(()=>{
       // Construct a freeze scenario in onClick() to trigger an application freeze event.
       setTimeout(() => {
         let t = Date.now();
         while (Date.now() - t <= 15000) {}
       }, 5000);
     })
    
5.  In DevEco Studio, click the **Run** button to run the project. Then, click the **appfreeze** button to trigger an application freeze event.
    

## Verifying the Subscription

1.  The application exits due to the application freeze event. After restarting the application, you can view the following event information in the **Log** window.
    
    HiAppEvent onReceive: domain=OS
    HiAppEvent eventName=APP\_FREEZE
    HiAppEvent eventInfo.domain=OS
    HiAppEvent eventInfo.name=APP\_FREEZE
    HiAppEvent eventInfo.eventType=1
    HiAppEvent eventInfo.params.time=1711440881768
    HiAppEvent eventInfo.params.foreground=true
    HiAppEvent eventInfo.params.bundle\_version=1.0.0
    HiAppEvent eventInfo.params.bundle\_name=com.example.myapplication
    HiAppEvent eventInfo.params.process\_name=com.example.myapplication
    HiAppEvent eventInfo.params.pid=3197
    HiAppEvent eventInfo.params.uid=20010043
    HiAppEvent eventInfo.params.uuid=27fac7098da46efe1cae9904946ec06c5acc91689c365efeefb7a23a0c37df77
    HiAppEvent eventInfo.params.exception={"message":"App main thread is not response!","name":"THREAD\_BLOCK\_6S"}
    HiAppEvent eventInfo.params.hilog.size=77
    HiAppEvent eventInfo.params.event\_handler.size=6
    HiAppEvent eventInfo.params.event\_handler\_size\_3s=5
    HiAppEvent eventInfo.params.event\_handler\_size\_6s=6
    HiAppEvent eventInfo.params.peer\_binder.size=0
    HiAppEvent eventInfo.params.threads.size=28
    HiAppEvent eventInfo.params.memory={"pss":0,"rss":0,"sys\_avail\_mem":1361464,"sys\_free\_mem":796232,"sys\_total\_mem":1992340,"vm\_heap\_total\_size":"9961472","vm\_heap\_used\_size":"7596424","vss":0}
    HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/APP\_FREEZE\_1711440899240\_3197.log"\]
    HiAppEvent eventInfo.params.log\_over\_limit=false
    HiAppEvent eventInfo.params.test\_data=100
    HiAppEvent eventInfo.params.process\_life\_time=18
    
2.  If the application fails to start or remains unstarted for a long time, you can delay the event notification by referring to [Using FaultLogExtensionAbility to Subscribe to Events](../../../../using-faultlogextensionability-to-subscribe-to-events/document.md).
    

#### Migrating Application Freeze Events from the Faultlogger API

The [@ohos.faultLogger (FaultLogger)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger) API is deprecated and no longer maintained since API version 18. You are advised to use the [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent) API to subscribe to application freeze events. The following describes how to migrate the application freeze event subscription from the FaultLogger API to the HiAppEvent API.

**APP\_FREEZE** defined in the [FaultType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faulttype) of FaultLogger is the application freeze fault type.

Set the event name to **hiAppEvent.event.APP\_FREEZE** and event domain to **hiAppEvent.domain.OS** in the **hiAppEvent.addWatcher** API of HiAppEvent to subscribe to the application freeze event.

You can distinguish different application freeze events based on the **name** field of the **exception** field in [hiAppEvent.AppEventInfo.params](../application-freeze-event-overview/document.md#params).

The following table shows the mapping between [FaultLogInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloginfo) and [hiAppEvent.AppEventInfo.params](../application-freeze-event-overview/document.md#params).

| Faultlogger.FaultLogInfo | hiAppEvent.AppEventInfo.params | Description |
| :-- | :-- | :-- |
| pid | pid | None. |
| uid | uid | None. |
| type | **name** field in the **exception** field | The event types are different. In FaultLogger, **type** is a fault type enumeration. In HiAppEvent, **crash\_type** is a string. |
| timestamp | time | None. |
| module | bundle\_name | None. |
| fullLog | external\_log | **fullLog** indicates the fault log content. **external\_log** indicates the path (**/data/storage/el2/log/**) of the fault log file in the application sandbox. You can access the file in this path to obtain the fault log content. |
| reason | **Reason** field in the **external\_log** file | None. |
| summary | Specific paragraph in the **external\_log** file | The **summary** of **APP\_FREEZE** corresponds to the content from the line where **appfreeze: process name** is located to the line where **DisplayPowerInfo:** is located in the **external\_log** file. |

Both [FaultLogger.query (using callback)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloggerquery9) and [FaultLogger.query (using promise)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloggerquery9-1) can use [hiAppEvent.addWatcher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventaddwatcher) to implement the same functionality.

For details about how to use HiAppEvent to subscribe to application freeze events (ArkTS), see [How to Develop](#how-to-develop) and [Verifying the Subscription](#verifying-the-subscription).

#### Sample Code

-   [App exception handle](https://gitcode.com/HarmonyOS_Samples/exception-handling)
