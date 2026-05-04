# Using HiCollie to Detect Service Thread Stuck and Jank Events (C/C++)

#### Overview

[Application freeze (AppFreeze)](../../fault-detection/application-freeze-detection/document.md) means that an application does not respond to user operations (for example, clicking) for a specified period of time. This topic describes the capabilities provided by the HiCollie module for detecting service thread stuck and jank events and reporting stuck events.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/PeaBup-_QKyYPoihty1kyA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062030Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8BF64DE5250130015DE0B9F2259EFB0435F7F8698316B82F3EDD25CD968578F0)

Use related APIs in non-main threads.

#### Availability APIs

| API | Description |
| :-- | :-- |
| OH\_HiCollie\_Init\_StuckDetection | 
Registers a callback to periodically detect service thread stuck events.

By default, the **BUSSINESS\_THREAD\_BLOCK\_3S** event is reported when the thread is blocked for 3s and the **BUSSINESS\_THREAD\_BLOCK\_6S** event is reported when the thread is blocked for 6s.

 |
| OH\_HiCollie\_Init\_StuckDetectionWithTimeout | 

Registers a callback to periodically detect service thread stuck events.

You can set the interval for the stuck event detection. The value range is \[3, 15\], in seconds.

Note: This API is supported since API version 18.

 |
| OH\_HiCollie\_Init\_JankDetection | 

Registers a callback to detect service thread jank events.

To monitor service thread jank events, you can implement two callbacks as instrumentation functions, placing them before and after the service thread event.

 |
| OH\_HiCollie\_Report | 

Reports a service thread stuck event and generates logs to help locate application stuck issues.

Call **OH\_HiCollie\_Init\_StuckDetection()** or **OH\_HiCollie\_Init\_StuckDetectionWithTimeout()** to initialize the detection task.

If the task times out, call **OH\_HiCollie\_Report()** to report the stuck event based on the service logic.

 |

For details about how to use the APIs (such as parameter usage restrictions and value ranges), see [HiCollie](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hicollie-h).

#### Detection Principles

