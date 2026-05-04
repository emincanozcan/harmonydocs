# Subscribing to Application Freeze Events (C/C++)

#### Overview

This topic describes how to subscribe to application freeze events by using the C/C++ APIs provided by HiAppEvent. For details about how to use the APIs (such as parameter restrictions and value ranges), see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

#### Available APIs

| API | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

The following walks you through on how to subscribe to the application freeze events.

1.  Obtain the **jsoncpp** file on which the sample project depends. Specifically, download the source code package from [JsonCpp](https://github.com/open-source-parsers/jsoncpp) and obtain the **jsoncpp.cpp**, **json.h**, and **json-forwards.h** files by following the procedure described in **Amalgamated source** in the **README** file.
    
2.  Create a native C++ project and import the **jsoncpp** file to the project. The directory structure is as follows:
    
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
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
5.  Subscribe to system events.
    
    -   Watcher of the **onReceive** type.
        
        In the **napi\_init.cpp** file, define the methods related to **onReceive()**.
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcher;
        
        static void OnReceive(const char \*domain, const struct HiAppEvent\_AppEventGroup \*appEventGroups, uint32\_t groupLen) {
            for (int i = 0; i < groupLen; ++i) {
                for (int j = 0; j < appEventGroups\[i\].infoLen; ++j) {
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s", appEventGroups\[i\].appEventInfos\[j\].domain);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s", appEventGroups\[i\].appEventInfos\[j\].name);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d", appEventGroups\[i\].appEventInfos\[j\].type);
                    if (strcmp(appEventGroups\[i\].appEventInfos\[j\].domain, DOMAIN\_OS) == 0 &&
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_APP\_FREEZE) == 0) {
                        Json::Value params;
                        Json::Reader reader(Json::Features::strictMode());
                        Json::FastWriter writer;
                        if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                            auto time = params\["time"\].asInt64();
                            auto foreground = params\["foreground"\].asBool();
                            auto bundleVersion = params\["bundle\_version"\].asString();
                            auto bundleName = params\["bundle\_name"\].asString();
                            auto processName = params\["process\_name"\].asString();
                            auto pid = params\["pid"\].asInt();
                            auto uid = params\["uid"\].asInt();
                            auto uuid = params\["uuid"\].asString();
                            auto exception = writer.write(params\["exception"\]);
                            auto hilogSize = params\["hilog"\].size();
                            auto handleSize = params\["event\_handler"\].size();
                            auto handleSize3s = params\["event\_handler\_size\_3s"\].asString();
                            auto handleSize6s = params\["event\_handler\_size\_6s"\].asString();
                            auto peerBindSize = params\["peer\_binder"\].size();
                            auto threadSize = params\["threads"\].size();
                            auto memory = writer.write(params\["memory"\]);
                            auto externalLog = writer.write(params\["external\_log"\]);
                            auto logOverLimit = params\["log\_over\_limit"\].asBool();
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d", foreground);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_name=%{public}s", processName.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s", uuid.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s", exception.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d", hilogSize);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler.size=%{public}d", handleSize);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler\_3s.size=%{public}s", handleSize3s.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler\_6s.size=%{public}s", handleSize6s.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.peer\_binder.size=%{public}d", peerBindSize);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.threads.size=%{public}d", threadSize);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d", logOverLimit);
                        }
                    }
                }
            }
        }
        
        static napi\_value RegisterWatcher(napi\_env env, napi\_callback\_info info) {
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcher = OH\_HiAppEvent\_CreateWatcher("onReceiverWatcher");
            // Set the event to watch to EVENT\_APP\_FREEZE.
            const char \*names\[\] = {EVENT\_APP\_FREEZE};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcher, OnReceive);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
    -   Watcher of the **onTrigger** type.
        
        In the **napi\_init.cpp** file, define the methods related to **OnTrigger()**.
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcher;
        
        // Implement the callback function used to return the listened events. The content pointed to by the events pointer is valid only in this function.
        static void OnTake(const char \*const \*events, uint32\_t eventLen) {
            Json::Reader reader(Json::Features::strictMode());
            Json::FastWriter writer;
            for (int i = 0; i < eventLen; ++i) {
                Json::Value eventInfo;
                if (reader.parse(events\[i\], eventInfo)) {
                    auto domain =  eventInfo\["domain\_"\].asString();
                    auto name = eventInfo\["name\_"\].asString();
                    auto type = eventInfo\["type\_"\].asInt();
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s", domain.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s", name.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d", type);
                    if (domain ==  DOMAIN\_OS && name == EVENT\_APP\_FREEZE) {
                        auto time = eventInfo\["time"\].asInt64();
                        auto foreground = eventInfo\["foreground"\].asBool();
                        auto bundleVersion = eventInfo\["bundle\_version"\].asString();
                        auto bundleName = eventInfo\["bundle\_name"\].asString();
                        auto processName = eventInfo\["process\_name"\].asString();
                        auto pid = eventInfo\["pid"\].asInt();
                        auto uid = eventInfo\["uid"\].asInt();
                        auto uuid = eventInfo\["uuid"\].asString();
                        auto exception = writer.write(eventInfo\["exception"\]);
                        auto hilogSize = eventInfo\["hilog"\].size();
                        auto handleSize =  eventInfo\["event\_handler"\].size();
                        auto handleSize3s =  eventInfo\["event\_handler\_size\_3s"\].asString();
                        auto handleSize6s =  eventInfo\["event\_handler\_size\_6s"\].asString();
                        auto peerBindSize =  eventInfo\["peer\_binder"\].size();
                        auto threadSize =  eventInfo\["threads"\].size();
                         auto memory =  writer.write(eventInfo\["memory"\]);
                        auto externalLog = writer.write(eventInfo\["external\_log"\]);
                        auto logOverLimit = eventInfo\["log\_over\_limit"\].asBool();
                        auto process\_life\_time = eventInfo\["process\_life\_time"\].asString();
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d", foreground);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_name=%{public}s", processName.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s", uuid.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s", exception.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d", hilogSize);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler.size=%{public}d", handleSize);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler\_3s.size=%{public}s", handleSize3s.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.event\_handler\_6s.size=%{public}s", handleSize6s.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.peer\_binder.size=%{public}d", peerBindSize);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.threads.size=%{public}d", threadSize);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d", logOverLimit);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_life\_time=%{public}s", process\_life\_time.c\_str());
                    }
                }
            }
        }
        
        // Implement the subscription callback function to apply custom processing to the obtained event logging data.
        static void OnTrigger(int row, int size) {
            // After the callback is received, obtain the specified number of received events.
            OH\_HiAppEvent\_TakeWatcherData(systemEventWatcher, row, OnTake);
        }
        
        static napi\_value RegisterWatcher(napi\_env env, napi\_callback\_info info) {
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcher = OH\_HiAppEvent\_CreateWatcher("onTriggerWatcher");
            // Set the event to watch to EVENT\_APP\_FREEZE.
            const char \*names\[\] = {EVENT\_APP\_FREEZE};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback function. The callback function will be triggered when the conditions set by OH\_HiAppEvent\_SetTriggerCondition are met.
            OH\_HiAppEvent\_SetWatcherOnTrigger(systemEventWatcher, OnTrigger);
            // Set the conditions for triggering the subscription callback. For example, trigger this onTrigger callback when the number of new event logs is 1.
            OH\_HiAppEvent\_SetTriggerCondition(systemEventWatcher, 1, 0, 0);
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
    
7.  In the **EntryAbility.ets** file, add the following API to **onCreate()**.
    
    // Import the dependent module.
    import testNapi from 'libentry.so'
    
    // Add the API to onCreate().
    // Register the system event watcher at startup.
    testNapi.registerWatcher();
    
8.  In the **Index.ets** file, add a button to trigger the freeze event.
    
    Button("appFreeze").onClick(() => {
      setTimeout(()=>{
        while(true) {}
      }, 1000)
    })
    
9.  In DevEco Studio, click the **Run** button to run the project. Then, click the **appfreeze** button to trigger an application freeze event.
    

## Verifying the Subscription

1.  The application crashes. After restarting the application, you can view the following event information in the **Log** window.
    
    HiAppEvent eventInfo.domain=OS
    HiAppEvent eventInfo.name=APP\_FREEZE
    HiAppEvent eventInfo.eventType=1
    HiAppEvent eventInfo.params.time=1502049167732
    HiAppEvent eventInfo.params.foreground=1
    HiAppEvent eventInfo.params.bundle\_version=1.0.0
    HiAppEvent eventInfo.params.bundle\_name=com.example.myapplication
    HiAppEvent eventInfo.params.process\_name=com.example.myapplication
    HiAppEvent eventInfo.params.pid=1587
    HiAppEvent eventInfo.params.uid=20010043
    HiAppEvent eventInfo.params.uuid=a78a23b20f3dd9730f18a5cfa2304deac1104ac4086755c4a59cf7c72d414e2e
    HiAppEvent eventInfo.params.exception={"message":"App main thread is not response!","name":"THREAD\_BLOCK\_6S"}
    HiAppEvent eventInfo.params.hilog.size=6
    HiAppEvent eventInfo.params.event\_handler.size=16
    HiAppEvent eventInfo.params.event\_handler\_3s.size=15
    HiAppEvent eventInfo.params.event\_handler\_6s.size=16
    HiAppEvent eventInfo.params.peer\_binder.size=0
    HiAppEvent eventInfo.params.threads.size=28
    HiAppEvent eventInfo.params.memory={"pss":0,"rss":0,"sys\_avail\_mem":1326520,"sys\_free\_mem":940588,"sys\_total\_mem":1992340,"vm\_heap\_total\_size":"9961472","vm\_heap\_used\_size":"7596424","vss":0}
    HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/APP\_FREEZE\_1502049185239\_1587.log"\]
    HiAppEvent eventInfo.params.log\_over\_limit=0
    HiAppEvent eventInfo.params.process\_life\_time=18
    
2.  If the application fails to start or remains unstarted for a long time, you can delay the event notification by referring to [Using FaultLogExtensionAbility to Subscribe to Events](../../../../using-faultlogextensionability-to-subscribe-to-events/document.md).
    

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
