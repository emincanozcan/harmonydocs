# Subscribing to Crash Events (ArkTS)

#### Overview

The following describes how to subscribe to application crash events by using the ArkTS APIs provided by HiAppEvent. For details about the APIs (including parameter restrictions and value ranges), see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/l_QLPVbrRxSRxXTgbcJGoA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3D15F70E9C5A4D7A87CB4E9AA1AAD49CF94AB26D6E6783231665147B1DB72BAE)

The ArkTS APIs can be used to subscribe to the **JsError** and **NativeCrash** events.

#### Available APIs

| API | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds a watcher to listen for application events. |
| removeWatcher(watcher: Watcher): void | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

To subscribe to the crash event successfully, you are advised to add an event watcher after the application starts and before the service logic is executed.

The following describes how to subscribe to the crash event triggered by a button click.

1.  Create a native C++ project in DevEco Studio. In the **entry/src/main/ets/entryability/EntryAbility.ets** file, import the dependent modules. The sample code is as follows:
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    import { deviceInfo } from '@kit.BasicServicesKit';
    
2.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, set the [custom parameters of the crash event](../crash-event-overview/document.md#customizing-crash-event-parameters) and [custom parameters of the crash log specifications](../crash-event-overview/document.md#customizing-crash-log-specifications) in **onCreate()**.
    
    // Build custom parameters for the crash event.
    let crashParams: Record<string, hiAppEvent.ParamType> = {
      "test\_data": 100, // test\_data is the custom data. You can customize the params parameter as required.
    };
    // Set custom parameters for the crash event.
    hiAppEvent.setEventParam(crashParams, hiAppEvent.domain.OS, hiAppEvent.event.APP\_CRASH).then(() => {
      hilog.info(0x0000, 'testTag', \`HiAppEvent success to set event param\`);
    }).catch((err: BusinessError) => {
      hilog.error(0x0000, 'testTag', \`HiAppEvent code: ${err.code}, message: ${err.message}\`);
    });
    
    if (deviceInfo.sdkApiVersion >= 20) {  // Since API Version 20, you can set crash log configuration parameters.
      // Build custom parameters for crash log specifications.
      let crashConfigParams: Record<string, hiAppEvent.ParamType> = {
        "extend\_pc\_lr\_printing": true, // Enable the functionality of printing the memory values near the PC and LR.
        "log\_file\_cutoff\_sz\_bytes": 1024000, // Truncate the crash log to 1000 KB.
        "simplify\_vma\_printing": true // Enable simplified printing of maps.
      };
      // Set the crash log configuration parameters.
      hiAppEvent.setEventConfig(hiAppEvent.event.APP\_CRASH, crashConfigParams).then(() => {
        hilog.info(0x0000, 'testTag', \`HiAppEvent success to set event config.\`);
      }).catch((err: BusinessError) => {
        hilog.error(0x0000, 'testTag', \`HiAppEvent code: ${err.code}, message: ${err.message}\`);
      });
    }
    
3.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file of the project, add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
    // Add a crash event watcher.
    let watcher: hiAppEvent.Watcher = {
      // Set the watcher name. The system identifies different watchers based on their names.
      name: 'crashEventWatcher',
      // Add the system events to watch, for example, crash events.
      appEventFilters: \[
        {
          domain: hiAppEvent.domain.OS,
          names: \[hiAppEvent.event.APP\_CRASH\]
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
            // Obtain the timestamp of the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.time=${eventInfo.params\['time'\]}\`);
            // Obtain the type of the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.crash\_type=${eventInfo.params\['crash\_type'\]}\`);
            // Obtain the foreground and background status of the crashed application.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.foreground=${eventInfo.params\['foreground'\]}\`);
            // Obtain the version information of the crashed application.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_version=${eventInfo.params\['bundle\_version'\]}\`);
            // Obtain the bundle name of the crashed application.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_name=${eventInfo.params\['bundle\_name'\]}\`);
            // Obtain the process ID of the crashed application.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.pid=${eventInfo.params\['pid'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uid=${eventInfo.params\['uid'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uuid=${eventInfo.params\['uuid'\]}\`);
            // Obtain the exception type, cause, and call stack of the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.exception=${JSON.stringify(eventInfo.params\['exception'\])}\`);
            // Obtain the log information about the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.hilog.size=${eventInfo.params\['hilog'\].length}\`);
            // Obtain the lifetime of the faulty process when the crash event occurs.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.process\_life\_time=${eventInfo.params\['process\_life\_time'\]}\`);
            // Obtain the memory information about the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.memory=${JSON.stringify(eventInfo.params\['memory'\])}\`);
            // Obtain the crash log file about the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.external\_log=${JSON.stringify(eventInfo.params\['external\_log'\])}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.log\_over\_limit=${eventInfo.params\['log\_over\_limit'\]}\`);
            // Obtain the custom test\_data of the crash event.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.test\_data=${eventInfo.params\['test\_data'\]}\`);
          }
        }
      }
    };
    hiAppEvent.addWatcher(watcher);
    
4.  Construct a crash scenario.
    
    -   Construct a **NativeCrash**
        
        In **entry/src/main/cpp/napi\_init.cpp** of the project, add the **TestNullptr** method, and register it as an ArkTS API as follows:
        
        static napi\_value TestNullptr(napi\_env env, napi\_callback\_info info)
        {
            int \*p = nullptr;
            int a = \*p; // Null pointer dereference. The program crashes.
            return {};
        }
        
        static napi\_value Init(napi\_env env, napi\_value exports)
        {
            napi\_property\_descriptor desc\[\] = {
                // ···
                { "testNullptr", nullptr, TestNullptr, nullptr, nullptr, nullptr, napi\_default, nullptr },
                // ···
            };
            napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
            return exports;
        }
        
        Define the ArkTS API in the **index.d.ts** file.
        
        export const testNullptr: () => void;
        
        In the **entry/src/main/ets/pages/index.ets** file, add the **appCrash** button and construct a scenario for triggering a crash event in **onClick()**. The sample code is as follows:
        
        Button('NativeCrash')
          .type(ButtonType.Capsule)
          .margin({
            top: 20
          })
          .backgroundColor('#0D9FFB')
          .width('80%')
          .height('5%')
          .onClick(() => {
            // Construct a scenario in onClick() to trigger a crash event.
            testNapi.testNullptr();
          })
        
    -   Construct a **JsError**
        
        In the **entry/src/main/ets/pages/index.ets** file, add the **appCrash** button and construct a scenario for triggering a crash event in **onClick()**. The sample code is as follows:
        
        Button('JsError')
          .type(ButtonType.Capsule)
          .margin({
            top: 20
          })
          .backgroundColor('#0D9FFB')
          .width('80%')
          .height('5%')
          .onClick(() => {
            // Construct a scenario in onClick() to trigger a crash event.
            JSON.parse('');
          })
        
5.  In DevEco Studio, click the **Run** button to run the project. Tap the **NativeCrash** or **JsError** button on the application screen to trigger a crash event. The system generates logs based on the crash type and triggers the callback.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/5d_ukw1GQAC2y3I3aiBS7A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BB3A2E958A57BB282AB011DB46CEFDAE10884217C5629C3C7995CFC6078B8ECA)

**JsError** collects fault information in process and triggers the callback almost instantly. **NativeCrash** collects it out of process, taking roughly 2s on average; the exact time depends on the number of service threads and IPC overhead. The collected fault information is reported asynchronously, which does not block the current service.

## Checking Whether a Watcher Subscribes to Crash Events

Depending on whether an application proactively captures crash events, callbacks are triggered for the crash events at different times. You need to check whether crash events are subscribed to at different times.

**Application not proactively captures crash events**

If the application does not proactively capture the crash exception, the application will exit after the system handles the crash. When the application restarts, HiAppEvent reports the crash event to the registered watcher to complete the callback.

If the application fails to start or remains unstarted for a long time, you can delay the event notification by referring to [Using FaultLogExtensionAbility to Subscribe to Events](../../../../using-faultlogextensionability-to-subscribe-to-events/document.md).

**Application proactively captures crash events**

If an application proactively captures the crash event, a callback is triggered before the application exits. The following are examples:

1.  The application does not exit during exception handling.
    
    When [errorManager.on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-errormanager#errormanageronerror) is used to capture the **JsError** crash event, a callback is triggered before the application exits. If the application registers the [crash signal](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#crash-signals) processing function but does not exit, the **NativeCrash** event triggers a callback before the application exits.
    
2.  If the exception handling takes a long time, the application exits with a delay.
    

In the development and debugging phase, after HiAppEvent reports a crash event and completes the callback, you can view the **JsError** event information in the **HiLog** window of DevEco Studio. The content of the **NativeCrash** event is different. For details, see [Event Fields](../crash-event-overview/document.md#fields). The following is an example of a **JsError** event:

HiAppEvent onReceive: domain=OS
HiAppEvent eventName=APP\_CRASH
HiAppEvent eventInfo.domain=OS
HiAppEvent eventInfo.name=APP\_CRASH
HiAppEvent eventInfo.eventType=1
HiAppEvent eventInfo.params.time=1503045716054
HiAppEvent eventInfo.params.crash\_type=JsError
HiAppEvent eventInfo.params.foreground=true
HiAppEvent eventInfo.params.bundle\_version=1.0.0
HiAppEvent eventInfo.params.bundle\_name=com.samples.eventsub
HiAppEvent eventInfo.params.pid=2610
HiAppEvent eventInfo.params.uid=20010044
HiAppEvent eventInfo.params.uuid=7c3b1579c8ca8629af3858f8145254c2867ee402dc16ee18034337aae258620b
HiAppEvent eventInfo.params.exception={"message":"Unexpected Text in JSON: Empty Text","name":"SyntaxError","stack":"    at anonymous (entry|entry|1.0.0|src/main/ets/pages/Index.ts:163:22)\\n","thread\_name":"amples.eventsub"}
HiAppEvent eventInfo.params.hilog.size=100
HiAppEvent eventInfo.params.process\_life\_time=25
HiAppEvent eventInfo.params.memory={"rss":181964,"sys\_avail\_mem":1230456,"sys\_free\_mem":676940,"sys\_total\_mem":2001932}
HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/APP\_CRASH\_1503045716408\_2610.log"\]
HiAppEvent eventInfo.params.log\_over\_limit=false
HiAppEvent eventInfo.params.test\_data=100

#### Migrating Crash Events from the FaultLogger API

The [@ohos.faultLogger (FaultLogger)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger) API is deprecated and no longer maintained since API version 18. You are advised to use the [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent) API to subscribe to crash events. The following describes how to migrate the crash event subscription from the FaultLogger API to the HiAppEvent API.

**CPP\_CRASH** and **JS\_CRASH** defined in the [FaultType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faulttype) of FaultLogger are crash events.

Through HiAppEvent, you can subscribe to crash events by setting the event name to **hiAppEvent.event.APP\_CRASH** and event domain to **hiAppEvent.domain.OS** in the **hiAppEvent.addWatcher** API.

You can identify the specific crash event by the **crash\_type** field in [hiAppEvent.AppEventInfo.params](../crash-event-overview/document.md#params).

The following table shows the mapping between the crash events.

| Faultlogger.FaultType | hiAppEvent.AppEventInfo.params.crash\_type |
| :-- | :-- |
| CPP\_CRASH | NativeCrash |
| JS\_CRASH | JsError |

The following table shows the mapping between [FaultLogInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloginfo) and [hiAppEvent.AppEventInfo.params](../crash-event-overview/document.md#params).

| Faultlogger.FaultLogInfo | hiAppEvent.AppEventInfo.params | Description |
| :-- | :-- | :-- |
| pid | pid | None |
| uid | uid | None |
| type | crash\_type | The event types are different. In FaultLogger, **type** is a fault type enumeration. In HiAppEvent, **crash\_type** is a string. |
| timestamp | time | None |
| module | bundle\_name | None |
| fullLog | external\_log | **fullLog** indicates the fault log content. **external\_log** indicates the application sandbox path of the fault log file. You can access the file to obtain the fault log content. |
| reason | **Reason** field in the **external\_log** file | None |
| summary | Part of the\*\* external\_log\*\* file | The **summary** of **CPP\_CRASH** corresponds to the **Fault thread info** field in the **external\_log** file. The **summary** of **JS\_CRASH** corresponds to the **Error name**, **Error message**, **Stacktrace**, and **HybridStack** fields in the **external\_log** file. |

Both [FaultLogger.query (using callback)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloggerquery9) and [FaultLogger.query (using promise)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-faultlogger#faultloggerquery9-1) can use [hiAppEvent.addWatcher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent#hiappeventaddwatcher) to implement the same functionality.

For details about how to use HiAppEvent to subscribe to crash events (ArkTS), see [How to Develop](#how-to-develop) and [Checking Whether a Watcher Subscribes to Crash Events](#checking-whether-a-watcher-subscribes-to-crash-events).

#### Sample Code

-   [App exception handle](https://gitcode.com/HarmonyOS_Samples/exception-handling)
