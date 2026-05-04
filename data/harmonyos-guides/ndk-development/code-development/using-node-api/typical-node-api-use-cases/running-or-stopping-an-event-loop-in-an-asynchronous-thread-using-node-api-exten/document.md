# Running or Stopping an Event Loop in an Asynchronous Thread Using Node-API Extension APIs

#### **Scenario**

When calling asynchronous ArkTS APIs in the ArkTS running environment, you can use **napi\_run\_event\_loop** to run an event loop and use **napi\_stop\_event\_loop** to stop an event loop.

#### Example

If asynchronous ArkTS APIs are called, you can use **napi\_run\_event\_loop** to run the events in the asynchronous thread cyclically. The underlying asynchronous tasks in the event queue will be processed based on the event loop mode. Currently, Node-API provides two modes for running event loops: **napi\_event\_mode\_nowait** and **napi\_event\_mode\_default**.

If **napi\_event\_mode\_nowait** is used, the current asynchronous thread will not be blocked while the system attempts to process a task in the underlying event queue. After the task is complete, the event loop stops. If there is no task in the event queue, the event loop stops immediately.

If **napi\_event\_mode\_default** is used, the system blocks the current asynchronous thread and keeps trying to obtain tasks from the event queue and execute these tasks. If you do not want the current thread to be blocked, use **napi\_stop\_event\_loop** to stop the event loop.

## Sample Code

-   Functionality implementation
    
    #include "napi/native\_api.h"
    #include <pthread.h>
    #include <hilog/log.h>
    #include <napi/common.h>
    static constexpr int INT\_ARG\_2 = 2; // Input parameter index.
    // ...
    static napi\_value ResolvedCallback(napi\_env env, napi\_callback\_info info)
    {
        napi\_stop\_event\_loop(env);
        return nullptr;
    }
    
    static napi\_value RejectedCallback(napi\_env env, napi\_callback\_info info)
    {
        napi\_stop\_event\_loop(env);
        return nullptr;
    }
    
    static void \*RunEventLoopFunc(void \*arg)
    {
        // 1. Create an ArkTS instance.
        napi\_env env;
        napi\_status ret = napi\_create\_ark\_runtime(&env);
        if (ret != napi\_ok) {
            return nullptr;
        }
    
        napi\_handle\_scope scope;
        ret = napi\_open\_handle\_scope(env, &scope);
        if (ret != napi\_ok) {
            napi\_destroy\_ark\_runtime(&env);
            return nullptr;
        }
    
        // 2. Load the custom modules.
        napi\_value objectUtils;
        // 'com.example.myapplication' is the bundle name of the current application.
        ret = napi\_load\_module\_with\_info(env, "entry/src/main/ets/pages/ObjectUtils", "com.example.myapplication/entry",
                                         &objectUtils);
        if (ret != napi\_ok) {
            return nullptr;
        }
    
        // 3. Call the asynchronous SetTimeout API.
        napi\_value setTimeout = nullptr;
        napi\_value promise = nullptr;
    
        napi\_get\_named\_property(env, objectUtils, "SetTimeout", &setTimeout);
        napi\_call\_function(env, objectUtils, setTimeout, 0, nullptr, &promise);
    
        napi\_value theFunc = nullptr;
        if (napi\_get\_named\_property(env, promise, "then", &theFunc) != napi\_ok) {
            return nullptr;
        }
    
        napi\_value resolvedCallback = nullptr;
        napi\_value rejectedCallback = nullptr;
        napi\_create\_function(env, "resolvedCallback", NAPI\_AUTO\_LENGTH, ResolvedCallback, nullptr, &resolvedCallback);
        napi\_create\_function(env, "rejectedCallback", NAPI\_AUTO\_LENGTH, RejectedCallback, nullptr, &rejectedCallback);
        napi\_value argv\[2\] = {resolvedCallback, rejectedCallback};
        napi\_call\_function(env, promise, theFunc, INT\_ARG\_2, argv, nullptr);
    
        auto flag = reinterpret\_cast<bool \*>(arg);
        if (\*flag == true) {
            napi\_run\_event\_loop(env, napi\_event\_mode\_default);
        } else {
            // Process the tasks in the event queue without blocking the asynchronous API.
            napi\_run\_event\_loop(env, napi\_event\_mode\_nowait);
        }
    
        if (scope != nullptr) {
            napi\_close\_handle\_scope(env, scope);
            scope = nullptr;
        }
        if (env != nullptr) {
            napi\_status destroy\_ret = napi\_destroy\_ark\_runtime(&env);
            if (destroy\_ret != napi\_ok) {
                OH\_LOG\_INFO(LOG\_APP, "Failed to destroy ark runtime");
            }
            env = nullptr;
        }
        return nullptr;
    }
    
    static napi\_value RunEventLoop(napi\_env env, napi\_callback\_info info)
    {
        pthread\_t tid;
        size\_t argc = 1;
        napi\_value argv\[1\] = { nullptr };
        napi\_get\_cb\_info(env, info, &argc, argv, nullptr, nullptr);
    
        bool flag = false;
        napi\_get\_value\_bool(env, argv\[0\], &flag);
        // Create an asynchronous thread.
        pthread\_create(&tid, nullptr, RunEventLoopFunc, &flag);
        pthread\_join(tid, nullptr);
    
        return nullptr;
    }
    
-   Register the modules.
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            { "runEventLoop", nullptr, RunEventLoop, nullptr, nullptr, nullptr, napi\_default, nullptr }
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
    
-   Declare the APIs.
    
    // index.d.ts
    export const runEventLoop: (isDefault: boolean) => object;
    
-   Configure the compile settings.
    

1.  Configure the CMakeLists.txt file as follows:
    
    // CMakeLists.txt
    # the minimum version of CMake.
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
    
2.  Add the following to the **build-profile.json5** file of the module.
    
    "buildOption": {
      "arkOptions" : {
        "runtimeOnly" : {
          "sources": \[
            "./src/main/ets/pages/ObjectUtils.ets"
          \]
        }
      },
    

-   ArkTS sample code
    
    // Import the header file.
    import testNapi from 'libentry.so'
    
    // index.ets
    testNapi.runEventLoop(true);
    
    export function SetTimeout(): Promise<void> {
      return new Promise((resolve) => {
        setTimeout(() => {
          console.info('set timer delay 1s');
          // attempt to stop the event loop at napi terminal
          resolve();
        }, 1000)
      })
    }
