# After **emitter.off** is called to unsubscribe from an event, will all pages that have subscribed to the event no longer receive it?

Yes. After **emitter.off** is called to unsubscribe from an event, all pages that have subscribed to the event will no longer receive the event.

The code snippet is as follows:

emitter.off(1);

**Reference**

[emitter.off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-emitter#emitteroff)
