# How do I directly call ArkTS APIs in a C++ child thread on the native side without triggering callbacks on the ArkTS side?

Currently, the only supported approach is to trigger a native method from the ArkTS side and then call back to an ArkTS API.

**Reference**

[Typical Scenarios of Node-API](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/napi-scenarios)
