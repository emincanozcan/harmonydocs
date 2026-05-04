# Subscribing to Task Execution Timeout Events (C/C++)

#### Overview

This topic describes how to use the C/C++ APIs provided by HiAppEvent to subscribe to task execution timeout events. For details about the parameter restrictions and value ranges, see [hiappevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hiappevent-h).

#### Available APIs

| API | Description |
| :-- | :-- |
| int OH\_HiAppEvent\_AddWatcher(HiAppEvent\_Watcher \*watcher) | Adds a watcher to listen for application events. |
| int OH\_HiAppEvent\_RemoveWatcher(HiAppEvent\_Watcher \*watcher) | Removes a watcher for the specified application events. |

#### How to Develop

## Adding an Event Watcher

The following describes how to subscribe to the freeze event triggered by a button click.

1.  Obtain the **jsoncpp** file on which the sample project depends. Click [HiAppEvent Sample Project EventSub](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/PerformanceAnalysisKit/HiAppEvent/EventSub) and **click Download the directory** to download the EventSub project file.
    
2.  Create a native C++ project. Copy the **jsoncpp** library file (**entry/libs** and **entry/src/main/cpp/thirdparty**) from the decompressed **EventSub** folder to the new project. The directory structure is as follows:
    
    entry:
      libs:    // Folder for storing the third-party library associated with jsoncpp.
      src:
        main:
          cpp:
            thirdparty:
              jsoncpp:    // Folder for storing the third-party library associated with jsoncpp.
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
    
    The source code corresponding to the **jsoncpp** library file in this sample project is derived from [the third-party open-source library JsonCpp](https://github.com/open-source-parsers/jsoncpp/archive/refs/tags/1.9.6.tar.gz)
    
3.  In the **CMakeLists.txt** file, add the required source files and dynamic libraries.
    
    add\_library(entry SHARED napi\_init.cpp)
    # Add \*\*libhiappevent\_ndk.z.so\*\*, \*\*libhilog\_ndk.z.so\*\* (log output), and \*\*libohhicollie.so\*\* (HiCollie detection).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libohhicollie.so libhiappevent\_ndk.z.so)
    
    set(GZ\_FILE "${CMAKE\_CURRENT\_SOURCE\_DIR}/thirdparty/jsoncpp/src/jsoncpp-1.9.6.tar.gz")
    set(DEST\_DIR "${CMAKE\_CURRENT\_SOURCE\_DIR}/../../../build")
    # Check whether the entry/build directory exists.
    execute\_process(COMMAND ${CMAKE\_COMMAND} -E make\_directory ${DEST\_DIR})
    # Decompress jsoncpp-1.9.6.tar.gz to entry/build to obtain the directory of the jsoncpp header file.
    execute\_process(COMMAND tar -xzf ${GZ\_FILE} -C ${DEST\_DIR}
        WORKING\_DIRECTORY ${DEST\_DIR})
    
    # Add the third-party library libjsoncpp.so (used to parse JSON strings in subscription events).
    target\_link\_libraries(entry PRIVATE ${CMAKE\_CURRENT\_SOURCE\_DIR}/thirdparty/jsoncpp/${OHOS\_ARCH}/lib/libjsoncpp.so)
    target\_include\_directories(entry PRIVATE ${DEST\_DIR}/jsoncpp-1.9.6/include/json)
    
4.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    // Adapt the path for referencing json.h based on the location of the third-party library jsoncpp in the project.
    #include "../../../build/jsoncpp-1.9.6/include/json/json.h"
    #include "hiappevent/hiappevent.h"
    #include "hilog/log.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
5.  Subscribe to system events.
    
    -   Watcher of the **onReceive** type.
    
    In the **napi\_init.cpp** file, define the functions related to the watcher of the **onReceive** type.
    
    // Define a variable to cache the pointer to the created watcher.
    static HiAppEvent\_Watcher \*appHicollieWatcherR;
    
    static void OnReceiveAppHicollie(const struct HiAppEvent\_AppEventGroup \*appEventGroups, int i, int j)
    {
        if (strcmp(appEventGroups\[i\].appEventInfos\[j\].domain, DOMAIN\_OS) == 0 &&
            strcmp(appEventGroups\[i\].appEventInfos\[j\].name, EVENT\_APP\_HICOLLIE) == 0) {
            Json::Value params;
            Json::Reader reader(Json::Features::strictMode());
            Json::FastWriter writer;
            if (reader.parse(appEventGroups\[i\].appEventInfos\[j\].params, params)) {
                auto time = params\["time"\].asInt64();
                auto foreground = params\["foreground"\].asBool();
                auto bundleVersion = params\["bundle\_version"\].asString();
                auto processName = params\["process\_name"\].asString();
                auto pid = params\["pid"\].asInt();
                auto uid = params\["uid"\].asInt();
                auto uuid = params\["uuid"\].asString();
                auto exception = writer.write(params\["exception"\]);
                auto hilogSize = params\["hilog"\].size();
                auto peerBindSize =  params\["peer\_binder"\].size();
                auto memory =  writer.write(params\["memory"\]);
                auto externalLog = writer.write(params\["external\_log"\]);
                auto logOverLimit = params\["log\_over\_limit"\].asBool();
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d", foreground);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s",
                    bundleVersion.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_name=%{public}s", processName.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s", uuid.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s", exception.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d", hilogSize);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.peer\_binder.size=%{public}d", peerBindSize);
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s", externalLog.c\_str());
                OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d", logOverLimit);
            }
        }
    }
    
    static void AppHicollieOnReceive(const char \*domain, const struct HiAppEvent\_AppEventGroup \*appEventGroups,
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
                OnReceiveAppHicollie(appEventGroups, i, j);
            }
        }
    }
    
    static napi\_value RegisterAppHicollieWatcherR(napi\_env env, napi\_callback\_info info)
    {
        // Set the watcher name. The system identifies different watchers based on their names.
        appHicollieWatcherR = OH\_HiAppEvent\_CreateWatcher("appHicollieWatcherR");
        // Set the event to watch to EVENT\_APP\_HICOLLIE.
        const char \*names\[\] = {EVENT\_APP\_HICOLLIE};
        // Add the events to watch, for example, system events.
        OH\_HiAppEvent\_SetAppEventFilter(appHicollieWatcherR, DOMAIN\_OS, 0, names, 1);
        // Set the implemented callback. After receiving the event, the watcher immediately triggers the OnReceive callback.
        OH\_HiAppEvent\_SetWatcherOnReceive(appHicollieWatcherR, AppHicollieOnReceive);
        // Add a watcher to listen for the specified event.
        OH\_HiAppEvent\_AddWatcher(appHicollieWatcherR);
        return {};
    }
    
    -   Watcher of the **onTrigger** type:
    
    In the **napi\_init.cpp** file, define the functions related to the watcher of the **OnTrigger** type.
    
    // Define a variable to cache the pointer to the created watcher.
    static HiAppEvent\_Watcher \*appHicollieWatcherT;
    
    // Implement the callback function used to return the listened events. The content pointed to by the events pointer is valid only in this function.
    static void AppHicollieOnTake(const char \*const \*events, uint32\_t eventLen)
    {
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
                if (domain ==  DOMAIN\_OS && name == EVENT\_APP\_HICOLLIE) {
                    auto time = eventInfo\["time"\].asInt64();
                    auto foreground = eventInfo\["foreground"\].asBool();
                    auto bundleVersion = eventInfo\["bundle\_version"\].asString();
                    auto processName = eventInfo\["process\_name"\].asString();
                    auto pid = eventInfo\["pid"\].asInt();
                    auto uid = eventInfo\["uid"\].asInt();
                    auto uuid = eventInfo\["uuid"\].asString();
                    auto exception = writer.write(eventInfo\["exception"\]);
                    auto hilogSize = eventInfo\["hilog"\].size();
                    auto peerBindSize =  eventInfo\["peer\_binder"\].size();
                    auto memory =  writer.write(eventInfo\["memory"\]);
                    auto externalLog = writer.write(eventInfo\["external\_log"\]);
                    auto logOverLimit = eventInfo\["log\_over\_limit"\].asBool();
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.time=%{public}lld", time);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.foreground=%{public}d", foreground);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.bundle\_version=%{public}s",
                        bundleVersion.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.process\_name=%{public}s",
                        processName.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.pid=%{public}d", pid);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uid=%{public}d", uid);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.uuid=%{public}s", uuid.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.exception=%{public}s", exception.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.hilog.size=%{public}d", hilogSize);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.peer\_binder.size=%{public}d", peerBindSize);
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.memory=%{public}s", memory.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.external\_log=%{public}s",
                        externalLog.c\_str());
                    OH\_LOG\_INFO(LogType::LOG\_APP, "HiAppEvent eventInfo.params.log\_over\_limit=%{public}d", logOverLimit);
                }
            }
        }
    }
    
    // Implement the subscription callback function to apply custom processing to the obtained event logging data.
    static void AppHicollieOnTrigger(int row, int size)
    {
        // After the callback is received, obtain the specified number of received events.
        OH\_HiAppEvent\_TakeWatcherData(appHicollieWatcherT, row, AppHicollieOnTake);
    }
    
    static napi\_value RegisterAppHicollieWatcherT(napi\_env env, napi\_callback\_info info)
    {
        // Set the watcher name. The system identifies different watchers based on their names.
        appHicollieWatcherT = OH\_HiAppEvent\_CreateWatcher("appHicollieWatcherT");
        // Set the event to watch to EVENT\_APP\_HICOLLIE.
        const char \*names\[\] = {EVENT\_APP\_HICOLLIE};
        // Add the events to watch, for example, system events.
        OH\_HiAppEvent\_SetAppEventFilter(appHicollieWatcherT, DOMAIN\_OS, 0, names, 1);
        // Set the implemented callback function. The callback function will be triggered when the conditions set by OH\_HiAppEvent\_SetTriggerCondition are met.
        OH\_HiAppEvent\_SetWatcherOnTrigger(appHicollieWatcherT, AppHicollieOnTrigger);
        // Set the conditions for triggering the subscription callback. For example, trigger this onTrigger callback when the number of new event logs is 1.
        OH\_HiAppEvent\_SetTriggerCondition(appHicollieWatcherT, 1, 0, 0);
        // Add a watcher to listen for the specified event.
        OH\_HiAppEvent\_AddWatcher(appHicollieWatcherT);
        return {};
    }
    
