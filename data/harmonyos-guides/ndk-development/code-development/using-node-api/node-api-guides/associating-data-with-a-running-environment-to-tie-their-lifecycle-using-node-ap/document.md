# Associating Data with a Running Environment to Tie Their Lifecycle Using Node-API

#### Introduction

Node-API provides APIs to associate specific data with the currently running environment so that the data can be retrieved later when required.

#### Basic Concepts

By associating the data with the currently running environment, the C++ data struct is associated with that of the environment. This means the associated data remains valid as long as the running environment exists.

#### Available APIs

The following table lists the APIs.

| API | Description |
| :-- | :-- |
| napi\_set\_instance\_data | Associates data with the currently running environment. |
| napi\_get\_instance\_data | Retrieves the data that was previously associated with the currently running environment. |

#### Example

For details about the Node-API development process, see [Node-API Development Process](../../node-api-development-process/document.md). This document describes only the related C++ and ArkTS code.

## napi\_set\_instance\_data

Associate data with the currently running environment.

CPP code

#include "napi/native\_api.h"

// Define a struct to store instance data.
struct InstanceData {
    int32\_t value;
};

// Callback to be invoked to clear the instance data when the object is released.
void FinalizeCallback(napi\_env env, void \*finalizeData, void \*finalizeHint)
{
    if (finalizeData) {
        InstanceData \*data = reinterpret\_cast<InstanceData \*>(finalizeData);
        // Release the memory and clear the address pointed by the pointer.
        delete (data);
    }
}

// napi\_set\_instance\_data
static napi\_value SetInstanceData(napi\_env env, napi\_callback\_info info)
{
    size\_t argc = 1;
    napi\_value argv\[1\];
    napi\_get\_cb\_info(env, info, &argc, argv, nullptr, nullptr);
    int32\_t instanceDataValue;
    napi\_get\_value\_int32(env, argv\[0\], &instanceDataValue);
    InstanceData \*instanceData = new InstanceData;
    instanceData->value = instanceDataValue;
    // Call napi\_set\_instance\_data to associate the instance data with the Node-API environment and specify the FinalizeCallback function.
    napi\_status status = napi\_set\_instance\_data(env, instanceData, FinalizeCallback, nullptr);
    if (status != napi\_ok) {
        delete instanceData;
        napi\_throw\_error(env, nullptr, "Test Node-API napi\_set\_instance\_data failed");
        return nullptr;
    }
    bool success = true;
    napi\_value result = nullptr;
    napi\_get\_boolean(env, success, &result);
    return result;
}

API declaration

export const setInstanceData: (data: number) => boolean | undefined; // napi\_set\_instance\_data

ArkTS code

// napi\_set\_instance\_data
let data = 5;
let value = testNapi.setInstanceData(data);
hilog.info(0x0000, 'testTag', 'Test Node-API napi\_set\_instance\_data:%{public}s', value);

## napi\_get\_instance\_data

Retrieves the data that was previously associated with the currently running environment.

CPP code

// napi\_get\_instance\_data
static napi\_value GetInstanceData(napi\_env env, napi\_callback\_info info)
{
    InstanceData \*resData = nullptr;
    // Call napi\_get\_instance\_data to obtain the data.
    napi\_status status = napi\_get\_instance\_data(env, (void \*\*)&resData);
    if (status != napi\_ok) {
        return nullptr;
    }

    if (resData == nullptr) {
        napi\_throw\_error(env, nullptr, "Instance data not set or already freed");
        return nullptr;
    }
    napi\_value result = nullptr;
    napi\_create\_int32(env, resData->value, &result);
    return result;
}

API declaration

export const getInstanceData: () => number | undefined; // napi\_get\_instance\_data

ArkTS code

// napi\_get\_instance\_data
let data = 5;
testNapi.setInstanceData(data);
let value = testNapi.getInstanceData();
hilog.info(0x0000, 'testTag', 'Test Node-API napi\_set\_instance\_data:%{public}d', value);

To print logs in the native CPP, add the following information to the **CMakeLists.txt** file and add the header file by using **#include "hilog/log.h"**.

// CMakeLists.txt
add\_definitions( "-DLOG\_DOMAIN=0xd0d0" )
add\_definitions( "-DLOG\_TAG=\\"testTag\\"" )
target\_link\_libraries(entry PUBLIC libace\_napi.z.so libhilog\_ndk.z.so)
