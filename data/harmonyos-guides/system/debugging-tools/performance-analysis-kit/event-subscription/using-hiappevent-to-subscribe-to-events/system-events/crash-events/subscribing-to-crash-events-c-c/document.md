# Subscribing to Crash Events (C/C++)

#### Overview

The following describes how to subscribe to application crash events by using the C/C++ APIs provided by HiAppEvent. For details, see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/LcXWjPs-TaWjXz_Esr1SLw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B21FA1EBDFB8636002C9CFCF1AC81DD1EED261C5CE69BA990836169E23E3071)

Use the C/C++ APIs to subscribe to the **JsError** and **NativeCrash** events.

#### Available APIs

| API | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

After the application starts, add an event watcher before any service logic runs to ensure subscription to crash events. Otherwise, a crash may cause the application to exit, leaving the subscription uncompleted.

The following example describes how to subscribe to a crash event triggered by button clicking.

1.  Obtain the dependency **jsoncpp** of the sample project.
    
    Specifically, obtain the **jsoncpp.cpp**, **json.h**, and **json-forwards.h** files by referring to **Amalgamated source** in the **README** file of [JsonCpp](https://github.com/open-source-parsers/jsoncpp).
    
2.  Create a native C++ project and import the preceding files to the project. The directory structure is as follows:
    
    entry:
      src:
        main:
          cpp:
            - json:
                - json.h
                - json-forwards.h
            - types:
                libentry:
                  - index.d.ts
            - CMakeLists.txt
            - napi\_init.cpp
            - jsoncpp.cpp
          ets:
            - entryability:
                - EntryAbility.ets
            - pages:
                - Index.ets
    
3.  In the **CMakeLists.txt** file, add the source file and dynamic libraries.
    
    \# Add the \*\*jsoncpp.cpp\*\* file, which is used to parse the JSON strings in the subscription events.
    add\_library(entry SHARED napi\_init.cpp jsoncpp.cpp)
    # Add libhiappevent\_ndk.z.so and libhilog\_ndk.z.so (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libhiappevent\_ndk.z.so)
    
4.  In the **napi\_init.cpp** file, import the dependency files and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    #include "json/json.h"
    #include "hilog/log.h"
    #include "hiappevent/hiappevent.h"
    #include "hiappevent/hiappevent\_event.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
5.  Subscribe to system events.
    
    -   Watcher of the onReceive type:
        
        In the **napi\_init.cpp** file, define **onReceive()** as follows:
        
        static void OnReceiveCrashEvent(const char \*domain, const struct HiAppEvent\_AppEventGroup \*appEventGroups,
            uint32\_t groupLen)
        {
            for (int i = 0; i < groupLen; ++i) {
                for (int j = 0; j < appEventGroups\[i\].infoLen; ++j) {
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s",
                        appEventGroups\[i\].appEventInfos\[j\].domain);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s",
                        appEventGroups\[i\].appEventInfos\[j\].name);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d",
                        appEventGroups\[i\].appEventInfos\[j\].type);
                    if (strcmp(appEventGroups\[i\].appEventInfos\[j\].domain, DOMAIN\_OS) != 0 ||
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_APP\_CRASH) != 0) {
                        continue;
                    }
                    Json::Value params;
                    Json::Reader reader(Json::Features::strictMode());
                    Json::FastWriter writer;
                    if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld",
                            params\["time"\].asInt64());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.crash\_type=%{public}s",
                            params\["crash\_type"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d",
                            params\["foreground"\].asBool());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s",
                            params\["bundle\_version"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s",
                            params\["bundle\_name"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", params\["pid"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", params\["uid"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s",
                            params\["uuid"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s",
                            writer.write(params\["exception"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d",
                            params\["hilog"\].size());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_life\_time=%{public}d",
                            params\["process\_life\_time"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s",
                            writer.write(params\["memory"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s",
                            writer.write(params\["external\_log"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d",
                            params\["log\_over\_limit"\].asBool());
                    }
                }
            }
        }
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcherR;
        
        static napi\_value RegisterWatcherCrashEvent(napi\_env env, napi\_callback\_info info)
        {
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcherR = OH\_HiAppEvent\_CreateWatcher("AppCrashWatcherR");
            // Set the event name for subscription to EVENT\_APP\_CRASH (the crash event).
            const char \*names\[\] = {EVENT\_APP\_CRASH};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcherR, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceiveCrashEvent callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcherR, OnReceiveCrashEvent);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcherR);
            return {};
        }
        
    -   Watcher of the **onTrigger** type:
        
        Define **OnTrigger()** in the **napi\_init.cpp** file.
        
        // Implement the callback function used to return the listened events. The content pointed to by the events pointer is valid only in this function.
        static void OnTakeCrash(const char \*const \*events, uint32\_t eventLen)
        {
            Json::Reader reader(Json::Features::strictMode());
            Json::FastWriter writer;
            for (int i = 0; i < eventLen; ++i) {
                Json::Value eventInfo;
                if (reader.parse(events\[i\], eventInfo)) {
                    auto domain =  eventInfo\["domain\_"\].asString();
                    auto name = eventInfo\["name\_"\].asString();
                    auto type = eventInfo\["type\_"\].asInt();
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.WatcherType=OnTrigger");
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s", domain.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s", name.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d", type);
                    if (domain ==  DOMAIN\_OS && name == EVENT\_APP\_CRASH) {
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld",
                            eventInfo\["time"\].asInt64());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.crash\_type=%{public}s",
                            eventInfo\["crash\_type"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d",
                            eventInfo\["foreground"\].asBool());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s",
                            eventInfo\["bundle\_version"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s",
                            eventInfo\["bundle\_name"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", eventInfo\["pid"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", eventInfo\["uid"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s",
                            eventInfo\["uuid"\].asString().c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s",
                            writer.write(eventInfo\["exception"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d",
                            eventInfo\["hilog"\].size());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_life\_time=%{public}d",
                            eventInfo\["process\_life\_time"\].asInt());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s",
                            writer.write(eventInfo\["memory"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s",
                            writer.write(eventInfo\["external\_log"\]).c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d",
                            eventInfo\["log\_over\_limit"\].asBool());
                    }
                }
            }
        }
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcherT;
        
        // Implement the subscription callback function to apply custom processing to the obtained event logging data.
        static void OnTriggerCrash(int row, int size)
        {
            // After the callback is received, obtain the specified number of received events.
            OH\_HiAppEvent\_TakeWatcherData(systemEventWatcherT, row, OnTakeCrash);
        }
        
        static napi\_value RegisterWatcherClickCrash(napi\_env env, napi\_callback\_info info)
        {
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcherT = OH\_HiAppEvent\_CreateWatcher("AppCrashWatcherT");
            // Set the event to watch to EVENT\_APP\_CRASH.
            const char \*names\[\] = {EVENT\_APP\_CRASH};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcherT, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback function. The callback function will be triggered when the conditions set by OH\_HiAppEvent\_SetTriggerCondition are met.
            OH\_HiAppEvent\_SetWatcherOnTrigger(systemEventWatcherT, OnTriggerCrash);
            // Set the conditions for triggering the subscription callback. For example, trigger this OnTriggerCrash callback when the number of new event logs is 1.
            OH\_HiAppEvent\_SetTriggerCondition(systemEventWatcherT, 1, 0, 0);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcherT);
            return {};
        }
        
6.  Register **RegisterWatcher** as an ArkTS API.
    
    In the **napi\_init.cpp** file, register **RegisterWatcher** as an ArkTS API.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            // ···
            { "registerWatcherCrashEvent", nullptr, RegisterWatcherCrashEvent, nullptr, nullptr, nullptr, napi\_default,
                nullptr },
            { "registerWatcherClickCrash", nullptr, RegisterWatcherClickCrash, nullptr, nullptr, nullptr, napi\_default,
                nullptr },
            // ···
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    Define the ArkTS API in the **index.d.ts** file.
    
    export const registerWatcherClickCrash: () => void;
    export const registerWatcherCrashEvent: () => void;
    
7.  In the **EntryAbility.ets** file, add the following APIs to **onCreate()**.
    
    // Add the C API call in onCreate().
    // Register the crash event watcher at startup.
    testNapi.registerWatcherClickCrash();
    // Register the button click event watcher at startup.
    testNapi.registerWatcherCrashEvent();
    
8.  In the **Index.ets** file, add a button to trigger a crash event.
    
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
    
9.  Click **Run** to start the application project. Then, click the **JsError** button to trigger a crash event. The system generates crash logs and triggers the callback.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/gBLC5SoVTvWeNePu_JpMpQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7134D2AFB6337AF4F273035DDB90DCCCFFD8F8F42EC4CD8F0F22E7C73D87E1A0)

**JsError** triggers callback by collecting fault information in the process, which is fast. **NativeCrash** collects fault information outside the process. The average time is about 2 seconds, depending on the number of service threads and inter-process communication. After the crash event is subscribed, the fault information is reported asynchronously after the collection is complete, and the current service is not blocked.

## Verifying the Subscription

The callback time of a crash event varies depending on whether the crash exception is captured by the application proactively. You need to verify whether the crash event is subscribed to in different scenarios.

**Application not proactively captures crash events**

If the application does not proactively capture the crash exception, the application will exit after the system handles the crash. When the application restarts, HiAppEvent reports the crash event to the registered watcher to complete the callback.

Since API version 21, if the application fails to start or remains unstarted for a long time, you can delay the event notification by referring to [Using FaultLogExtensionAbility to Subscribe to Events](../../../../using-faultlogextensionability-to-subscribe-to-events/document.md).

**Application proactively captures crash events**

If the application proactively captures the crash exception, HiAppEvent will trigger the callback before the application exits. For example:

1.  The application does not exit during exception handling.
    
    When [errorManager.on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-errormanager#errormanageronerror) is used to capture the **JsError** crash event, a callback is triggered before the application exits. If the application registers the [crash signal](../../../../../fault-detection/crash-detection/c-crash-process-crash-detection/document.md#crash-signals) processing function but does not exit, the NativeCrash event triggers a callback before the application exits.
    
2.  If the exception handling takes a long time, the application exits with a delay.
    

In the development and debugging phase, after HiAppEvent reports a crash event and completes the callback, you can view the event information in the **HiLog** window of DevEco Studio.

HiAppEvent eventInfo.domain=OS
HiAppEvent eventInfo.name=APP\_CRASH
HiAppEvent eventInfo.eventType=1
HiAppEvent eventInfo.params.time=1503045716054
HiAppEvent eventInfo.params.crash\_type=JsError
HiAppEvent eventInfo.params.foreground=1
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
HiAppEvent eventInfo.params.log\_over\_limit=0

## Removing and Destroying an Event Watcher

1.  Remove the event watcher.
    
    static napi\_value RemoveWatcherCrash(napi\_env env, napi\_callback\_info info)
    {
        // Remove the watcher.
        OH\_HiAppEvent\_RemoveWatcher(systemEventWatcherR);
        OH\_HiAppEvent\_RemoveWatcher(systemEventWatcherT);
        return {};
    }
    
2.  Destroy the event watcher.
    
    static napi\_value DestroyWatcherCrash(napi\_env env, napi\_callback\_info info)
    {
        // Destroy the created watcher and set eventWatcher to nullptr.
        OH\_HiAppEvent\_DestroyWatcher(systemEventWatcherR);
        OH\_HiAppEvent\_DestroyWatcher(systemEventWatcherT);
        systemEventWatcherR = nullptr;
        systemEventWatcherT = nullptr;
        return {};
    }