6.  Add the **TestHiCollieTimerNdk** function.
    
    In the **napi\_init.cpp** file, add the **TestHiCollieTimerNdk** function to construct a task execution timeout event.
    
    #include <unistd.h>
    #include "hicollie/hicollie.h"
    
    // Define the callback.
    void CallBack(void\*)
    {
        OH\_LOG\_INFO(LogType::LOG\_APP, "HiCollieTimerNdk CallBack");  // Logs are printed in the callback.
    }
    
    static napi\_value TestHiCollieTimerNdk(napi\_env env, napi\_callback\_info info)
    {
        int id;
        // Set HiCollieTimer parameters (timer task name, timeout interval, callback, callback parameters, and behavior after timeout).
        HiCollie\_SetTimerParam param = {"testTimer", 1, CallBack, nullptr, HiCollie\_Flag::HICOLLIE\_FLAG\_LOG};
        HiCollie\_ErrorCode errorCode = OH\_HiCollie\_SetTimer(param, &id);  // Register a HiCollieTimer function to execute a one-off timeout detection task.
        if (errorCode == HICOLLIE\_SUCCESS) {  // The HiCollieTimer task is successfully registered.
            OH\_LOG\_INFO(LogType::LOG\_APP, "HiCollieTimer taskId: %{public}d", id); // Print the task ID.
            sleep (2); // Simulate a time-consuming function to block the thread for 2s.
            OH\_HiCollie\_CancelTimer (id); // Cancel the registered timer based on the ID.
        }
        return nullptr;
    }
    
