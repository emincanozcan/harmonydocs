# Subscribing to Common Events in C

#### When to Use

A subscriber created using [OH\_CommonEvent\_CreateSubscriber](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createsubscriber) can subscribe to a common event. If a subscribed event is published, the subscriber will receive the event and its parameters. Also, the subscriber object can be used to further process ordered common events.

#### Available APIs

For details about the APIs, see [oh\_commonevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h).

| API | Description |
| :-- | :-- |
| [CommonEvent\_SubscribeInfo\* OH\_CommonEvent\_CreateSubscribeInfo(const char\* events\[\], int32\_t eventsNum)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createsubscribeinfo) | Creates subscriber information. |
| [void OH\_CommonEvent\_DestroySubscribeInfo(CommonEvent\_SubscribeInfo\* info)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroysubscribeinfo) | Destroys the subscriber information. |
| [CommonEvent\_Subscriber\* OH\_CommonEvent\_CreateSubscriber(const CommonEvent\_SubscribeInfo\* info, CommonEvent\_ReceiveCallback callback)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createsubscriber) | Creates a subscriber. |
| [void OH\_CommonEvent\_DestroySubscriber(CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroysubscriber) | Destroys a subscriber. |
| [CommonEvent\_ErrCode OH\_CommonEvent\_Subscribe(const CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_subscribe) | Subscribes to an event. |
| [bool OH\_CommonEvent\_AbortCommonEvent(CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_abortcommonevent) | Sets whether to abort an ordered common event. |
| [bool OH\_CommonEvent\_ClearAbortCommonEvent(CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_clearabortcommonevent) | Sets whether to clear the abort state of an ordered common event. |
| [bool OH\_CommonEvent\_FinishCommonEvent(CommonEvent\_Subscriber\* subscriber)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_finishcommonevent) | Sets whether to finish processing an ordered common event. |

#### How to Develop

1.  Include header files.
    
    #include <cstdint>
    #include <cstring>
    #include "hilog/log.h"
    #include "BasicServicesKit/oh\_commonevent.h"
    
2.  Add dynamic link libraries to the CMake script.
    
    target\_link\_libraries(entry PUBLIC
        libace\_napi.z.so
        libhilog\_ndk.z.so
        libohcommonevent.so
    )
    
3.  Create subscriber information.
    
    Use [OH\_CommonEvent\_CreateSubscribeInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createsubscribeinfo) to create subscriber information.
    
    CommonEvent\_SubscribeInfo \*CreateSubscribeInfo(const char \*events\[\], int32\_t eventsNum, const char \*permission,
                                                   const char \*bundleName)
    {
        int32\_t ret = -1;
        // Create subscriber information.
        CommonEvent\_SubscribeInfo \*info = OH\_CommonEvent\_CreateSubscribeInfo(events, eventsNum);
    
        // Set the publisher permission.
        ret = OH\_CommonEvent\_SetPublisherPermission(info, permission);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublisherPermission ret <%{public}d>.", ret);
    
        // Set the publisher bundle name.
        ret = OH\_CommonEvent\_SetPublisherBundleName(info, bundleName);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublisherBundleName ret <%{public}d>.", ret);
        return info;
    }
    
    // Destroy the subscriber information.
    void DestroySubscribeInfo(CommonEvent\_SubscribeInfo \*info)
    {
        OH\_CommonEvent\_DestroySubscribeInfo(info);
        info = nullptr;
    }
    
4.  Create a subscriber.
    
    When creating a subscriber, pass in [CommonEvent\_ReceiveCallback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#commonevent_receivecallback). When the event is published, the subscriber receives [CommonEvent\_RcvData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#structs).
    
    // Common event callback.
    void OnReceive(const CommonEvent\_RcvData \*data)
    {
        // Obtain the name of a common event.
        const char \*event = OH\_CommonEvent\_GetEventFromRcvData(data);
    
        // Obtain the result code of a common event.
        int code = OH\_CommonEvent\_GetCodeFromRcvData(data);
    
        // Obtain the custom result data of a common event.
        const char \*retData = OH\_CommonEvent\_GetDataStrFromRcvData(data);
    
        // Obtain the bundle name of a common event.
        const char \*bundle = OH\_CommonEvent\_GetBundleNameFromRcvData(data);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST",
                     "event: %{public}s, code: %{public}d, data: %{public}s, bundle: %{public}s", event, code, retData,
                     bundle);
    }
    
    Use [CommonEvent\_Parameters](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#variables) to pass in a key to obtain the additional information.
    
    void GetParameters(const CommonEvent\_RcvData \*data)
    {
        // Obtain the additional information of a common event.
        bool exists = false;
        const CommonEvent\_Parameters \*parameters = OH\_CommonEvent\_GetParametersFromRcvData(data);
    
        // Check whether the additional information of a common event contains a KV pair.
        exists = OH\_CommonEvent\_HasKeyInParameters(parameters, "intKey");
        // Obtain the int data from the additional information of a common event.
        int intValue = OH\_CommonEvent\_GetIntFromParameters(parameters, "intKey", 10);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "exists = %{public}d, intValue = %{public}d", exists, intValue);
    
        // Note: In addition to int, the following data types of additional information of a common event can be obtained by calling the corresponding HarmonyOS APIs:
        // - Basic types: Boolean (OH\_CommonEvent\_GetBoolFromParameters), long (OH\_CommonEvent\_GetLongFromParameters),
        // double (OH\_CommonEvent\_GetDoubleFromParameters), and char (OH\_CommonEvent\_GetCharFromParameters)
        // -
        // Array types: int array (OH\_CommonEvent\_GetIntArrayFromParameters), long array (OH\_CommonEvent\_GetLongArrayFromParameters),
        // double array (OH\_CommonEvent\_GetDoubleArrayFromParameters), char array (OH\_CommonEvent\_GetCharArrayFromParameters),
        // and Boolean array (OH\_CommonEvent\_GetBoolArrayFromParameters)
        // Check whether the key exists using OH\_CommonEvent\_HasKeyInParameters for all types to avoid operation failures.
    }
    
    Create a subscriber through [OH\_CommonEvent\_CreateSubscriber](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createsubscriber), and pass in [CommonEvent\_SubscribeInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#structs) and the **OnReceive** callback function defined in step 4.
    
    // Create a subscriber.
    CommonEvent\_Subscriber \*CreateSubscriber(CommonEvent\_SubscribeInfo \*info)
    {
        return OH\_CommonEvent\_CreateSubscriber(info, OnReceive);
    }
    
    // Destroy a subscriber.
    void DestroySubscriber(CommonEvent\_Subscriber \*Subscriber)
    {
        OH\_CommonEvent\_DestroySubscriber(Subscriber);
        Subscriber = nullptr;
    }
    
5.  Subscribe to an event.
    
    Use [OH\_CommonEvent\_Subscribe](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_subscribe) to subscribe to an event.
    
    void Subscribe(CommonEvent\_Subscriber \*subscriber)
    {
        // Subscribe to an event by passing a subscriber.
        int32\_t ret = OH\_CommonEvent\_Subscribe(subscriber);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_Subscribe ret <%{public}d>.", ret);
    }
    
6.  (Optional) Further process the subscribed event if this event is an ordered common event.
    
    Based on the priority set by the subscriber, the common event is preferentially sent to the subscriber with a higher priority. After the subscriber successfully receives the event, the public event is sent to the subscriber with a lower priority. Subscribers with the same priority receive common events in a random order.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/0q3Vae9BS4iciUI_y1Fksg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062020Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=38948B27C3DAAB616FCEF67BC53A12C3863D9C7E79DD07765FD6CED1B63ABFAD)
    
    After receiving a common event, the subscriber can further process the ordered common event through the following API.
    
    -   Abort an ordered common event.
        
        Use [OH\_CommonEvent\_AbortCommonEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_abortcommonevent) and [OH\_CommonEvent\_FinishCommonEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_finishcommonevent) together to abort an ordered common event so that this event is not published to the next subscriber.
        
        void AbortCommonEvent(CommonEvent\_Subscriber \*subscriber)
        {
            // Check whether the event is an ordered common event.
            if (!OH\_CommonEvent\_IsOrderedCommonEvent(subscriber)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "Not ordered common event.");
                return;
            }
            // Abort an ordered common event.
            if (OH\_CommonEvent\_AbortCommonEvent(subscriber)) {
                if (OH\_CommonEvent\_FinishCommonEvent(subscriber)) {
                    // Obtain the result of the abort state of an ordered common event.
                    OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "Abort common event success, Get abort <%{public}d>.",
                                 OH\_CommonEvent\_GetAbortCommonEvent(subscriber));
                }
            } else {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 1, "CES\_TEST", "Abort common event failed.");
            }
        }
        
    -   Clear the abort state of an ordered common event.
        
        Use [OH\_CommonEvent\_ClearAbortCommonEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_clearabortcommonevent) and [OH\_CommonEvent\_FinishCommonEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_finishcommonevent) together to clear the abort state of an ordered common event so that this event can be published to the next subscriber.
        
        void ClearAbortCommonEvent(CommonEvent\_Subscriber \*subscriber)
        {
            // Check whether the event is an ordered common event.
            if (!OH\_CommonEvent\_IsOrderedCommonEvent(subscriber)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "Not ordered common event.");
                return;
            }
            // Abort an ordered common event.
            if (!OH\_CommonEvent\_AbortCommonEvent(subscriber)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 1, "CES\_TEST", "Abort common event failed.");
                return;
            }
            // Clear the abort state of an ordered event.
            if (OH\_CommonEvent\_ClearAbortCommonEvent(subscriber)) {
                if (OH\_CommonEvent\_FinishCommonEvent(subscriber)) {
                    // Obtain the result of the abort state of an ordered common event.
                    OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "Clear abort common event success, Get abort <%{public}d>.",
                                 OH\_CommonEvent\_GetAbortCommonEvent(subscriber));
                }
            } else {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 1, "CES\_TEST", "Clear abort common event failed.");
            }
        }
        
    -   Modify the content of an ordered common event.
        
        Use [OH\_CommonEvent\_SetCodeToSubscriber](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_setcodetosubscriber) and [OH\_CommonEvent\_SetDataToSubscriber](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_setdatatosubscriber) to set the code and data of an ordered common event.
        
        void SetToSubscriber(CommonEvent\_Subscriber \*subscriber, const int32\_t code, const char \*data)
        {
            // Set the result code for an ordered common event.
            if (!OH\_CommonEvent\_SetCodeToSubscriber(subscriber, code)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 1, "CES\_TEST", "OH\_CommonEvent\_SetCodeToSubscriber failed.");
                return;
            }
            // Set the result data for an ordered common event.
            size\_t dataLength = strlen(data);
            if (!OH\_CommonEvent\_SetDataToSubscriber(subscriber, data, dataLength)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 1, "CES\_TEST", "OH\_CommonEvent\_SetDataToSubscriber failed.");
                return;
            }
        }
        
        void GetFromSubscriber(CommonEvent\_Subscriber \*subscriber)
        {
            // Obtain the result data and code of an ordered common event.
            const char \*data = OH\_CommonEvent\_GetDataFromSubscriber(subscriber);
            int32\_t code = OH\_CommonEvent\_GetCodeFromSubscriber(subscriber);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "Subscriber data <%{public}s>, code <%{public}d>.", data, code);
        }
