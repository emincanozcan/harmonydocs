# Using HiCollie to Detect Function Execution Timeout Events (C/C++)

#### Overview

Task execution timeout indicates that the execution duration of the monitored service code logic exceeds the expected duration. This topic describes the capability of the HiCollie module to detect function execution timeout events.

#### Available APIs

| API | Description |
| :-- | :-- |
| OH\_HiCollie\_SetTimer | 
Sets a timer to check whether the execution time of a function or code block exceeds the custom time.

This API is used before the time-consuming function is called. It must be used together with the **OH\_HiCollie\_CancelTimer** API.

Note: This API is supported since API version 18.

 |
| OH\_HiCollie\_CancelTimer | 

Cancels a timer based on task ID.

This API is used after the function or code block is executed. It must be used together with the **OH\_HiCollie\_SetTimer** API.

If the timer is not canceled within the custom time, a callback function is executed to generate fault logs for the specified timeout event.

Note: This API is supported since API version 18.

 |

-   For details about how to use the APIs (such as parameter usage restrictions and value ranges), see [HiCollie](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-hicollie-h).
    
-   The fault log file is saved in the **device/data/log/warninglog/** directory. The file name format is **syswarning-application bundle name-application UID-second-level time.log**.
    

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
    
    \# Add libhilog\_ndk.z.so (log output) and libohhicollie.so (HiCollie external APIs).
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so libohhicollie.so)
    
3.  In the **napi\_init.cpp** file, import dependency header files, define **LOG\_TAG** and test methods, and register **TestHiCollieTimerNdk** as an ArkTS API.
    
    Import the header files and define **LOG\_TAG**.
    
    #include "napi/native\_api.h"
    // ...
    #include "hilog/log.h"
    
    #undef LOG\_TAG
    #define LOG\_TAG "testTag"
    
    #include <unistd.h>
    #include "hicollie/hicollie.h"
    
    Construct a scenario where the task execution times out, and use the **OH\_HiCollie\_SetTimer** and **OH\_HiCollie\_CancelTimer** functions to monitor the task.
    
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
    
    Register **TestHiCollieTimerNdk** as an ArkTS API in the **desc\[\]** array in the **Init** function.
    
    // Register TestHiCollieTimerNdk as an ArkTS API.
    { "TestHiCollieTimerNdk", nullptr, TestHiCollieTimerNdk, nullptr, nullptr, nullptr, napi\_default, nullptr },
    
4.  In the **index.d.ts** file, define the ArkTS API.
    
    export const TestHiCollieTimerNdk: () => void;
    
5.  Edit the **Index.ets** file.
    
    Import the header file for calling the C API.
    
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
    
6.  Click the **Run** button in DevEco Studio to run the project.
    
7.  At the bottom of DevEco Studio, switch to the **Log** tab, choose **HiLog** and set the filter criteria to **testTag**.
    
    (1) Click the **TestHiCollieTimerNdk** button to execute the timer, and the task ID is logged.
    
    .../testTag ... HiCollieTimer taskId: x
    
    (2) After 2s, the callback function is executed and logs are displayed.
    
    .../testTag ... HiCollieTimerNdk CallBack
    
    For details about how to obtain the fault file information, see [Subscribing to Task Execution Timeout Events (C/C++)](../../event-subscription/using-hiappevent-to-subscribe-to-events/system-events/task-execution-timeout-events/subscribing-to-task-execution-timeout-events-c-c/document.md).
