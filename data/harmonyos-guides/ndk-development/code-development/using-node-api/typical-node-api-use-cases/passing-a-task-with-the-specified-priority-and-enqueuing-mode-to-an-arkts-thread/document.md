# Passing a Task with the Specified Priority and Enqueuing Mode to an ArkTS Thread from an Asynchronous Thread Using Node-API

You can use **napi\_call\_threadsafe\_function\_with\_priority** to pass a task with a specified priority and enqueuing mode to an ArkTS thread from an asynchronous thread in a thread-safe manner. Then, the task will be processed based on its priority and enqueuing mode.

#### Function Description

napi\_status napi\_call\_threadsafe\_function\_with\_priority(napi\_threadsafe\_function func, void \*data,
                                                        napi\_task\_priority priority, bool isTail);

| Name | Description |
| :-- | :-- |
| func | Thread-safe function to call. |
| data | Data to be passed from the asynchronous thread to the main thread. |
| priority | Priority of the task. For details, see [napi\_task\_priority](../../node-api-data-types-and-apis/document.md#thread-safe-task-priority). |
| isTail | Whether to add the task to the end (tail) of the task queue. The value **true** means to add the task to the end of the task queue; the value **false** means to add the task to the head of the queue. |

#### When to Use

Pass a task to the ArkTS main thread from an asynchronous thread in a thread-safe manner. Then, the task will be processed based on its priority and enqueuing mode.

#### Calling an ArkTS API Asynchronously

## Example

-   Implementation
    
    #include "napi/native\_api.h"
    // ...
    #include <hilog/log.h>
    // ...
    static constexpr int INT\_ARG\_2 = 2; // Input parameter index.
    static constexpr int INT\_ARG\_12 = 12; // Input parameter index.
    static constexpr int INT\_ARG\_15 = 15; // Input parameter index.
    // ...
    struct CallbackData {
        napi\_threadsafe\_function tsfn;
        napi\_async\_work work;
    };
    // Callback implementation in the ArkTS thread.
    static void CallJs(napi\_env env, napi\_value jsCb, void \*context, void \*data)
    {
        if (env == nullptr) {
            return;
        }
        napi\_value resultNumber = nullptr;
        napi\_value undefined = nullptr;
        napi\_get\_undefined(env, &undefined);
        napi\_value number1 = nullptr;
        napi\_create\_int32(env, INT\_ARG\_12, &number1);
        napi\_value number2 = nullptr;
        napi\_create\_int32(env, INT\_ARG\_15, &number2);
        napi\_value argv\[2\] = {number1, number2};
        napi\_call\_function(env, undefined, jsCb, INT\_ARG\_2, argv, &resultNumber);
        int32\_t res = 0;
        napi\_get\_value\_int32(env, resultNumber, &res);
    }
    
    // Call this API in an asynchronous thread to pass a task with the specified priority and enqueuing mode to an ArkTS thread.
    static void ExecuteWork(napi\_env env, void \*data)
    {
        CallbackData \*callbackData = reinterpret\_cast<CallbackData \*>(data);
        // The task priority is napi\_priority\_idle, and the task is added to the end of the task queue.
        napi\_call\_threadsafe\_function\_with\_priority(callbackData->tsfn, nullptr, napi\_priority\_idle, true);
        napi\_call\_threadsafe\_function\_with\_priority(callbackData->tsfn, nullptr, napi\_priority\_low, true);
        napi\_call\_threadsafe\_function\_with\_priority(callbackData->tsfn, nullptr, napi\_priority\_high, true);
        napi\_call\_threadsafe\_function\_with\_priority(callbackData->tsfn, nullptr, napi\_priority\_immediate, true);
        // The task priority is napi\_priority\_high, and the task is added to the head of the task queue.
        napi\_call\_threadsafe\_function\_with\_priority(callbackData->tsfn, nullptr, napi\_priority\_high, false);
    }
    
    static void WorkComplete(napi\_env env, napi\_status status, void \*data)
    {
        CallbackData \*callbackData = reinterpret\_cast<CallbackData \*>(data);
        napi\_release\_threadsafe\_function(callbackData->tsfn, napi\_tsfn\_release);
        napi\_delete\_async\_work(env, callbackData->work);
        callbackData->work = nullptr;
        callbackData->tsfn = nullptr;
    }
    
    static napi\_value CallThreadSafeWithPriority(napi\_env env, napi\_callback\_info info)
    {
        CallbackData \*callbackData = new CallbackData();
        size\_t argc = 1;
        napi\_value jsCb = nullptr;
        napi\_get\_cb\_info(env, info, &argc, &jsCb, nullptr, nullptr);
        napi\_value resourceName = nullptr;
        napi\_create\_string\_utf8(env, "Thread-safe Function Demo", NAPI\_AUTO\_LENGTH, &resourceName);
        napi\_create\_threadsafe\_function(env, jsCb, nullptr, resourceName, 0, 1, callbackData, nullptr, callbackData, CallJs,
                                        &callbackData->tsfn);
        napi\_create\_async\_work(env, nullptr, resourceName, ExecuteWork, WorkComplete, callbackData, &callbackData->work);
        napi\_queue\_async\_work(env, callbackData->work);
        return nullptr;
    }
    
-   Register the module.
    
    // Register the module.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "callThreadSafeWithPriority", nullptr, CallThreadSafeWithPriority, nullptr, nullptr, nullptr, napi\_default, nullptr }
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    EXTERN\_C\_END
    
    static napi\_module nativeModule = {
        .nm\_version = 1,
        .nm\_flags = 0,
        .nm\_filename = nullptr,
        .nm\_register\_func = Init,
        .nm\_modname = "entry",
        .nm\_priv = nullptr,
        .reserved = { 0 },
    };
    
    extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule()
    {
        napi\_module\_register(&nativeModule);
    }
    
-   Declare the API.
    
    // index.d.ts
    export const callThreadSafeWithPriority: (cb: (a: number, b: number) => number) => void;
    
-   Configure compile settings.
    
    Configure the **CMakeLists.txt** file as follows:
    
    \# the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.5.0)
    project(MyApplication3)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    add\_definitions( "-DLOG\_TAG=\\"LOG\_TAG\\"" )
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED napi\_init.cpp)
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so)
    
-   Import the header file of ArkTS.
    
    import testNapi from 'libentry.so';
    
-   ArkTS sample code
    
    // index.ets
    let callback = (a: number, b: number): number => {
      console.info('result is ' + (a + b))
      return a + b;
    }
    testNapi.callThreadSafeWithPriority(callback);
