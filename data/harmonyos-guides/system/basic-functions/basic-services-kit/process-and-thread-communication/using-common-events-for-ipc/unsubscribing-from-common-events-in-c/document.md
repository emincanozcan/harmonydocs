# Unsubscribing from Common Events in C

#### When to Use

After completing service requirements, subscribers need to unsubscribe from common events.

#### Available APIs

For details about the APIs, see [oh\_commonevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h).

| API | Description |
| :-- | :-- |
| [CommonEvent\_ErrCode OH\_CommonEvent\_UnSubscribe(const CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_unsubscribe) | Unsubscribes from a common event. |

#### How to Develop

1.  Include header files.
    
    #include "hilog/log.h"
    #include "BasicServicesKit/oh\_commonevent.h"
    
2.  Add dynamic link libraries to the CMake script.
    
    target\_link\_libraries(entry PUBLIC
        libace\_napi.z.so
        libhilog\_ndk.z.so
        libohcommonevent.so
    )
    
3.  Unsubscribe from a common event.
    
    After a subscriber subscribes to a common event and meets service requirements, the subscriber can use [OH\_CommonEvent\_UnSubscribe](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_unsubscribe) to unsubscribe from the event.
    
    void Unsubscribe(CommonEvent\_Subscriber \*subscriber)
    {
        // Unsubscribe from a common event by passing a subscriber.
        int32\_t ret = OH\_CommonEvent\_UnSubscribe(subscriber);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_UnSubscribe ret <%{public}d>.", ret);
    }
