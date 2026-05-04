# Creating, Switching, and Destroying a Context in a Thread Using Node-API Extension APIs

When an application is started, the main thread of the application is an ArkTS thread, which has a context managed by the system. When ArkTS interacts with C/C++, **napi\_env** represents the context on the C/C++ side. Every context has an independent **globalThis** object.

You can use the extension APIs **napi\_create\_ark\_context** and **napi\_destroy\_ark\_context** in Node-API to create and destroy a new context in the current thread. The new context and the original context in the thread share the same runtime virtual machine.

Note that **napi\_create\_ark\_context** creates a new context but not a new runtime. The context created by this API must be destroyed by **napi\_destroy\_ark\_context**. Otherwise, memory leaks may occur.

The original context of the ArkTS thread cannot be destroyed using the **napi\_destroy\_ark\_context** API.

To switch to a specified context, you can call the extension API **napi\_switch\_ark\_context** in the Node-API.

You can access some properties and methods on **globalThis** in a new context, and then switch back to the original context to ensure context isolation.

#### Scenario

You can use the **napi\_create\_ark\_context** API to create a context environment in the current thread, which has an independent **globalThis** object.

This indicates that the original context on the current thread is isolated from the newly created context , that is, the **globalThis** objects in the contexts are different.

You can use the newly created context to load modular objects, which are mounted to the **globalThis** object in the current context. Different modules are loaded to different contexts. This prevents one module's changes to **globalThis** from affecting another module's access to **globalThis**.

Some standard and extension APIs of the Node-API are context-adaptive. When these APIs are called, the context is automatically switched based on the input parameter **napi\_env**. You do not need to call **napi\_switch\_ark\_context** to switch the context.

Note that when returning from the C++/C side to the ArkTS side, you need to call **napi\_switch\_ark\_context** to switch the context back to the corresponding context. Otherwise, the ArkTS code will be executed in another context, causing unpredictable stability issues.

#### Node-APIs That Support Multi-Runtime Context

The following table lists the Node-APIs that can be executed in a multi-context environment. Some of these Node-APIs can automatically switch the context.

Even if **napi\_switch\_ark\_context** is not actively called to switch the runtime context, these APIs can still determine whether to switch the context by comparing whether the runtime context is the same as the runtime environment specified by the API.

If the contexts are inconsistent, these Node-APIs switch the current runtime environment to the context specified by the API parameters.

If an API does not involve context switching, it is irrelevant to the runtime context and can be executed in any valid context.

