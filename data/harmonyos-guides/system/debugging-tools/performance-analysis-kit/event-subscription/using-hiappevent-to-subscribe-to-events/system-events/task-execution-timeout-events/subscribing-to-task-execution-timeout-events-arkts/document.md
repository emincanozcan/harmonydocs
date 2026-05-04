# Subscribing to Task Execution Timeout Events (ArkTS)

#### Overview

Since API version 21, the ArkTS APIs are supported to subscribe to task execution timeout events. This topic describes how to use the ArkTS APIs provided by HiAppEvent to subscribe to task execution timeout events. For details about the APIs (including parameter restrictions and value ranges), see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

#### Available APIs

| Name | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds a watcher to listen for application events. |
| removeWatcher(watcher: Watcher): void | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

To ensure that event callbacks can be successfully received in the development phase, you are advised to create a native C++ project, implement subscription in the ArkTS code, and use C++ code to construct fault injection to trigger task execution timeout events.

1.  Create a native C++ project. The directory structure is as follows:
    
    entry:
      src:
        main:
          cpp:
            types:
              libentry:
                - index.d.ts
            - CMakeLists.txt
            - napi\_init.cpp
          ets:
            entryability:
              - EntryAbility.ets
            pages:
              - Index.ets
    
2.  In the **CMakeLists.txt** file, add the source file and dynamic libraries.
    
    \# Add \*\*libhilog\_ndk.z.so\*\* (log output) and \*\*libohhicollie.so\*\* (HiCollie detection).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libohhicollie.so)
    
