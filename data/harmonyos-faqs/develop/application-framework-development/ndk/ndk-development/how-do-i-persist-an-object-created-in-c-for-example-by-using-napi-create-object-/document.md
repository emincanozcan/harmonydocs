# How do I persist an object created in C++ (for example, by using **napi\_create\_object**) or a JS value to be passed as a parameter? How do I implement automatic increment and decrement of the reference count?

To hold an object persistently, use **napi\_create\_reference** to create a strong reference and then save the reference for use. To destroy a reference, use **napi\_delete\_reference**. To increment the reference count, use **napi\_reference\_ref**; to decrement the reference count, use **napi\_reference\_unref**.

**Reference**

[Performing Lifecycle Management Using Node-API](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-life-cycle)