| API | Whether to Proactively Switch the Context |
| :-- | :-- |
| napi\_module\_register | No |
| napi\_fatal\_error | No |
| napi\_async\_init | Yes |
| napi\_async\_destroy | No |
| napi\_make\_callback | Yes |
| napi\_create\_buffer | Yes |
| napi\_create\_external\_buffer | Yes |
| napi\_create\_buffer\_copy | Yes |
| napi\_is\_buffer | No |
| napi\_get\_buffer\_info | No |
| napi\_create\_async\_work | Yes |
| napi\_delete\_async\_work | No |
| napi\_queue\_async\_work | No |
| napi\_cancel\_async\_work | No |
| napi\_get\_node\_version | No |
| napi\_fatal\_exception | No |
| napi\_add\_env\_cleanup\_hook | No |
| napi\_remove\_env\_cleanup\_hook | No |
| napi\_open\_callback\_scope | No |
| napi\_close\_callback\_scope | No |
| napi\_create\_threadsafe\_function | Yes |
| napi\_get\_threadsafe\_function\_context | No |
| napi\_call\_threadsafe\_function | No |
| napi\_acquire\_threadsafe\_function | No |
| napi\_release\_threadsafe\_function | No |
| napi\_unref\_threadsafe\_function | No |
| napi\_ref\_threadsafe\_function | No |
| napi\_add\_async\_cleanup\_hook | No |
| napi\_remove\_async\_cleanup\_hook | No |
| node\_api\_get\_module\_file\_name | No |
| napi\_get\_last\_error\_info | No |
| napi\_get\_undefined | No |
| napi\_get\_null | No |
| napi\_get\_global | No |
| napi\_get\_boolean | No |
| napi\_create\_object | No |
| napi\_create\_array | No |
| napi\_create\_array\_with\_length | No |
| napi\_create\_double | No |
| napi\_create\_int32 | No |
| napi\_create\_uint32 | No |
| napi\_create\_int64 | No |
| napi\_create\_string\_latin1 | No |
| napi\_create\_string\_utf8 | No |
| napi\_create\_string\_utf16 | No |
| napi\_create\_external\_string\_ascii | No |
| napi\_create\_external\_string\_utf16 | No |
| napi\_create\_symbol | No |
| napi\_create\_function | Yes |
| napi\_create\_error | Yes |
| napi\_create\_type\_error | Yes |
| napi\_create\_range\_error | Yes |
| napi\_typeof | No |
| napi\_get\_value\_double | No |
| napi\_get\_value\_int32 | No |
| napi\_get\_value\_uint32 | No |
| napi\_get\_value\_int64 | No |
| napi\_get\_value\_bool | No |
| napi\_get\_value\_string\_latin1 | No |
| napi\_get\_value\_string\_utf8 | No |
| napi\_get\_value\_string\_utf16 | No |
| napi\_coerce\_to\_bool | No |
| napi\_coerce\_to\_number | Yes |
| napi\_coerce\_to\_object | Yes |
| napi\_coerce\_to\_string | Yes |
| napi\_get\_prototype | Yes |
| napi\_get\_property\_names | Yes |
| napi\_set\_property | Yes |
| napi\_has\_property | Yes |
| napi\_get\_property | Yes |
| napi\_delete\_property | Yes |
| napi\_has\_own\_property | Yes |
| napi\_set\_named\_property | Yes |
| napi\_has\_named\_property | Yes |
| napi\_get\_named\_property | Yes |
| napi\_set\_element | Yes |
| napi\_has\_element | Yes |
| napi\_get\_element | Yes |
| napi\_delete\_element | Yes |
| napi\_define\_properties | Yes |
| napi\_is\_array | No |
| napi\_get\_array\_length | No |
| napi\_strict\_equals | No |
| napi\_call\_function | No |
| napi\_new\_instance | Yes |
| napi\_instanceof | Yes |
| napi\_get\_cb\_info | No |
| napi\_get\_new\_target | No |
| napi\_define\_class | Yes |
| napi\_wrap | Yes |
| napi\_unwrap | Yes |
| napi\_remove\_wrap | Yes |
| napi\_create\_external | No |
| napi\_get\_value\_external | No |
| napi\_create\_reference | No |
| napi\_delete\_reference | No |
| napi\_reference\_ref | No |
| napi\_reference\_unref | No |
| napi\_get\_reference\_value | No |
| napi\_open\_handle\_scope | No |
| napi\_close\_handle\_scope | No |
| napi\_open\_escapable\_handle\_scope | No |
| napi\_close\_escapable\_handle\_scope | No |
| napi\_escape\_handle | No |
| napi\_throw | No |
| napi\_throw\_error | Yes |
| napi\_throw\_type\_error | Yes |
| napi\_throw\_range\_error | Yes |
| napi\_is\_error | No |
| napi\_is\_exception\_pending | No |
| napi\_get\_and\_clear\_last\_exception | No |
| napi\_is\_arraybuffer | No |
| napi\_create\_arraybuffer | No |
| napi\_create\_external\_arraybuffer | No |
| napi\_get\_arraybuffer\_info | No |
| napi\_is\_typedarray | No |
| napi\_create\_typedarray | No |
| napi\_get\_typedarray\_info | No |
| napi\_create\_dataview | Yes |
| napi\_is\_dataview | No |
| napi\_get\_dataview\_info | No |
| napi\_get\_version | No |
| napi\_create\_promise | Yes |
| napi\_resolve\_deferred | No |
| napi\_reject\_deferred | No |
| napi\_is\_promise | No |
| napi\_run\_script | No |
| napi\_create\_date | Yes |
| napi\_is\_date | No |
| napi\_get\_date\_value | No |
| napi\_add\_finalizer | No |
| napi\_create\_bigint\_int64 | No |
| napi\_create\_bigint\_uint64 | No |
| napi\_create\_bigint\_words | Yes |
| napi\_get\_value\_bigint\_int64 | No |
| napi\_get\_value\_bigint\_uint64 | No |
| napi\_get\_value\_bigint\_words | No |
| napi\_get\_all\_property\_names | No |
| napi\_set\_instance\_data | No |
| napi\_get\_instance\_data | No |
| napi\_detach\_arraybuffer | No |
| napi\_is\_detached\_arraybuffer | No |
| napi\_type\_tag\_object | No |
| napi\_check\_object\_type\_tag | Yes |
| napi\_object\_freeze | Yes |
| napi\_object\_seal | Yes |
| napi\_run\_script\_path | Yes |
| napi\_queue\_async\_work\_with\_qos | No |
| napi\_load\_module | Yes |
| napi\_create\_object\_with\_properties | Yes |
| napi\_create\_object\_with\_named\_properties | Yes |
| napi\_coerce\_to\_native\_binding\_object | Yes |
| napi\_load\_module\_with\_info | Yes |
| napi\_create\_ark\_runtime | No |
| napi\_destroy\_ark\_runtime | No |
| napi\_serialize | Yes |
| napi\_deserialize | Yes |
| napi\_delete\_serialization\_data | No |
| napi\_call\_threadsafe\_function\_with\_priority | No |
| napi\_wrap\_enhance | Yes |
| napi\_open\_critical\_scope | No |
| napi\_close\_critical\_scope | No |
| napi\_get\_buffer\_string\_utf16\_in\_critical\_scope | No |
| napi\_create\_strong\_reference | No |
| napi\_delete\_strong\_reference | No |
| napi\_get\_strong\_reference\_value | No |

