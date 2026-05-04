# Subscribing to Address Sanitizer Events (C/C++)

#### **Available APIs**

For details about how to use the APIs (such as parameter restrictions and value ranges), see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

**Subscription APIs**

| **API** | **Description** |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher for the specified application events. |

#### **How to Develop**

The following describes how to subscribe an address sanitizer event for an array bounds write.

## Step 1: Creating a Project

1.  Obtain the **jsoncpp.cpp**, **json.h**, and **json-forwards.h** files by referring to **Using JsonCpp in your project** in the **README** file of [JsonCpp](https://github.com/open-source-parsers/jsoncpp).
    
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
    # Add \*\*libhiappevent\_ndk.z.so\*\* and \*\*libhilog\_ndk.z.so\*\* (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libhiappevent\_ndk.z.so)
    
4.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    #include "json/json.h"
    #include "hilog/log.h"
    #include "hiappevent/hiappevent.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    

## Step 2: Subscribing to Address Sanitizer Events

1.  Subscribe to system events.
    
    -   Watcher of the onReceive type:
        
        In the **napi\_init.cpp** file, define the methods related to the watcher of the **onReceive** type.
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcher;
        
        static void OnReceive(const char \*domain, const struct HiAppEvent\_AppEventGroup \*appEventGroups, uint32\_t groupLen) {
            for (int i = 0; i < groupLen; ++i) {
                for (int j = 0; j < appEventGroups\[i\].infoLen; ++j) {
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.domain=%{public}s", appEventGroups\[i\].appEventInfos\[j\].domain);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.name=%{public}s", appEventGroups\[i\].appEventInfos\[j\].name);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.eventType=%{public}d", appEventGroups\[i\].appEventInfos\[j\].type);
                    if (strcmp(appEventGroups\[i\].appEventInfos\[j\].domain, DOMAIN\_OS) == 0 &&
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_ADDRESS\_SANITIZER) == 0) {
                        Json::Value params;
                        Json::Reader reader(Json::Features::strictMode());
                        Json::FastWriter writer;
                        if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                            auto time = params\["time"\].asInt64();
                            auto bundleVersion = params\["bundle\_version"\].asString();
                            auto bundleName = params\["bundle\_name"\].asString();
                            auto pid = params\["pid"\].asInt();
                            auto uid = params\["uid"\].asInt();
                            auto type = params\["type"\].asString();
                            std::string logOverLimit = params\["log\_over\_limit"\].asBool() ? "true" : "false";
                            auto externalLog = writer.write(params\["external\_log"\]);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.type=%{public}s", type.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}s", logOverLimit.c\_str());
                        }
                    }
                }
            }
        }
        
        static napi\_value RegisterWatcher(napi\_env env, napi\_callback\_info info) {
            // Set the watcher name. The system identifies different watchers based on their names.
            systemEventWatcher = OH\_HiAppEvent\_CreateWatcher("onReceiverWatcher");
            // Set the event to subscribe to EVENT\_ADDRESS\_SANITIZER.
            const char \*names\[\] = {EVENT\_ADDRESS\_SANITIZER};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcher, OnReceive);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
    -   Watcher of the onTrigger type:
        
        In the **napi\_init.cpp** file, define the methods related to the watcher of the **OnTrigger** type.
        
        // Define a variable to cache the pointer to the created watcher.
        static HiAppEvent\_Watcher \*systemEventWatcher;
        
        // Implement the callback function used to return the listened events. The content pointed by the events pointer is valid only in this function.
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
                    if (domain ==  DOMAIN\_OS && name == EVENT\_ADDRESS\_SANITIZER) {
                        auto time = eventInfo\["time"\].asInt64();
                        auto bundleVersion = eventInfo\["bundle\_version"\].asString();
                        auto bundleName = eventInfo\["bundle\_name"\].asString();
                        auto pid = eventInfo\["pid"\].asInt();
                        auto uid = eventInfo\["uid"\].asInt();
                        auto asanType = eventInfo\["type"\].asString();
                        auto externalLog = writer.write(eventInfo\["external\_log"\]);
                        std::string logOverLimit = eventInfo\["log\_over\_limit"\].asBool() ? "true" : "false";
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.crash\_type=%{public}s", asanType.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}s", logOverLimit.c\_str());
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
            // Set the event to subscribe to EVENT\_ADDRESS\_SANITIZER.
            const char \*names\[\] = {EVENT\_ADDRESS\_SANITIZER};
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
        

## Step 3: Constructing an Address Sanitizer Error

1.  In the **napi\_init.cpp** file, define a **Test** method to perform out-of-bounds access on an integer array.
    
    static napi\_value Test(napi\_env env, napi\_callback\_info info)
    {
        int a\[10\];
        a\[10\] = 1;
        return {};
    }
    
2.  In the **napi\_init.cpp** file, register **RegisterWatcher** and **Test** as ArkTS APIs.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "registerWatcher", nullptr, RegisterWatcher, nullptr, nullptr, nullptr, napi\_default, nullptr },
            { "test", nullptr, Test, nullptr, nullptr, nullptr, napi\_default, nullptr}
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    In the **index.d.ts** file, define the ArkTS API.
    
    export const registerWatcher: () => void;
    export const test: () => void;
    
3.  In the **EntryAbility.ets** file, add the following API to **onCreate()**.
    
    // Import the dependent module.
    import testNapi from 'libentry.so';
    
    // Add the interface invocation to onCreate().
    // Register the system event watcher at startup.
    testNapi.registerWatcher();
    
4.  In the **entry > src > main > ets > pages > Index.ets** file, add a button to trigger an address sanitizer event.
    
    import testNapi from 'libentry.so';
    
    @Entry
    @Component
    struct Index {
      build() {
        Row() {
          Column() {
            Button("address-sanitizer").onClick(() => {
              testNapi.test();
            })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
5.  In DevEco Studio, choose **entry**, click **Edit Configurations**, click **Diagnostics**, select **Address Sanitizer**, and click **OK**. Click the **Run** button to run the project. Then, click the **address-sanitizer** button to trigger an address sanitizer event. The application crashes. After restarting the application, you can view the following event information in the **Log** window.
    
    HiAppEvent eventInfo.domain=OS
    HiAppEvent eventInfo.name=ADDRESS\_SANITIZER
    HiAppEvent eventInfo.eventType=1
    HiAppEvent eventInfo.params.time=1713148093326
    HiAppEvent eventInfo.params.bundle\_version=1.0.0
    HiAppEvent eventInfo.params.bundle\_name=com.example.myapplication
    HiAppEvent eventInfo.params.pid=3378
    HiAppEvent eventInfo.params.uid=20020140
    HiAppEvent eventInfo.params.type="stack-buffer-overflow"
    HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/ADDRESS\_SANITIZER\_1713148093326\_3378.log"\]
    HiAppEvent eventInfo.params.log\_over\_limit=false
    

## Step 4: Destroying an Event Observer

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
