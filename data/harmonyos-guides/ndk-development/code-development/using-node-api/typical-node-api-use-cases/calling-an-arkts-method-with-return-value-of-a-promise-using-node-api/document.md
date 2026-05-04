# Calling an ArkTS Method with Return Value of a promise Using Node-API

#### When to Use

You can call the ArkTS APIs, which return a promise, in the created ArkTS runtime environment as follows:

#### Calling an ArkTS Method Asynchronously

Use C++ to call the ArkTS method that returns a promise through the Node-API.

Bind the [Promise](../../node-api-guides/implementing-asynchronous-operations-using-node-api/document.md) object to a C++ callback to process the result returned asynchronously.

Convert the data type: In the callback, convert the JavaScript (JS) result to the data that can be used by C++.

## Sample Code

-   Module registration
    
    #include "hilog/log.h"
    #include "napi/native\_api.h"
    
    // Callback for processing a resolved promise.
    static napi\_value ResolvedCallback(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value args\[1\] = { nullptr };
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        int result = 0;
        napi\_get\_value\_int32(env, args\[0\], &result);
        OH\_LOG\_INFO(LOG\_APP, "Promise resolved with result:%{public}d", result);
        return nullptr;
    }
    
    // Callback for processing a rejected promise.
    static napi\_value RejectedCallback(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value args\[1\] = { nullptr };
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        napi\_value error = nullptr;
        napi\_coerce\_to\_string(env, args\[0\], &error);
        char errorMsg\[1024\];
        size\_t len;
        napi\_get\_value\_string\_utf8(env, error, errorMsg, sizeof(errorMsg), &len);
        OH\_LOG\_ERROR(LOG\_APP, "Promise rejected with error:%{public}s", errorMsg);
        return nullptr;
    }
    
    static napi\_value CallArkTSAsync(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value argv\[1\] = { nullptr };
        napi\_get\_cb\_info(env, info, &argc, argv, nullptr, nullptr);
        // Initialize the promise object.
        napi\_value promise = nullptr;
        napi\_call\_function(env, nullptr, argv\[0\], 0, nullptr, &promise);
    
        // Initialize the thenFunc object.
        napi\_value thenFunc = nullptr;
        if (napi\_get\_named\_property(env, promise, "then", &thenFunc) != napi\_ok) {
            return nullptr;
        }
        // Initialize the onResolve object.
        napi\_value onResolve = nullptr;
        // Initialize the onReject object.
        napi\_value onReject = nullptr;
        napi\_create\_function(env, "onResolve", NAPI\_AUTO\_LENGTH, ResolvedCallback, nullptr, &onResolve);
        napi\_create\_function(env, "onReject", NAPI\_AUTO\_LENGTH, RejectedCallback, nullptr, &onReject);
        // Create a parameter array.
        napi\_value thenArgv\[2\] = {onResolve, onReject};
        napi\_call\_function(env, promise, thenFunc, 2, thenArgv, nullptr);
    
        return nullptr;
    }
    
    // Register the module.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        // Initialize the attribute description array.
        napi\_property\_descriptor desc\[\] = {
            {"callArkTSAsync", nullptr, CallArkTSAsync, nullptr, nullptr, nullptr, napi\_default, nullptr}
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    EXTERN\_C\_END
    
    // Initialize the module.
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
    
-   API declaration
    
    // index.d.ts
    export const callArkTSAsync: (func: Function) => object;
    
-   Configure the **CMakeLists.txt** file as follows:
    
    // CMakeLists.txt
    # the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.4.1)
    project(myapplication)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_definitions( "-DLOG\_DOMAIN=0xd0d0" )
    add\_definitions( "-DLOG\_TAG=\\"testTag\\"" )
    
    add\_library(entry SHARED napi\_init.cpp)
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so)
    
-   ArkTS sample code
    
    // index.ets
    import testNapi from 'libentry.so';
    
    export function SetTimeout() : Promise<number> {
        return new Promise((resolve) => {
            setTimeout(() => {
                resolve(42);
            }, 1000);
        })
    }
    testNapi.callArkTSAsync(SetTimeout);