7.  Register **RegisterWatcher** and **TestHiCollieTimerNdk** as ArkTS APIs.
    
    In the **napi\_init.cpp** file, register the **TestHiCollieTimerNdk**, **RegisterAppHicollieWatcherR**, and **RegisterAppHicollieWatcherR** methods as ArkTS APIs in the **desc\[\]** array of the **Init** function.
    
    // Register TestHiCollieTimerNdk as an ArkTS API.
    { "TestHiCollieTimerNdk", nullptr, TestHiCollieTimerNdk, nullptr, nullptr, nullptr, napi\_default, nullptr },
    
    { "RegisterAppHicollieWatcherR", nullptr, RegisterAppHicollieWatcherR, nullptr, nullptr, nullptr,
        napi\_default, nullptr },
    
    { "RegisterAppHicollieWatcherT", nullptr, RegisterAppHicollieWatcherT, nullptr, nullptr, nullptr,
        napi\_default, nullptr },
    
    In the **index.d.ts** file, define the ArkTS API.
    
    export const TestHiCollieTimerNdk: () => void;
    
    export const RegisterAppHicollieWatcherR: () => void;
    
    export const RegisterAppHicollieWatcherT: () => void;
    
8.  In the **EntryAbility.ets** file, add the following API to **onCreate()**.
    
    import testNapi from 'libentry.so';
    
    // Add an API in onCreate() to register the system event watcher R during startup.
    testNapi.RegisterAppHicollieWatcherR();
    
    // Add an API in onCreate() to register the system event watcher T during startup.
    testNapi.RegisterAppHicollieWatcherT();
    
