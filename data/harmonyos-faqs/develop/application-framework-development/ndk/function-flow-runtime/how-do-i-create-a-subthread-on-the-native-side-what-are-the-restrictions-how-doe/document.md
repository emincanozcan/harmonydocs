# How do I create a subthread on the native side? What are the restrictions? How does the native subthread communicate with the main thread?

Refer to the following code to call the function on the ArkTS side through a C++ subthread:

#include "napi/native\_api.h" 
#include "hilog/log.h" 
#include "thread" 
 
napi\_ref cbObj = nullptr; 
napi\_threadsafe\_function tsfn; 
#define NUMBER 666 
static void CallJs(napi\_env env, napi\_value js\_cb, void \*context, void \*data) { 
    napi\_get\_reference\_value(env, cbObj, &js\_cb); 
    napi\_value argv; 
    napi\_create\_int32(env, NUMBER, &argv); 
    napi\_value result = nullptr; 
    napi\_call\_function(env, nullptr, js\_cb, 1, &argv, &result); 
} 
static napi\_value ThreadsTest(napi\_env env, napi\_callback\_info info) { 
    size\_t argc = 1; 
    napi\_value js\_cb, work\_name; 
    napi\_status status; 
    status = napi\_get\_cb\_info(env, info, &argc, &js\_cb, nullptr, nullptr); 
    OH\_LOG\_INFO(LOG\_APP, "ThreadSafeTest 0: %{public}d", status == napi\_ok); 
    // Set initial\_refcount to 0 for a weak reference, >0 for a strong reference. 
    status = napi\_create\_reference(env, js\_cb, 1, &cbObj); 
    OH\_LOG\_INFO(LOG\_APP, "napi\_create\_reference of js\_cb to cbObj: %{public}d", status == napi\_ok); 
    status = napi\_create\_string\_utf8(env, "Work Item", NAPI\_AUTO\_LENGTH, &work\_name); 
    status = napi\_create\_threadsafe\_function(env, js\_cb, NULL, work\_name, 0, 1, NULL, NULL, NULL, CallJs, &tsfn); 
    OH\_LOG\_INFO(LOG\_APP, "napi\_create\_threadsafe\_function : %{public}d", status == napi\_ok); 
    std::thread t(\[\]() { 
        std::thread::id this\_id = std::this\_thread::get\_id(); 
        OH\_LOG\_INFO(LOG\_APP, "thread0 %{public}d.\\n", this\_id); 
        napi\_status status; 
        status = napi\_acquire\_threadsafe\_function(tsfn); 
        OH\_LOG\_INFO(LOG\_APP, "thread : %{public}d", status == napi\_ok); 
        napi\_call\_threadsafe\_function(tsfn, NULL, napi\_tsfn\_blocking); 
    }); 
    t.detach(); 
    return NULL; 
}
