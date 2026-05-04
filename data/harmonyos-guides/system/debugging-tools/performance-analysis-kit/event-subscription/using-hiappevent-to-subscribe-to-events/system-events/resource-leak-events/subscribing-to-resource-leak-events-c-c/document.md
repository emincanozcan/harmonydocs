# Subscribing to Resource Leak Events (C/C++)

#### Available APIs

This topic describes how to use the C/C++ APIs provided by HiAppEvent to subscribe to resource leak events. For details about the parameter restrictions and value ranges, see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

**Subscription APIs**

| API | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher to unsubscribe from the application events. |

#### How to Develop

## Step 1: Creating a Project

1.  Obtain the **jsoncpp** file on which the sample project depends. Specifically, download the source code package from [JsonCpp](https://github.com/open-source-parsers/jsoncpp) and obtain the **jsoncpp.cpp**, **json.h**, and **json-forwards.h** files by following the procedure described in **Amalgamated source**.
    
    Create a native C++ project in DevEco Studio. The directory structure is as follows:
    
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
    
    \# Add the jsoncpp.cpp file, which is used to parse the JSON strings in the subscription events.
    add\_library(entry SHARED napi\_init.cpp jsoncpp.cpp)
    # Add libhiappevent\_ndk.z.so and libhilog\_ndk.z.so (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libhiappevent\_ndk.z.so)
    
3.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    #include "json/json.h"
    #include "hilog/log.h"
    #include "hiappevent/hiappevent.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    

## Step 2: Subscribing to a System Event

1.  Subscribe to system events.
    
    -   Watcher of the onReceive type:
        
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
                        strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_RESOURCE\_OVERLIMIT) == 0) {
                        Json::Value params;
                        Json::Reader reader(Json::Features::strictMode());
                        Json::FastWriter writer;
                        if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                            auto time = params\["time"\].asInt64();
                            auto pid = params\["pid"\].asInt();
                            auto uid = params\["uid"\].asInt();
                            auto resourceType = params\["resourceType"\].asString();
                            auto bundleName = params\["bundle\_name"\].asString();
                            auto bundleVersion = params\["bundle\_version"\].asString();
                            auto memory = writer.write(params\["memory"\]);
                            auto externalLog = writer.write(params\["external\_log"\]);
                            std::string logOverLimit = params\["log\_over\_limit"\].asBool() ? "true":"false";
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.resource\_type=%{public}s", resourceType.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                            OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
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
            // Set the event to watch to EVENT\_RESOURCE\_OVERLIMIT.
            const char \*names\[\] = {EVENT\_RESOURCE\_OVERLIMIT};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
            OH\_HiAppEvent\_SetWatcherOnReceive(systemEventWatcher, OnReceive);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
    -   Watcher of the onTrigger type:
        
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
                    if (domain ==  DOMAIN\_OS && name == EVENT\_RESOURCE\_OVERLIMIT) {
                        auto time = eventInfo\["time"\].asInt64();
                        auto pid = eventInfo\["pid"\].asInt();
                        auto uid = eventInfo\["uid"\].asInt();
                        auto resourceType = eventInfo\["resourceType"\].asString();
                        auto bundleName = eventInfo\["bundle\_name"\].asString();
                        auto bundleVersion = eventInfo\["bundle\_version"\].asString();
                        auto memory = writer.write(eventInfo\["memory"\]);
                        auto externalLog = writer.write(eventInfo\["external\_log"\]);
                        std::string logOverLimit = eventInfo\["log\_over\_limit"\].asBool() ? "true":"false";
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.resource\_type=%{public}s", resourceType.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_name=%{public}s", bundleName.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s", bundleVersion.c\_str());
                        OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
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
            // Set the event to watch to EVENT\_RESOURCE\_OVERLIMIT.
            const char \*names\[\] = {EVENT\_RESOURCE\_OVERLIMIT};
            // Add the events to watch, for example, system events.
            OH\_HiAppEvent\_SetAppEventFilter(systemEventWatcher, DOMAIN\_OS, 0, names, 1);
            // Set the implemented callback function. The callback function will be triggered when the conditions set by OH\_HiAppEvent\_SetTriggerCondition are met.
            OH\_HiAppEvent\_SetWatcherOnTrigger(systemEventWatcher, OnTrigger);
            // Set the conditions for triggering the subscription callback. For example, trigger this onTrigger callback when the number of new event logs is 2.
            OH\_HiAppEvent\_SetTriggerCondition(systemEventWatcher, 1, 0, 0);
            // Add a watcher to listen for the specified event.
            OH\_HiAppEvent\_AddWatcher(systemEventWatcher);
            return {};
        }
        
2.  Register **RegisterWatcher** as an ArkTS API.
    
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
    
3.  In the **EntryAbility.ets** file, add the following API to **onCreate()**.
    
    import testNapi from 'libentry.so'
    import hidebug from '@kit.PerformanceAnalysisKit'
    export default class EntryAbility extends UIAbility {
      onCreate(want, launchParam) {
        // Register the system event watcher at startup.
        testNapi.registerWatcher();
      }
    }
    

## Step 3: Triggering a Resource Leak Event

1.  In the **entry/src/main/ets/pages/index.ets** file, add the **memoryleak** button and construct a scenario for triggering a resource leak event in **onClick()**.
    
    In this case, use [hidebug.setAppResourceLimit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hidebug#hidebugsetappresourcelimit12) to set the memory limit to trigger a memory leak event, and enable **System resource leak log** in **Developer options**. (Restart the device to enable or disable this functionality.) The sample code is as follows:
    
    Button('pss leak')
        .type(ButtonType.Capsule)
        .margin({
          top: 20
        })
        .backgroundColor('#0D9FFB')
        .width('80%')
        .height('5%')
        .onClick(() => {
          // Set a simple resource leak scenario.
          hilog.info(0x0000, 'testTag', 'click pss leak button');
          testNapi.leakMB(3072);
        })
    
2.  Add the PSS leak-related content.
    
    Edit the **napi\_init.cpp** file.
    
    -   Add the following header files:
    
    #include <iostream>
    #include <fstream>
    #include <sstream>
    #include <thread>
    
    -   Define the PSS leak-related methods.
    
    // Read the PSS field in /proc/self/smaps\_rollup to calculate the PSS of the current process (unit: KB).
    static int GetCurrentProcessPss()
    {
        std::ifstream smapsFile("/proc/self/smaps\_rollup");
        if (!smapsFile.is\_open()) {
            std::cerr << "Failed to open /proc/self/smaps\_rollup" << std::endl;
            return 0;
        }
        std::string line;
        int totalPss = 0;
        while (std::getline(smapsFile, line)) {
            if (line.find("Pss:") == 0) {
                std::istringstream iss(line);
                std::string label;
                int pss;
                iss >> label >>pss;
                totalPss += pss;
            }
        }
        smapsFile.close();
        std::cout << "Current pss: " << totalPss << " KB\\r";
        std::cout.flush();
        return totalPss;
    }
    
    // Read the number of FDs of the current process.
    static int GetCurrentFd()
    {
        std::ifstream fdFile("/proc/self/fd\_num");
        if (!fdFile.is\_open()) {
            std::cerr << "Failed to open /proc/self/fd\_num" << std::endl;
            return 0;
        }
        std::string line;
        int totalPss = 0;
        std::getline(fdFile, line);
        fdFile.close();
        std::cout << "Current fd: " << line << std::endl;
        std::cout.flush();
        return std::stoi(line);
    }
    
    // Allocate memory of the specified size and write data (using 'a') to the memory to increase the native memory.
    static bool InjectNativeLeakMallocWithSize(int size, char \*p)
    {
        const size\_t maxSafe = 1073741824;
        if (size < 0 || size > maxSafe) {
            printf("InjectNativeLeakMallocWithSize invalid size\\n");
            return false;
        }
        p = (char \*) malloc(size + 1);
        if (!p) {
            printf("InjectNativeLeakMallocWithSize malloc failed\\n");
            return false;
        }
        void\* err = memset(p, 'a', size);
        if (err == nullptr) {
            printf("InjectNativeLeakMallocWithSize memset failed\\n");
            return false;
        }
        return true;
    }
    
    // Apply for or release memory cyclically so that the PSS of the process keeps approaching the target.
    static void InjectNativeLeakMallocUntil(int target)
    {
        constexpr int leakSizePerTime = 5000000;
        std::vector<char \*> mems;
        int curPss = GetCurrentProcessPss();
        while (curPss != 0) {
            char \*p = nullptr;
            if (curPss < target) {
                if (!InjectNativeLeakMallocWithSize(leakSizePerTime, p)) {
                    printf("InjectNativeLeakMallocUntil target = %d failed\\n", target);
                }
                mems.push\_back(p);
                std::cout << "Inject size: " << leakSizePerTime << ", currentSize: " << mems.size() << std::endl;
            } else {
                if (mems.size() > 0) {
                    char \*dst = mems\[0\];
                    mems.erase(mems.begin());
                    free(dst);
                }
                std::cout << "Free size: " << leakSizePerTime << ", currentSize: " << mems.size() << std::endl;
            }
            curPss = GetCurrentProcessPss();
        }
        std::cout << std::endl;
        printf("InjectNativeLeakMallocUntil target = %d success\\n", target);
    }
    
    // Start the InjectNativeLeakMallocUntil thread executed in the background to make the native memory usage close to leakSize.
    static void StartNativeLeak(int leakSize)
    {
        std::cout << "Start inject malloc until" << leakSize << "KB" << std::endl;
        std::thread t1(InjectNativeLeakMallocUntil, leakSize);
        t1.detach();
        std::cout << "Inject finished." << std::endl;
    }
    
    // N-API export method.
    static napi\_value LeakMB(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value args\[1\];
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        if (argc < 1) {
            napi\_throw\_type\_error(env, nullptr, "Expected 1 argument");
            return nullptr;
        }
        double x = 0;
        if (napi\_get\_value\_double(env, args\[0\], &x) != napi\_ok) {
            napi\_throw\_type\_error(env, nullptr, "Argument must be a number");
            return nullptr;
        }
        const size\_t kilobyte = 1024;
        StartNativeLeak(static\_cast<size\_t>(x \* kilobyte));
        napi\_value rtn;
        napi\_get\_undefined(env, &rtn);
        return rtn;
    }
    
    -   Perform the initialization.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            // ...
            { "leakMB", nullptr, LeakMB, nullptr, nullptr, nullptr, napi\_default, nullptr}
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    Edit the **Index.d.ts** file.
    
    -   Add the following type declaration:
    
    export const leakMB: (size: number) => void;
    
3.  Click the **Run** button in DevEco Studio to run the project. Click the **pss leak** button and wait for 15 to 30 minutes; the system will then report the memory leak event.
    
    For the same application, the resource leak event can be reported at most once within 24 hours. If the memory leak needs to be reported again within a shorter time, restart the device.
    
4.  After the memory leak event is reported, you can view the following event information in the **Log** window.
    
    08-07 03:53:35.314 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.domain=OS
    08-07 03:53:35.314 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.name=RESOURCE\_OVERLIMIT
    08-07 03:53:35.314 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.eventType=1
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.time=1502049167732
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.pid=1587
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.uid=20010043
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.resource\_type=pss\_memory
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.bundle\_name=com.example.myapplication
    08-07 03:53:35.349 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.bundle\_version=1.0.0
    08-07 03:53:35.350 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.memory={"pss":2100257,"rss":1352644,"sys\_avail\_mem":250272,"sys\_free\_mem":60004,"sys\_total\_mem":1992340,"vss":2462936}
    08-07 03:53:35.350 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_1725614572401\_6808.log","/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_1725614572412\_6808.log"\]
    08-07 03:53:35.350 1719-1738/? I A00000/testTag: HiAppEvent eventInfo.params.log\_over\_limit=false
    

## Step 4: Removing a Watcher

1.  Remove the event watcher.
    
    static napi\_value RemoveWatcher(napi\_env env, napi\_callback\_info info) {
        // Remove the watcher to unsubscribe from events.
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