9.  In the **Index.ets** file, add a button to trigger the task execution timeout event.
    
    import testNapi from 'libentry.so';
    
    Add a button on the **Index** page to trigger the **TestHiCollieTimerNdk** method.
    
    // Add a click event to trigger the TestHiCollieTimerNdk method.
    Button('TestHiCollieTimerNdk')
      .type(ButtonType.Capsule)
      .margin({
        top: 20
      })
      .backgroundColor('#0D9FFB')
      .width('80%')
      .height('5%')
      .onClick(() => {
        testNapi.TestHiCollieTimerNdk();
      })
    
10.  In DevEco Studio, click the **Run** button to run the project. Then, click the **TestHiCollieTimerNdk** button to trigger a task execution timeout event.
     

## Verifying the Subscription

The application crashes. After restarting the application, you can view the following event information in the **Log** window.

HiAppEvent eventInfo.domain=OS
HiAppEvent eventInfo.name=APP\_HICOLLIE
HiAppEvent eventInfo.eventType=1
HiAppEvent eventInfo.params.time=1740993639620
HiAppEvent eventInfo.params.foreground=1
HiAppEvent eventInfo.params.bundle\_version=1.0.0
HiAppEvent eventInfo.params.process\_name=com.example.myapplication
HiAppEvent eventInfo.params.pid=26251
HiAppEvent eventInfo.params.uid=20020172
HiAppEvent eventInfo.params.uuid=4e5d7d0e18f5d6d84cf4f0c9e80d66d0b646c1cc2343d3595f07abb0d3547feb
HiAppEvent eventInfo.params.exception={"message":"","name":"APP\_HICOLLIE"}
HiAppEvent eventInfo.params.hilog.size=77
HiAppEvent eventInfo.params.peer\_binder.size=18
HiAppEvent eventInfo.params.memory={"pss":0,"rss":124668,"sys\_avail\_mem":2220032,"sys\_free\_mem":526680,"sys\_total\_mem":11692576,"vss":4238700}
HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/hiappevent/APP\_HICOLLIE\_1740993644458\_26215.log"\]
HiAppEvent eventInfo.params.log\_over\_limit=0

## Removing and Destroying an Event Watcher

1.  Remove the event watcher.
    
    static napi\_value RemoveWatcher(napi\_env env, napi\_callback\_info info)
    {
        // Remove the watcher.
        // ···
        OH\_HiAppEvent\_RemoveWatcher(appHicollieWatcherR);
        OH\_HiAppEvent\_RemoveWatcher(appHicollieWatcherT);
        // ···
        return {};
    }
    
2.  Destroy the event watcher.
    
    static napi\_value DestroyWatcher(napi\_env env, napi\_callback\_info info)
    {
        // Destroy the created watcher and set eventWatcher to nullptr.
        // ···
        OH\_HiAppEvent\_DestroyWatcher(appHicollieWatcherR);
        OH\_HiAppEvent\_DestroyWatcher(appHicollieWatcherT);
        appHicollieWatcherR = nullptr;
        appHicollieWatcherT = nullptr;
        // ···
        return {};
    }
