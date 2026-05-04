# How do I ensure the application compatibility if the libc++ version of the HAR is different from that of the project?

**Question**

What happens if the libc++ version of the HAR is different from that of the project?

**Answer**

For the HAR:

If the ohpm version is 1.5 or later and the project depends on different versions of a third-party library, the latest version will be installed. For details, see [resolve\_conflict](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-ohpmrc#section368717475562).

For the SDK:

The libc++ library to be imported to the SDK depends on the SDK packaging policy. The libc++ libraries of different versions may exist in different SDKs. You can specify the libc++ library to be linked.

You can use the **set(CMAKE\_CXX\_STANDARD xxx)** method to specify the version. For details, see [How do I change the C++ version supported by a project?](../how-do-i-change-the-c-version-supported-by-a-project/document.md).
