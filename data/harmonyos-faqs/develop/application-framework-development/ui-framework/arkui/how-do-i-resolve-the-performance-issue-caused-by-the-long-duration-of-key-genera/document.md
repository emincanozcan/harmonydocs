# How do I resolve the performance issue caused by the long duration of key generation in the third parameter of ForEach?

For performance issues with **ForEach** related to time consumption, pay attention to the [key generation rules](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-rendering-control-foreach#key-generation-rules), that is, the **KeyGenerator** function.

If the **KeyGenerator** function—the third parameter of ForEach—is not provided, the ArkUI framework uses the default key generation format **(item: any, index: number) => index + '\_' + JSON.stringify(item)**. This can affect rendering performance in complex object collections and complex interactions. To ensure unique keys for array items of the Object type, you are advised to use the unique IDs of objects as keys and not to use the index in the **KeyGenerator** function.
