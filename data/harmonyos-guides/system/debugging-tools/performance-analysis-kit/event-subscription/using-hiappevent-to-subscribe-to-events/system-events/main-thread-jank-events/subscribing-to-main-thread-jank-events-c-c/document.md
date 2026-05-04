# Subscribing to Main Thread Jank Events (C/C++)

#### Overview

This topic describes how to use the C/C++ APIs provided by HiAppEvent to subscribe to main thread jank events. For details about the parameter restrictions and value ranges, see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

#### Available APIs

| API | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

1.  Obtain the **jsoncpp** file on which the sample project depends. Specifically, download the source code package from [JsonCpp](https://github.com/open-source-parsers/jsoncpp) and obtain the **jsoncpp.cpp**, **json.h**, and **json-forwards.h** files by following the procedure described in **Amalgamated source** in the **README** file.
    
2.  Create a native C++ project and import the preceding files to the project. The directory structure is as follows:
    
    entry:
      src:
        main:
          cpp:
            json:
              - json.h
              - json-forwards.h
            types:
              libentry:
                - index.d.ts
            - CMakeLists.txt
            - jsoncpp.cpp
            - napi\_init.cpp
          ets:
            entryability:
              - EntryAbility.ets
            pages:
              - Index.ets
    
3.  In the **CMakeLists.txt** file, add the source file and dynamic libraries.
    
    \# Add the jsoncpp.cpp file, which is used to parse the JSON strings in the subscription events.
    add\_library(entry SHARED napi\_init.cpp jsoncpp.cpp)
    # Add libhiappevent\_ndk.z.so and libhilog\_ndk.z.so (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libhiappevent\_ndk.z.so)
    
4.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    #include "json/json.h"
    #include "hilog/log.h"
    #include "hiappevent/hiappevent.h"
    #include "hiappevent/hiappevent\_event.h"
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
5.  Subscribe to system events.
    
    -   Watcher of the **onReceive** type.
        
        In the **napi\_init.cpp** file, define the methods related to the watcher of the **onReceive** type.
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcher;
        
        static void OnReceive(const char \*domain, const struct HiAppEvent\_AppEventGroup \*appEventGroups, uint32\_t groupLen) {
            for (int i = 0; i < groupLen; ++i) {
                for (int j = 0; j < appEventGroups\[i\].infoLen; ++j) {
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s",
                                appEventGroups\[i\].appEventInfos\[j\].domain);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s",
                                appEventGroups\[i\].appEventInfos\[j\].name);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d",
                                appEventGroups\[i\].appEventInfos\[j\].type);
                    if (strcmp(appEventGroups\[i\].appEventInfos\[j\].domain, DOMAIN\_OS) == 0 &&
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_MAIN\_THREAD\_JANK) == 0) {
                        Json::Value params;
                        Json::Reader reader(Json::Features::strictMode());
                        Json::FastWriter writer;
                        if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                            auto time = params\["time"\].asInt64();
                            auto pid = params\["pid"\].asInt();
                            auto uid = params\["uid"\].asInt();
                            auto bundleName = params\["bundle\_name"\].asString();
                            auto bundleVersion = params\["bundle\_version"\].asString();
                            auto beginTime = params\["begin\_time"\].asInt64();
                            auto endTime = params\["end\_time"\].asInt64();
                            auto externalLog = writer.write(params\["external\_log"\]);
                            auto logOverLimit = params\["logOverLimit"\].asBool();
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s",
                                        bundleName.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s",
                                        bundleVersion.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.begin\_time=%{public}lld", beginTime);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.end\_time=%{public}lld", endTime);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d",
                                        logOverLimit);
                        }
                    }
                }
            }
        }
        
        static napi\_value RegisterWatcher(napi\_env env, napi\_callback\_info info) {
            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent RegisterWatcher");
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcher = OH\_HiAppEvent\_CreateWatcher("onReceiverWatcher");
            // Set the event to subscribe to EVENT\_MAIN\_THREAD\_JANK.
            const char \*names\[\] = {EVENT\_MAIN\_THREAD\_JANK};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcher, OnReceive);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
6.  Register **RegisterWatcher** as an ArkTS API.
    
    In the **napi\_init.cpp** file, register **RegisterWatcher** as an ArkTS API.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "registerWatcher", nullptr, RegisterWatcher, nullptr, nullptr, nullptr, napi\_default, nullptr }
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    In the **index.d.ts** file, define the ArkTS API.
    
    export const registerWatcher: () => void;
    
7.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, add the following API call to **onCreate()**.
    
    // Import the dependent module.
    import testNapi from 'libentry.so';
    
    // Add the interface invocation to onCreate().
    // Register the system event watcher at startup.
    testNapi.registerWatcher();
    
8.  In the **entry/src/main/ets/pages/index.ets** file, add a button and simulate a main thread jank event in the **onClick** function. The sample code is as follows:
    
       Button("timeOut350")
       .fontSize(50)
       .fontWeight(FontWeight.Bold)
       .onClick(() => {
           let t = Date.now();
           while (Date.now() - t <= 350) {}
       })
    
9.  In DevEco Studio, click the **Run** button to run the application project. Click the **timeOut350** button twice or three times consecutively to trigger a main thread jank event.
    

## Verifying the Subscription

1.  After the main thread jank event is reported, you can view the following event information in the **Log** window.
    
      HiAppEvent eventInfo.domain=OS
      HiAppEvent eventInfo.name=MAIN\_THREAD\_JANK
      HiAppEvent eventInfo.eventType=1
      HiAppEvent eventInfo.params.time=1717597063727
      HiAppEvent eventInfo.params.pid=45572
      HiAppEvent eventInfo.params.uid=20020151
      HiAppEvent eventInfo.params.bundle\_name=com.example.nativemainthread
      HiAppEvent eventInfo.params.bundle\_version=1.0.0
      HiAppEvent eventInfo.params.begin\_time=1717597063225
      HiAppEvent eventInfo.params.end\_time=1717597063727
      HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/watchdog/MAIN\_THREAD\_JANK\_20240613221239\_45572.txt"\]
      HiAppEvent eventInfo.params.log\_over\_limit=0
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/U4wVT0-NR9SdaEkM2fc67w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EA845974B826848A94AD85B6E4D69968E51AD173A6F8F73B091ED96FD156D0F1)
    
    For details about the main thread jank event specifications, see [main thread jank event detection principles](../../../../../fault-detection/task-timeout-detection/document.md#detection-principles) and [main thread jank event log specifications](../../../../../fault-detection/task-timeout-detection/document.md#log-specifications).
    

## Removing and Destroying an Event Watcher

1.  Remove the event watcher.
    
    static napi\_value RemoveWatcher(napi\_env env, napi\_callback\_info info) {
        // Remove the watcher.
        OH\_HiAppEvent\_RemoveWatcher(systemEventWatcher);
        return {};
    }
    
2.  Destroy the event watcher.
    
    static napi\_value DestroyWatcher(napi\_env env, napi\_callback\_info info) {
        // Destroy the created watcher and set systemEventWatcher to nullptr.
        OH\_HiAppEvent\_DestroyWatcher(systemEventWatcher);
        systemEventWatcher = nullptr;
        return {};
    }
