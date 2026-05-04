# How do I trigger ArkTS callbacks in a C++ subthread since there is a restriction for the native thread to obtain env?

Use thread-safe functions to trigger ArkTS callbacks in C++ child threads. Native threads other than the main thread cannot directly use the NAPI functions that require **napi\_env** and **napi\_value**. Thread-safe functions can be called in these threads and executed in the main thread. Refer to the code snippet below.

Define a thread-safe function at the native entry to calculate the sum of two numbers.

napi\_threadsafe\_function tsfn;
using namespace std;
struct CallbackData {
    napi\_threadsafe\_function tsfn;
    napi\_async\_work work;
    double result = 0;
    double data\[2\] = {0};
};

static void CallJsFunction(napi\_env env, napi\_value callBack, \[\[maybe\_unused\]\] void \*context, void \*data) {
    CallbackData \*callbackData = reinterpret\_cast<CallbackData \*>(data);

    napi\_value callBackArgs = nullptr;
    napi\_create\_double(env, callbackData->result, &callBackArgs);
    napi\_value callBackResult = nullptr;
    napi\_call\_function(env, nullptr, callBack, 1, &callBackArgs,
                       &callBackResult); // Call the callback to send the result to the ArkTS side.
}

static void Thread\_Finalize\_CBFunction(napi\_env env, void \*finalize\_data, void \*finalize\_hint) {
    CallbackData \*callbackData = reinterpret\_cast<CallbackData \*>(finalize\_data);
    delete finalize\_data;
}

static void AddFunc(void \*data) {
    CallbackData \*callbackData = static\_cast<CallbackData \*>(data); // Parse the context, and process the service (add the two numbers).
    callbackData->result = callbackData->data\[0\] + callbackData->data\[1\]; // Place the result.
    napi\_call\_threadsafe\_function(callbackData->tsfn, data, napi\_tsfn\_blocking); // Call the thread-safe function.
    napi\_release\_threadsafe\_function(callbackData->tsfn, napi\_tsfn\_release);
}

static napi\_value AddTSFCallback(napi\_env env, napi\_callback\_info info) {
    size\_t argc = 3;
    napi\_value args\[3\] = {nullptr};

    napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    CallbackData \*callbackData = new CallbackData();
    napi\_get\_value\_double(env, args\[0\], &callbackData->data\[0\]);
    napi\_get\_value\_double(env, args\[1\], &callbackData->data\[1\]);

    napi\_value resourceName = nullptr;
    napi\_create\_string\_utf8(env, "Thread\_safe Function", NAPI\_AUTO\_LENGTH, &resourceName);

    // Create a thread-safe function object, and register and bind callback and call\_js\_cb.
    napi\_create\_threadsafe\_function(env, args\[2\], nullptr, resourceName, 0, 1, callbackData, Thread\_Finalize\_CBFunction, callbackData,
                                    CallJsFunction, &callbackData->tsfn);
    thread t(AddFunc, reinterpret\_cast<void \*>(callbackData)); // Create a C++ subthread to process service logic.
    t.detach();
    return nullptr;
}

Call the API of ArkTS.

import testNapi from 'libentry.so';

@Entry
@Component
struct Index {
  result: number = 0;
  // ...
    .onClick(() => {
      testNapi.addTSFCallback(2, 3, (nativeResult: number) => {
        this.result = nativeResult;
      });
    })

**Reference**

[Thread Safety Development Using Node-API](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-thread-safety)