#### Node-APIs That Do Not Support Multi-Runtime Context

| API | Return Value of Multi-Runtime Context Call |
| :-- | :-- |
| napi\_define\_sendable\_class | napi\_invalid\_arg |
| napi\_is\_sendable | napi\_invalid\_arg |
| napi\_create\_sendable\_object\_with\_properties | napi\_invalid\_arg |
| napi\_wrap\_sendable | napi\_invalid\_arg |
| napi\_wrap\_sendable\_with\_size | napi\_invalid\_arg |
| napi\_unwrap\_sendable | napi\_invalid\_arg |
| napi\_remove\_wrap\_sendable | napi\_invalid\_arg |
| napi\_create\_sendable\_array | napi\_invalid\_arg |
| napi\_create\_sendable\_array\_with\_length | napi\_invalid\_arg |
| napi\_create\_sendable\_arraybuffer | napi\_invalid\_arg |
| napi\_create\_sendable\_typedarray | napi\_invalid\_arg |
| napi\_run\_event\_loop | napi\_invalid\_arg |
| napi\_stop\_event\_loop | napi\_invalid\_arg |
| napi\_get\_uv\_event\_loop | napi\_invalid\_arg |
| napi\_create\_strong\_sendable\_reference | napi\_invalid\_arg |
| napi\_delete\_strong\_sendable\_reference | napi\_invalid\_arg |
| napi\_get\_strong\_sendable\_reference\_value | napi\_invalid\_arg |

## Sample Code

