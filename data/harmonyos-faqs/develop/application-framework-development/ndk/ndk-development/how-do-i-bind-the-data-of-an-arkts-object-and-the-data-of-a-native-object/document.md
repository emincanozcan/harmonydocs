# How do I bind the data of an ArkTS object and the data of a native object?

To bind the data of an ArkTS object and a native object, call the constructor declared at the native side from the ArkTS side to construct an object, parse the parameters of the constructor at the native side, and return the object to the ArkTS side. When **napi\_wrap** is used to bind an ArkTS object and a native object, you can transfer **nullptr** in the last parameter of **napi\_wrap()**. In this case, the created **napi\_ref** is a weak reference, which is managed by the system and does not need manual release. If **napi\_wrap()** needs to receive the created **napi\_ref**, the last parameter is not **nullptr**. In this case, the returned **napi\_ref** is a strong reference and needs to be manually released by calling **napi\_remove\_wrap()**. Otherwise, memory leaks may occur.

**Reference**

[Wrapping a Native Object in an ArkTS Object](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-object-wrap)
