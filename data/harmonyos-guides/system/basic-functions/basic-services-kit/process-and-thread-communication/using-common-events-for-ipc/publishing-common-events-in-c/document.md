# Publishing Common Events in C

#### When to Use

You can use the [OH\_CommonEvent\_Publish](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publish) and [OH\_CommonEvent\_PublishWithInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publishwithinfo) methods to publish a common event, which can carry data for subscribers to parse and process.

#### Available APIs

For details about the APIs, see [oh\_commonevent.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h).

| API | Description |
| :-- | :-- |
| [struct CommonEvent\_PublishInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-commonevent-publishinfo) | Defines the property object used for publishing a common event. |
| [CommonEvent\_ErrCode OH\_CommonEvent\_Publish(const char\* event)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publish) | Publishes a common event. |
| [CommonEvent\_ErrCode OH\_CommonEvent\_PublishWithInfo(const char\* event, const CommonEvent\_PublishInfo\* info)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publishwithinfo) | Publishes a common event with specified properties. |
| [CommonEvent\_PublishInfo\* OH\_CommonEvent\_CreatePublishInfo(bool ordered)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createpublishinfo) | Creates a property object of a common event. |
| [void OH\_CommonEvent\_DestroyPublishInfo(CommonEvent\_PublishInfo\* info)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroypublishinfo) | Destroys a property object of a common event. |
| [CommonEvent\_Parameters\* OH\_CommonEvent\_CreateParameters()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createparameters) | Creates an additional information object of a common event. |
| [void OH\_CommonEvent\_DestroyParameters(CommonEvent\_Parameters\* param)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroyparameters) | Destroys an additional information object of a common event. |

#### How to Develop

1.  Include header files.
    
    #include <cstdint>
    #include <cstring>
    #include "hilog/log.h"
    #include "BasicServicesKit/oh\_commonevent.h"
    
    const long PARAM\_LONG\_VALUE1 = 2147483646;
    const long PARAM\_LONG\_VALUE2 = 2147483645;
    const long PARAM\_LONG\_VALUE3 = 555;
    const double PARAM\_DOUBLE\_VALUE1 = 11.22;
    const double PARAM\_DOUBLE\_VALUE2 = 33.44;
    const double PARAM\_DOUBLE\_VALUE3 = 55.66;
    const int PARAM\_INT\_VALUE1 = 10;
    const int PARAM\_INT\_VALUE2 = 123;
    const int PARAM\_INT\_VALUE3 = 234;
    const int PARAM\_INT\_VALUE4 = 567;
    
2.  Add dynamic link libraries to the CMake script.
    
    target\_link\_libraries(entry PUBLIC
        libace\_napi.z.so
        libhilog\_ndk.z.so
        libohcommonevent.so
    )
    