3.  In the **EntryAbility.ets** file, import the dependent modules. The sample code is as follows:
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
4.  Subscribe to system events. In the **EntryAbility.ets** file, add the subscription code to the **onCreate** function. The sample code is as follows:
    
    let watcher: hiAppEvent.Watcher = {
      // Set the watcher name. The system identifies different watchers based on their names.
      name: "watcher",
      // Add the system events to watch, for example, the task execution timeout event.
      appEventFilters: \[
        {
          domain: hiAppEvent.domain.OS,
          names: \[hiAppEvent.event.APP\_HICOLLIE\]
        }
      \],
      // Implement a callback for the registered system event so that you can apply custom processing to the event data obtained.
      onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
        hilog.info(0x0000, 'testTag', \`HiAppEvent onReceive: domain=${domain}\`);
        for (const eventGroup of appEventGroups) {
          hilog.info(0x0000, 'testTag', \`HiAppEvent eventName=${eventGroup.name}\`);
          for (const eventInfo of eventGroup.appEventInfos) {
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.domain=${eventInfo.domain}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.name=${eventInfo.name}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.eventType=${eventInfo.eventType}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.time=${eventInfo.params\['time'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.foreground=${eventInfo.params\['foreground'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_version=${eventInfo.params\['bundle\_version'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.process\_name=${eventInfo.params\['process\_name'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.pid=${eventInfo.params\['pid'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uid=${eventInfo.params\['uid'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uid=${eventInfo.params\['uuid'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.exception=${eventInfo.params\['exception'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.hilog.size=${eventInfo.params\['hilog'\].length}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.peer\_binder.size=${JSON.stringify(eventInfo.params\['peer\_binder'\].length)}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.memory=${eventInfo.params\['memory'\]}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.external\_log=${JSON.stringify(eventInfo.params\['external\_log'\])}\`);
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.log\_over\_limit=${eventInfo.params\['log\_over\_limit'\]}\`);
          }
        }
      }
     };
    hiAppEvent.addWatcher(watcher);
    
5.  Add the **TestHiCollieTimerNdk** function.
    
    In the **napi\_init.cpp** file, add the **TestHiCollieTimerNdk** function to construct a task execution timeout event.
    
    // Import the hicollie.h file.
    #include "napi/native\_api.h"
    #include "hicollie/hicollie.h"
    #include "hilog/log.h"
    #include <unistd.h>
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
    static napi\_value TestHiCollieTimerNdk(napi\_env env, napi\_callback\_info exports)
    {
        // Define the task execution timeout ID.
        int id;
        // Define the task timeout detection parameters. When a task times out for 1s, logs are generated.
        HiCollie\_SetTimerParam param = {"testTimer", 1, nullptr, nullptr, HiCollie\_Flag::HICOLLIE\_FLAG\_LOG};
        // Set the detection.
        HiCollie\_ErrorCode errorCode = OH\_HiCollie\_SetTimer(param, &id);
        if (errorCode == HICOLLIE\_SUCCESS) {
            OH\_LOG\_INFO(LogType::LOG\_APP, "Timer Id is %{public}d", id);
            // Construct a timeout interval of 2s.
            sleep(2);
            OH\_HiCollie\_CancelTimer(id);
        }
        return nullptr;
    }
    
6.  Register **TestHiCollieTimerNdk** as an ArkTS API.
    
    In the **napi\_init.cpp** file, register **TestHiCollieTimerNdk** as an ArkTS API.
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "TestHiCollieTimerNdk", nullptr, TestHiCollieTimerNdk, nullptr, nullptr, nullptr, napi\_default, nullptr }
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    EXTERN\_C\_END
    static napi\_module demoModule = {
        .nm\_version = 1,
        .nm\_flags = 0,
        .nm\_filename = nullptr,
        .nm\_register\_func = Init,
        .nm\_modname = "entry",
        .nm\_priv = ((void\*)0),
        .reserved = { 0 },
    };
    extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void)
    {
        napi\_module\_register(&demoModule);
    }
    
    In the **index.d.ts** file, define the ArkTS API.
    
    export const TestHiCollieTimerNdk: () => void;
    
7.  In the **Index.ets** file, add a button to trigger the task execution timeout event.
    
    import testNapi from 'libentry.so';
    
    @Entry
    @Component
    struct Index {
      @State message: string = 'Hello World';
    
      build() {
        Row() {
          Column() {
            Button("TestHiCollieTimerNdk")
              .fontSize(50)
              .fontWeight(FontWeight.Bold)
              .onClick(testNapi.TestHiCollieTimerNdk);  // Add a click event to trigger the TestHiCollieTimerNdk method.
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
8.  In DevEco Studio, click the **Run** button to run the project. Then, click the **TestHiCollieTimerNdk** button to trigger a task execution timeout event.
    

## Verifying the Subscription

After the project crashes and exits, restart it. You can view the system event data processing logs in the **Log** window.

HiAppEvent eventInfo.domain=OS
HiAppEvent eventInfo.name=APP\_HICOLLIE
HiAppEvent eventInfo.eventType=1
HiAppEvent eventInfo.params.time=1754914806680
HiAppEvent eventInfo.params.foreground=true
HiAppEvent eventInfo.params.bundle\_version=1.0.0
HiAppEvent eventInfo.params.process\_name=com.example.myapplication
HiAppEvent eventInfo.params.pid=20317
HiAppEvent eventInfo.params.uid=20020198
HiAppEvent eventInfo.params.uuid=4asd360e18f5d6d84cf4f0c9e80d66we5786c1cc2343d9632e07abb0d3552asd
HiAppEvent eventInfo.params.exception={"message":"","name":"APP\_HICOLLIE"}
HiAppEvent eventInfo.params.hilog.size=28
HiAppEvent eventInfo.params.peer\_binder.size=0
HiAppEvent eventInfo.params.memory={"pss":0,"rss":150748,"sys\_avail\_mem":5387264,"sys\_free\_mem":218902,"sys\_total\_mem":11679236,"vss":38306936}
HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/APP\_HICOLLIE\_1754914811140\_20317.log"\]
HiAppEvent eventInfo.params.log\_over\_limit=false

## Removing an Event Watcher

// Remove the event watcher to unsubscribe from events.
hiAppEvent.removeWatcher(watcher);