-   Module registration
    
    // napi\_init.cpp
    #include "napi/native\_api.h"
    #include "hilog/log.h"
    
    static napi\_value NAPI\_Global\_callFunctionInContext(napi\_env env, napi\_callback\_info info)
    {
        napi\_status status = napi\_ok;
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
        if (napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr) != napi\_ok) {
            return nullptr;
        }
        // Load the plugin1.ets module in the original context.
        napi\_value plugin1 = nullptr;
        status = napi\_load\_module\_with\_info(env, "entry/src/main/ets/pages/plugin1", "com.example.myapplication/entry", &plugin1);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "load plugin1 failed");
        }
        // Obtain the GetLocation method in the plugin1 module.
        napi\_value getLocation1 = nullptr;
        status = napi\_get\_named\_property(env, plugin1, "GetLocation", &getLocation1);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "obtain GetLocation from plugin1 failed");
        }
        // Create a new context newEnv2.
        napi\_env newEnv2 = nullptr;
        status = napi\_create\_ark\_context(env, &newEnv2);
        if (status != napi\_ok) {
            return nullptr;
        }
        // Proactively switch to the new context newEnv2.
        status = napi\_switch\_ark\_context(newEnv2);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "switch to newEnv2 failed");
        }
        napi\_value plugin2 = nullptr;
        // Load the plugin2.ets module in the new context.
        status = napi\_load\_module\_with\_info(newEnv2, "entry/src/main/ets/pages/plugin2", "com.example.myapplication/entry",
                                            &plugin2);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "load plugin2 failed");
        }
    
        napi\_value getLocation2 = nullptr;
        status = napi\_get\_named\_property(newEnv2, plugin2, "GetLocation", &getLocation2);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "obtain GetLocation from plugin2 failed");
        }
    
        // Execute the getLocation method on the ArkTS side in the new context. The input parameter is the GetLocation method in the plugin2 module.
        napi\_value result = nullptr;
        napi\_value args2\[1\] = {};
        args2\[0\] = getLocation2;
    
        status = napi\_call\_function(newEnv2, nullptr, args\[0\], 1, args2, &result);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "call function of env failed");
        }
        int32\_t ret = 0;
        status = napi\_get\_value\_int32(newEnv2, result, &ret);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "napi\_get\_value\_int32 of env failed");
        } else {
            // The value of globalThis.a in the context of plugin2 is 3000.
            OH\_LOG\_INFO(LOG\_APP, "ret is %{public}d", ret); // 3000
        }
        // Proactively switch back to the original context env.
        status = napi\_switch\_ark\_context(env);
        if (status != napi\_ok) {
            OH\_LOG\_INFO(LOG\_APP, "switch to env failed");
        }
        args2\[0\] = getLocation1;
        status = napi\_call\_function(env, nullptr, args\[0\], 1, args2, &result);
        if (status != napi\_ok) {
            return nullptr;
        }
        // Obtain the value returned after the GetLocation API is called.
        ret = 0;
        status = napi\_get\_value\_int32(env, result, &ret);
        if (status != napi\_ok) {
            return nullptr;
        } else {
            // The value of globalThis.a in the context of plugin1 is 2000.
            OH\_LOG\_INFO(LOG\_APP, "ret is %{public}d", ret); // 2000
        }
        // Destroy the created context.
        status = napi\_destroy\_ark\_context(newEnv2);
        if (status != napi\_ok) {
            return nullptr;
        }
        return result;
    }
    
    // Register the module.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports) {
        napi\_property\_descriptor desc\[\] = {
            {"callFunctionInContext", nullptr, NAPI\_Global\_callFunctionInContext,
                nullptr, nullptr, nullptr, napi\_default, nullptr}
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
    
-   API declaration
    
    // index.d.ts
    export const callFunctionInContext: (func: (func:()=>number)=>{}) => number;
    
-   Compilation configuration
    

1.  Configure the **CMakeLists.txt** file as follows:
    
    // CMakeLists.txt
    # the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.5.0)
    project(MyApplication8)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    add\_definitions( "-DLOG\_DOMAIN=0xd0d0" )
    add\_definitions( "-DLOG\_TAG=\\"testTag\\"")
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED napi\_init.cpp)
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so)
    
2.  Add the following to the **build-profile.json5** file of the project.
    
    {
        "buildOption" : {
            "arkOptions" : {
                "runtimeOnly" : {
                    "sources": \[
                        "./src/main/ets/pages/plugin1.ets",
                        "./src/main/ets/pages/plugin2.ets"
                    \]
                }
            }
        }
    }
    

-   ArkTS sample code
    
    // index.ets
    import testNapi from "libentry.so"
    // Execute the GetLocation method in the plugin1 or plugin2 module.
    function getLocation(func: () => number) {
        return func();
    }
    testNapi.callFunctionInContext(getLocation)
    
    // ets/pages/plugin1.ets
    globalThis.a = 2000;
    
    export function GetLocation() : number {
        return globalThis.a;
    }
    
    // ets/pages/plugin2.ets
    globalThis.a = 3000;
    
    export function GetLocation() : number {
    return globalThis.a;
    }
