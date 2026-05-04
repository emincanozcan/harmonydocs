# Subscribing to Application Killed Events (C/C++)

#### Event Specifications

For details, see [Application Killed Event Overview](../application-killed-event-overview/document.md).

#### Available APIs

For details about how to use the APIs (such as parameter usage restrictions and value ranges), see [HiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

**Subscription APIs**

| Name | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher for the specified application events. |

#### How to Develop

1.  Create a native C++ project and import the **jsoncpp** file to the project. The directory structure is as follows:
    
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
    
2.  In the **CMakeLists.txt** file, add the source file and dynamic libraries.
    
    \# Add the \*\*jsoncpp.cpp\*\* file, which is used to parse the JSON strings in the subscription events.
    add\_library(entry SHARED napi\_init.cpp jsoncpp.cpp)
    # Add \*\*libhiappevent\_ndk.z.so\*\* and \*\*libhilog\_ndk.z.so\*\* (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libhiappevent\_ndk.z.so)
    
3.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    #include "json/json.h"
    #include "hilog/log.h"
    #include "hiappevent/hiappevent.h"
    #include "hiappevent/hiappevent\_event.h"
    #include <thread>
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
4.  Subscribe to system events.
    
    -   Watcher of the **onReceive** type.
        
        In the **napi\_init.cpp** file, define the methods related to the watcher of the **onReceive** type and add the native memory leak method.
        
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
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_APP\_KILLED) == 0) {
                        Json::Value params;
                        Json::Reader reader(Json::Features::strictMode());
                        Json::FastWriter writer;
                        if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                            auto time = params\["time"\].asInt64();
                            auto reason = params\["reason"\].asString();
                            auto foreground = params\["foreground"\].asString();
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.reason=%{public}s",
                                        reason.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}s",
                                        foreground.c\_str());
                        }
                    }
                }
            }
        }
        
        static napi\_value RegisterWatcher(napi\_env env, napi\_callback\_info info) {
            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent RegisterWatcher");
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcher = OH\_HiAppEvent\_CreateWatcher("onReceiverWatcher");
            // Set the event to watch to EVENT\_APP\_KILLED.
            const char \*names\[\] = {EVENT\_APP\_KILLED};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcher, OnReceive);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
5.  Implement the **Leak** API. (This API is used only for fault injection and self-verification and does not need to be integrated into the service logic.)
    
    static void NativeLeak()
    {
        constexpr int leak\_size\_per\_time = 500000;
        while (true) {
            char \*p = (char \*)malloc(leak\_size\_per\_time + 1);
            if (!p) {
                break;
            }
            memset(p, 'a', leak\_size\_per\_time);
            std::this\_thread::sleep\_for(std::chrono::milliseconds(10));
        }
    }
    
    static napi\_value Leak(napi\_env env, napi\_callback\_info info) {
     std::thread t1(NativeLeak);
     t1.detach();
        return {};
    }
    
6.  In the **napi\_init.cpp** file, register **RegisterWatcher** and **Leak** as ArkTS APIs.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "registerWatcher", nullptr, RegisterWatcher, nullptr, nullptr, nullptr, napi\_default, nullptr },
            { "leak", nullptr, Leak, nullptr, nullptr, nullptr, napi\_default, nullptr },
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    In the **index.d.ts** file, define the ArkTS API.
    
    export const registerWatcher: () => void;
    export const leak: () => void;
    
7.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, add the following interface invocation to **onCreate()**.
    
    // Import the dependent module.
    import testNapi from 'libentry.so';
    
    // Add the API to onCreate().
    // Register the system event watcher at startup.
    testNapi.registerWatcher();
    
    // Trigger a leak when the button is operated or started.
    testNapi.leak();
    
8.  Click the **Run** button in DevEco Studio to run the project. After the leak is triggered, wait for 2 to 3 minutes and the application exits.
    
9.  After the application is killed, open the application again. The killed event is reported, and the system calls **onReceive()**. You can view the following event information in the **Log** window.
    
      HiAppEvent eventInfo.domain=OS
      HiAppEvent eventInfo.name=APP\_KILLED
      HiAppEvent eventInfo.eventType=2
      HiAppEvent eventInfo.params.time=1717597063727
      HiAppEvent eventInfo.params.reason="RssThresholdKiller"
      HiAppEvent eventInfo.params.foreground=true
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/frR_Rc1XRLCC6gNy5IIE5Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062029Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0E16766784E9DC2652689B40F88B09BFA81D75D79BF6CC1705ACC9D764AE2180)
    
    For details about the error information, see [Application Killed Event Overview](../application-killed-event-overview/document.md#field-description).
    
10.  Remove the event watcher.
     
     static napi\_value RemoveWatcher(napi\_env env, napi\_callback\_info info) {
         // Remove the watcher.
         OH\_HiAppEvent\_RemoveWatcher(systemEventWatcher);
         return {};
     }
     
11.  Destroy the event watcher.
     
     static napi\_value DestroyWatcher(napi\_env env, napi\_callback\_info info) {
         // Destroy the created watcher and set systemEventWatcher to nullptr.
         OH\_HiAppEvent\_DestroyWatcher(systemEventWatcher);
         systemEventWatcher = nullptr;
         return {};
     }