1.  For details about the fault specifications of service thread jank events detected by **OH\_HiCollie\_Init\_JankDetection**, see [Main Thread Jank Event Detection Principles](../../event-subscription/using-hiappevent-to-subscribe-to-events/system-events/main-thread-jank-events/main-thread-jank-event-overview/document.md#detection-principles).
    
2.  Service thread stuck events:
    
    (1) Principles of **OH\_HiCollie\_Init\_StuckDetection**: The watchdog thread of the application periodically performs activation detection on service threads. If the activation detection is not executed within 3 seconds, a **BUSSINESS\_THREAD\_BLOCK\_3S** warning event is reported. If the activation detection is not executed within 6 seconds, a **BUSSINESS\_THREAD\_BLOCK\_6S** stuck event is reported. The two events constitute AppFreeze fault logs based on system matching rules.
    
    (2) Principles of **OH\_HiCollie\_Init\_StuckDetectionWithTimeout**: The watchdog thread of the application periodically performs activation detection on service threads. If the activation detection is not executed within the time specified by **stuckTimeout**, the **BUSSINESS\_THREAD\_BLOCK\_3S** warning event is reported. If the activation detection is not executed within the time specified by **stuckTimeout** × 2, the **BUSSINESS\_THREAD\_BLOCK\_6S** stuck event is reported. The two events constitute AppFreeze fault logs.
    

#### Log Specifications

1.  The fault log file of the service thread stuck event starts with **appfreeze-** and is generated in **Device/data/log/faultlog/faultlogger/**. The log files are named in the format of **appfreeze-application bundle name-application UID-time (milliseconds)**. For details, see [AppFreeze Log Specifications](../../fault-detection/application-freeze-detection/document.md#log-specifications).
    
2.  For details about the log specifications of **OH\_HiCollie\_Init\_StuckDetection**, see [main thread jank event log specifications](../../fault-detection/task-timeout-detection/document.md#log-specifications).
    

#### How to Develop

The following describes how to add a button in the application and click the button to call the HiCollie APIs.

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
              - EntryAbility.ts
            pages:
              - Index.ets
    
2.  In the **CMakeLists.txt** file, add the source file and dynamic libraries.
    
    \# Add libhilog\_ndk.z.so (log output).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libohhicollie.so)
    
3.  Import the dependencies to the **napi\_init.cpp** file, and define **LOG\_TAG**. The following code steps are used to simulate the jank and stuck scenarios. Use the code based on service requirements. The sample code is as follows:
    
    (1) **OH\_HiCollie\_Init\_JankDetection**:
    
    #include <thread>
    #include <string>
    #include <unistd.h>
    #include "napi/native\_api.h"
    #include "hilog/log.h"
    #include "hicollie/hicollie.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "JankTest"
    
    //Define two callback objects.
    static OH\_HiCollie\_BeginFunc beginFunc\_;
    static OH\_HiCollie\_EndFunc endFunc\_;
    
    //Define the callbacks for monitoring application display start and end.
    void InitBeginFunc(const char\* eventName)
    {
        std::string str(eventName);
        OH\_LOG\_INFO(LogType::LOG\_APP, "InitBeginFunc eventName: %{public}s", str.c\_str());
    }
    void InitEndFunc(const char\* eventName)
    {
        std::string str(eventName);
        OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_EndFunc eventName: %{public}s", str.c\_str());
    }
    
    void StartDelayTimer()
    {
      // Wait for 1s.
      std::chrono::seconds delay(1);
      OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Init\_JankDetection delay before");
      std::this\_thread::sleep\_for(delay);
      OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Init\_JankDetection delay after");
    }
    
    // Define the callback of the subthread.
    void TestJankDetection()
    {
        // Initialize the callback parameters.
        beginFunc\_ = InitBeginFunc;
        endFunc\_ = InitEndFunc;
        HiCollie\_DetectionParam param {0};
        // Initialize the thread jank detection function.
        int initResult = OH\_HiCollie\_Init\_JankDetection(&beginFunc\_, &endFunc\_, param);
        // Set the thread to be not detected within 1s after being started.
        StartDelayTimer();
        // Success result: 0
        OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Init\_JankDetection: %{public}d", initResult);
        int count = 0;
        while (count < 3) {
            // Set the callback used to record the start time of the processing event.
            beginFunc\_("TestBegin");
            // Simulate a thread jank event by putting the thread to sleep for 350 ms.
            usleep(350 \* 1000);
            // Set the callback used to record the end time of the processing event.
            endFunc\_("TestEnd");
            count++;
        }
    }
    
    static napi\_value TestHiCollieJankNdk(napi\_env env, napi\_callback\_info info)
    {
        // Create a subthread.
        std::thread threadObj(TestJankDetection);
        // Execute the TestJankDetection task.
        threadObj.join();
        return 0;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "testHiCollieJankNdk", nullptr, TestHiCollieJankNdk, nullptr, nullptr, nullptr, napi\_default, nullptr },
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
    
    (2) **OH\_HiCollie\_Init\_StuckDetection**:
    
    #include "napi/native\_api.h"
    #include "hilog/log.h"
    #include "hicollie/hicollie.h"
    #include <atomic>
    #include <thread>
    #include <string>
    #include <unistd.h>
    
    #undef LOG\_TAG
    #define LOG\_TAG "StruckTest"
    
    // Customize the blocking time (unit: s) to simulate a stuck scenario.
    const int64\_t BLOCK\_TIME = 3;
    // Set the task execution status flag of the application thread. The value true indicates the thread is normal and the value false indicates the thread is stuck.
    std::shared\_ptr<std::atomic<bool>> appThreadIsAlive\_ = std::make\_shared<std::atomic<bool>>(true);
    // Set the flag for reporting the application thread stuck event.
    std::shared\_ptr<std::atomic<bool>> isSixSecondEvent\_ = std::make\_shared<std::atomic<bool>>(false);
    
    void ReportEvent() {
        bool temp = isSixSecondEvent\_->load();
        int reportResult = OH\_HiCollie\_Report(&temp);
        // Success result: 0
        OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Report: %{public}d, isSixSecondEvent: %{public}d", reportResult, isSixSecondEvent\_->load());
        isSixSecondEvent\_->store(temp);
    }
    
    void SetTimeout()
    {
      int64\_t now = std::chrono::duration\_cast<std::chrono::milliseconds>(std::chrono::
        system\_clock::now().time\_since\_epoch()).count();
      sleep(BLOCK\_TIME);
      int64\_t currentTime = std::chrono::duration\_cast<std::chrono::milliseconds>(std::chrono::
        system\_clock::now().time\_since\_epoch()).count();
      if (currentTime - now < BLOCK\_TIME) {
        appThreadIsAlive\_->store(true);
        return;
      }
      appThreadIsAlive\_->store(false);
    }
    
    // You can customize periodic detection tasks.
    void Timer()
    {
      // Check whether the application thread runs properly every 3 seconds.
      if (appThreadIsAlive\_->load()) {
        OH\_LOG\_INFO(LogType::LOG\_APP, "Check appThread isAlive.");
        // Update appThreadIsAlive\_. The value true indicates that the application thread runs properly.
        appThreadIsAlive\_->store(false);
        // Simulate a timeout scenario.
        SetTimeout();
        return;
      }
      ReportEvent();
    }
    
    // Define the callback of the subthread.
    void InitStuckDetection()
    {
      // Initialize the thread stuck detection function.
      int initResult = OH\_HiCollie\_Init\_StuckDetection(Timer);
      // Success result: 0
      OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Init\_StuckDetection: %{public}d", initResult);
    }
    
    static napi\_value TestHiCollieStuckNdk(napi\_env env, napi\_callback\_info info)
    {
      // Create a subthread.
      std::thread threadObj(InitStuckDetection);
      // Execute a task.
      threadObj.join();
      return 0;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "testHiCollieStuckNdk", nullptr, TestHiCollieStuckNdk, nullptr, nullptr, nullptr, napi\_default, nullptr },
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
    
    (3) **OH\_HiCollie\_Init\_StuckDetectionWithTimeout**:
    
    #include "napi/native\_api.h"
    #include "hilog/log.h"
    #include "hicollie/hicollie.h"
    #include <thread>
    #include <string>
    #include <unistd.h>
    
    #undef LOG\_TAG
    #define LOG\_TAG "StruckTest"
    
    // Simulate a thread stuck event by putting the thread to sleep for a custom time.
    const int64\_t BLOCK\_TIME = 5;
    // Set the task execution status flag of the application thread. The value true indicates the thread is normal and the value false indicates the thread is stuck.
    std::shared\_ptr<std::atomic<bool>> appThreadIsAlive\_ = std::make\_shared<std::atomic<bool>>(true);
    // Set the flag for reporting the application thread stuck event.
    std::shared\_ptr<std::atomic<bool>> isSixSecondEvent\_ = std::make\_shared<std::atomic<bool>>(false);
    
    void ReportEvent() {
        bool temp = isSixSecondEvent\_->load();
        int reportResult = OH\_HiCollie\_Report(&temp);
        // Success result: 0
        OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Report: %{public}d, isSixSecondEvent: %{public}d", reportResult, isSixSecondEvent\_->load());
        isSixSecondEvent\_->store(temp);
    }
    
    void SetTimeout()
    {
      int64\_t now = std::chrono::duration\_cast<std::chrono::milliseconds>(std::chrono::
        system\_clock::now().time\_since\_epoch()).count();
      sleep(BLOCK\_TIME);
      int64\_t currentTime = std::chrono::duration\_cast<std::chrono::milliseconds>(std::chrono::
        system\_clock::now().time\_since\_epoch()).count();
      if (currentTime - now < BLOCK\_TIME) {
        appThreadIsAlive\_->store(true);
        return;
      }
      appThreadIsAlive\_->store(false);
    }
    
    // You can customize periodic detection tasks.
    void Timer()
    {
      // Check whether the application thread runs properly every 5 seconds.
      if (appThreadIsAlive\_->load()) {
        OH\_LOG\_INFO(LogType::LOG\_APP, "Check appThread isAlive.");
        // Update appThreadIsAlive\_. The value true indicates that the application thread runs properly.
        appThreadIsAlive\_->store(false);
        // Simulate a timeout scenario.
        SetTimeout();
        return;
      }
      ReportEvent();
    }
    
    // Define the callback of the subthread.
    void InitStuckDetectionWithTimeout()
    {
      // Initialize the thread stuck detection function.
      int initResult = OH\_HiCollie\_Init\_StuckDetectionWithTimeout(Timer, BLOCK\_TIME);
      // Success result: 0
      OH\_LOG\_INFO(LogType::LOG\_APP, "OH\_HiCollie\_Init\_StuckDetection: %{public}d", initResult);
    }
    
    static napi\_value TestHiCollieStuckWithTimeoutNdk(napi\_env env, napi\_callback\_info info)
    {
      // Create a subthread.
      std::thread threadObj(InitStuckDetectionWithTimeout);
      // Execute a task.
      threadObj.join();
      return 0;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "testHiCollieStuckWithTimeoutNdk", nullptr, TestHiCollieStuckWithTimeoutNdk, nullptr, nullptr, nullptr, napi\_default, nullptr },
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
    
4.  In the **index.d.ts** file, register **TestHiCollieNdk** as an ArkTS API.
    
    (1) **OH\_HiCollie\_Init\_JankDetection**:
    
    export const testHiCollieJankNdk: () => void;
    
    (2) **OH\_HiCollie\_Init\_StuckDetection**:
    
    export const testHiCollieStuckNdk: () => void;
    
    (3) **OH\_HiCollie\_Init\_StuckDetectionWithTimeout**:
    
    export const testHiCollieStuckWithTimeoutNdk: () => void;
    
5.  Edit the **Index.ets** file.
    
    import testNapi from 'libentry.so'
    
    @Entry
    @Component
    struct Index {
      build() {
        RelativeContainer() {
          Column() {
            // Add the click event corresponding to the detection.
            
          }
          .width('100%')
        }
        .height('100%')
        .width('100%')
      }
    }
    
    (1) Add a click event to trigger **OH\_HiCollie\_Init\_JankDetection()**.
    
    Column() {
      Button("testHiCollieJankNdk", { stateEffect:true, type: ButtonType.Capsule})
        .width('75%')
        .height(50)
        .margin(15)
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .onClick(testNapi.testHiCollieJankNdk);
    }
    
    (2) Add a click event to trigger **OH\_HiCollie\_Init\_StuckDetection()**.
    
    Column() {
      Button("testHiCollieStuckNdk", { stateEffect:true, type: ButtonType.Capsule})
        .width('75%')
        .height(50)
        .margin(15)
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .onClick(testNapi.testHiCollieStuckNdk);
    }
    
    (3) Add a click event to trigger **OH\_HiCollie\_Init\_StuckDetectionWithTimeout()**.
    
    Column() {
      Button("testHiCollieStuckWithTimeoutNdk", { stateEffect:true, type: ButtonType.Capsule})
        .width('75%')
        .height(50)
        .margin(15)
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .onClick(testNapi.testHiCollieStuckWithTimeoutNdk);
    }
    
6.  Click the **Run** button in DevEco Studio to run the project.
    
7.  At the bottom of DevEco Studio, switch to the **Log** tab and filter the custom **LOG\_TAG**.
    
    (1) Click the **testHiCollieJankNdk** button.
    
    The thread timeout information of the sampling stack obtained through **OH\_HiCollie\_Init\_JankDetection()** is displayed. You can obtain the corresponding event by [subscribing to the main thread jank event](../../event-subscription/using-hiappevent-to-subscribe-to-events/system-events/main-thread-jank-events/subscribing-to-main-thread-jank-events-arkts/document.md).
    
    (2) Click the **testHiCollieStuckNdk** button.
    
    The callback used for detecting stuck events is initialized through **OH\_HiCollie\_Init\_StuckDetection()**. You can define the detection function for stuck events as required.
    
    (3) Click the **testHiCollieStuckWithTimeoutNdk** button.
    
    The callback used for detecting stuck events is initialized through **OH\_HiCollie\_Init\_StuckDetectionWithTimeout**. You can define the detection function and time for stuck events as required.
