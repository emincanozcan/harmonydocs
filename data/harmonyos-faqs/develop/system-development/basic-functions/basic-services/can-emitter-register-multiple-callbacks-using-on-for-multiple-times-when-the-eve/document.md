# Can Emitter register multiple callbacks using on() for multiple times when the eventId is the same?

**Answer**

When callbacks with the same **eventId** are registered for multiple times, if the associated callback objects are the same, only the first registered object is returned; if the associated callback objects are different, multiple registered objects are returned. The callback sequence is determined by **on()**. When use **off()** to unregister the callbacks, the **eventId** must match the callback object, otherwise, the operation fails.

**Reference**

[events.emitter (Emitter)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-emitter)
