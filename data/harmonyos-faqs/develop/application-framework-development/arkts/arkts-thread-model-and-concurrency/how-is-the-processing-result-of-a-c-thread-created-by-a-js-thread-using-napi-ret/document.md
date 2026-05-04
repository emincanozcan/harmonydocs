# How is the processing result of a C++ thread created by a JS thread using NAPI returned to the JS thread?

Use **napi\_create\_threadsafe\_function** to create a function that can be called by any thread in the JS thread. Call **napi\_call\_threadsafe\_function** in the C++ thread to return the result to the main thread.

**Reference**

[Thread Safety Development Using Node-API](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-thread-safety)