3.  (Optional) Create a property object of a common event.
    
    When publishing a common event that carries data, you need to create a property object of the common event using [OH\_CommonEvent\_CreatePublishInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_createpublishinfo) and set the properties using the following APIs:
    
    // Create and add additional information of common event properties.
    CommonEvent\_Parameters \*CreateParameters()
    {
        int32\_t ret = -1;
        // Create the additional information of a common event.
        CommonEvent\_Parameters \*param = OH\_CommonEvent\_CreateParameters();
    
        // Set the additional information and key of the int type.
        ret = OH\_CommonEvent\_SetIntToParameters(param, "intKey", PARAM\_INT\_VALUE1);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetIntToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the int array type.
        int intArray\[\] = {PARAM\_INT\_VALUE2, PARAM\_INT\_VALUE3, PARAM\_INT\_VALUE4};
        size\_t arraySize = sizeof(intArray) / sizeof(intArray\[0\]);
        ret = OH\_CommonEvent\_SetIntArrayToParameters(param, "intArrayKey", intArray, arraySize);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetIntArrayToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the long type.
        ret = OH\_CommonEvent\_SetLongToParameters(param, "longKey", PARAM\_LONG\_VALUE1);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetLongToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the long array type.
        long longArray\[\] = {PARAM\_LONG\_VALUE1, PARAM\_LONG\_VALUE3, PARAM\_LONG\_VALUE2};
        ret = OH\_CommonEvent\_SetLongArrayToParameters(param, "longArrayKey", longArray, arraySize);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetLongArrayToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the double type.
        ret = OH\_CommonEvent\_SetDoubleToParameters(param, "doubleKey", PARAM\_DOUBLE\_VALUE1);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetDoubleToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the double array type.
        double doubleArray\[\] = {PARAM\_DOUBLE\_VALUE1, PARAM\_DOUBLE\_VALUE2, PARAM\_DOUBLE\_VALUE3};
        ret = OH\_CommonEvent\_SetDoubleArrayToParameters(param, "doubleArrayKey", doubleArray, arraySize);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetDoubleArrayToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the Boolean type.
        ret = OH\_CommonEvent\_SetBoolToParameters(param, "boolKey", true);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetBoolToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the Boolean array type.
        bool boolArray\[\] = {true, false, true};
        ret = OH\_CommonEvent\_SetBoolArrayToParameters(param, "boolArrayKey", boolArray, arraySize);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetBoolArrayToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the char type.
        ret = OH\_CommonEvent\_SetCharToParameters(param, "charKey", 'A');
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetCharToParameters ret <%{public}d>.", ret);
    
        // Set the additional information and key of the char array type.
        const char \*value = "Char Array";
        size\_t valueLength = strlen(value);
        ret = OH\_CommonEvent\_SetCharArrayToParameters(param, "charArrayKey", value, valueLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetCharArrayToParameters ret <%{public}d>.", ret);
        return param;
    }
    
    // Set common event properties.
    void SetPublishInfo(const char \*bundleName, const char \*permissions\[\], int32\_t num, const int32\_t code,
                        const char \*data)
    {
        int32\_t ret = -1;
        // Create publishInfo. Setting the value to true indicates an ordered common event; false indicates an unordered common event.
        CommonEvent\_PublishInfo \*info = OH\_CommonEvent\_CreatePublishInfo(true);
    
        // Set the bundle name of a common event.
        ret = OH\_CommonEvent\_SetPublishInfoBundleName(info, bundleName);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublishInfoBundleName ret <%{public}d>.", ret);
    
        // Set the common event permission. The parameters consist of the permission array and the number of permissions.
        ret = OH\_CommonEvent\_SetPublishInfoPermissions(info, permissions, num);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublishInfoPermissions ret <%{public}d>.", ret);
    
        // Set the result code of a common event.
        ret = OH\_CommonEvent\_SetPublishInfoCode(info, code);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublishInfoCode ret <%{public}d>.", ret);
    
        // Set the result data of a common event.
        size\_t dataLength = strlen(data);
        ret = OH\_CommonEvent\_SetPublishInfoData(info, data, dataLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublishInfoData ret <%{public}d>.", ret);
    
        // Set the additional information of a common event.
        CommonEvent\_Parameters \*param = CreateParameters();
        ret = OH\_CommonEvent\_SetPublishInfoParameters(info, param);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_SetPublishInfoParameters ret <%{public}d>.", ret);
    }
    
4.  Publish a common event.
    
    -   Use [OH\_CommonEvent\_Publish](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publish) to publish common events that do not carry information.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/v-kyMYgjQ3a3Fy4HShaSUA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062020Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EBE1A34316F242816BF43F0FFE98B76F205AF2E5495F6126B0376A6334B1F703)
        
        Common events that do not carry information can be published only as unordered common events.
        
        void Publish(const char \*event)
        {
            int32\_t ret = OH\_CommonEvent\_Publish(event);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_Publish ret <%{public}d>.", ret);
        }
        
    -   Use [OH\_CommonEvent\_PublishWithInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_publishwithinfo) to publish common events that carry information.
        
        void PublishWithInfo(const char \*event, CommonEvent\_PublishInfo \*info)
        {
            // Create a common event with the property object.
            int32\_t ret = OH\_CommonEvent\_PublishWithInfo(event, info);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 1, "CES\_TEST", "OH\_CommonEvent\_PublishWithInfo ret <%{public}d>.", ret);
        }
        
5.  Destroy a common event object.
    
    If the created common event object is no longer used to publish a common event, destroy the **CommonEvent\_Parameters** object by using [OH\_CommonEvent\_DestroyParameters](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroyparameters), and then destroy the common event object by using [OH\_CommonEvent\_DestroyPublishInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-commonevent-h#oh_commonevent_destroypublishinfo).
    
    void DestroyPublishInfo(CommonEvent\_Parameters \*param, CommonEvent\_PublishInfo \*info)
    {
        // First, destroy Parameters.
        OH\_CommonEvent\_DestroyParameters(param);
        param = nullptr;
        // Second, destroy PublishInfo.
        OH\_CommonEvent\_DestroyPublishInfo(info);
        info = nullptr;
    }
