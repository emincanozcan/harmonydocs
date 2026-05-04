# What should I do if the values inside cannot be obtained after storing an object in AppStorage?

**Question**

Data stored in **AppStorage** cannot be obtained. An exception occurs when an object that contains a string array is stored.

**Solution**

When **AppStorage** is used with **PersistentStorage** to implement persistent storage of UI states, string data can be stored, but nested objects (object arrays and object attributes) are not supported. Because the framework cannot detect the value changes of nested objects (including arrays) in **AppStorage**, data cannot be written back to **PersistentStorage**.

**Reference**

[PersistentStorage: Persisting Application State](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-persiststorage#constraints)
