# How do I distinguish the ArrayBuffer and Uint8Array objects created by ArkTS in native code?

**Question**

How do I distinguish the **ArrayBuffer** and **Uint8Array** objects created by ArkTS in native code?

**Answer**

1.  Use [napi\_is\_arraybuffer](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-about-arraybuffer#napi_is_arraybuffer) to check whether the given object is an **ArrayBuffer**. If yes, **true** is returned.
2.  Use [napi\_is\_typedarray](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/use-napi-about-array#napi_is_typedarray) to check whether the given object is a **Uint8Array**. If yes, **true** is returned.
