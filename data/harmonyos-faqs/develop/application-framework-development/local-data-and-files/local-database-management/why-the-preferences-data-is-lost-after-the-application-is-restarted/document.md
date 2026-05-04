# Why the preferences data is lost after the application is restarted?

The preferences data is lost because it is not persisted. To persist preferences data, call **preferences.flush()** after **preferences.put(key, value)**. If **flush()** is not called, the preferences data may be stored only in the memory and not written to the persistent storage. As a result, the preferences data is lost after the application exits.

**Reference**

[Persisting User Preferences (ArkTS)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/data-persistence-by-preferences)
