# C++ Inter-Thread Data Sharing

When performing multithreaded computations at the C++ layer, an ArkTS execution environment must be created for each C++ thread to enable direct API calls. This prevents non-UI main threads from waiting for API results from the UI main thread when executing callbacks. Additionally, Sendable objects must be shared and manipulated across C++ threads.

To support these scenarios, C++ threads need the capability to create and invoke ArkTS, as well as share and manipulate Sendable objects across threads.

#### Calling ArkTS APIs on C++ Threads

For details about how to use Node-API to create an ArkTS runtime environment and call ArkTS APIs on C++ threads, see [Creating an ArkTS Runtime Environment Using Node-API](../../../../../../ndk-development/code-development/using-node-api/typical-node-api-use-cases/creating-an-arkts-runtime-environment-using-node-api/document.md).

The core code snippet is as follows:

ArkTS file definition

@Sendable
export class SendableObjTest {
  static newSendable() {
    return 1024;
  }
}

Native implementation to load ArkTS modules

#include <thread>

#include "napi/native\_api.h"

static void\* g\_serializationData = nullptr;
static void\* CreateEnvAndSendSendable(void\*)
{
    // 1. Create the ArkTS runtime environment.
    napi\_env env = nullptr;
    napi\_status ret = napi\_create\_ark\_runtime(&env);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 2. Load the custom module, assuming that SendableObjTest provides the newSendable function for creating Sendable objects.
    napi\_value test = nullptr;
    ret = napi\_load\_module\_with\_info(
        env, "entry/src/main/ets/pages/SendableObjTest", "com.example.myapplication/entry", &test);
    if (ret != napi\_ok) {
        std::abort();
    }
    napi\_value sendableObjTest = nullptr;
    ret = napi\_get\_named\_property(env, test, "SendableObjTest", &sendableObjTest);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 3. Use newSendable in ArkTS, assuming that the newSendable function in sendableObjTest returns a Sendable object.
    napi\_value newSendable = nullptr;
    ret = napi\_get\_named\_property(env, sendableObjTest, "newSendable", &newSendable);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 4. Call the newSendable function to return the newly created Sendable object and store it in result.
    napi\_value result = nullptr;
    ret = napi\_call\_function(env, sendableObjTest, newSendable, 0, nullptr, &result);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 5. Serialize the Sendable object.
    napi\_value undefined;
    napi\_get\_undefined(env, &undefined);
    ret = napi\_serialize(env, result, undefined, undefined, &g\_serializationData);
    if (ret != napi\_ok) {
        std::abort();
    }
    return nullptr;
}

The process consists of four steps: creating an execution environment, loading modules, searching for and calling functions (or directly creating Sendable objects through Node-API), and finally destroying the execution environment. For details about how to load modules, see [Loading a Module Using Node-API](../../../../../../ndk-development/code-development/using-node-api/typical-node-api-use-cases/loading-a-module-using-node-api/document.md). For details about how to search for and call functions and more Node-API capabilities, see [Node-API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/napi).

#### Manipulating Sendable Objects Across C++ Threads

After implementing the capabilities to call ArkTS APIs from C++, serialize and deserialize objects for cross-thread transfer. **napi\_value** is not thread-safe and therefore cannot be directly operated or shared across threads.

The following code example demonstrates how to serialize and deserialize objects. Since Sendable objects are passed by reference, serialization does not create an additional copy of the data but directly passes the object reference to the deserializing thread. This makes serialization and deserialization more efficient than non-Sendable objects.

ArkTS file definition

@Sendable
export class SendableObjTest {
  static newSendable() {
    return 1024;
  }
}

Native implementation for serialization and deserialization of Sendable objects

#include <thread>

#include "napi/native\_api.h"

static void\* g\_serializationData = nullptr;
static void\* CreateEnvAndSendSendable(void\*)
{
    // 1. Create the ArkTS runtime environment.
    napi\_env env = nullptr;
    napi\_status ret = napi\_create\_ark\_runtime(&env);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 2. Load the custom module, assuming that SendableObjTest provides the newSendable function for creating Sendable objects.
    napi\_value test = nullptr;
    ret = napi\_load\_module\_with\_info(
        env, "entry/src/main/ets/pages/SendableObjTest", "com.example.myapplication/entry", &test);
    if (ret != napi\_ok) {
        std::abort();
    }
    napi\_value sendableObjTest = nullptr;
    ret = napi\_get\_named\_property(env, test, "SendableObjTest", &sendableObjTest);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 3. Use newSendable in ArkTS, assuming that the newSendable function in sendableObjTest returns a Sendable object.
    napi\_value newSendable = nullptr;
    ret = napi\_get\_named\_property(env, sendableObjTest, "newSendable", &newSendable);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 4. Call the newSendable function to return the newly created Sendable object and store it in result.
    napi\_value result = nullptr;
    ret = napi\_call\_function(env, sendableObjTest, newSendable, 0, nullptr, &result);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 5. Serialize the Sendable object.
    napi\_value undefined;
    napi\_get\_undefined(env, &undefined);
    ret = napi\_serialize(env, result, undefined, undefined, &g\_serializationData);
    if (ret != napi\_ok) {
        std::abort();
    }
    return nullptr;
}

static void\* CreateEnvAndReceiveSendable(void\*)
{
    // 1. Create the ArkTS runtime environment.
    napi\_env env = nullptr;
    napi\_status ret = napi\_create\_ark\_runtime(&env);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 2. Deserialize the Sendable object and store it in result, which can then be manipulated via Node-API.
    napi\_value result = nullptr;
    ret = napi\_deserialize(env, g\_serializationData, &result);
    if (ret != napi\_ok) {
        std::abort();
    }
    // 3. Delete the serialization data.
    ret = napi\_delete\_serialization\_data(env, g\_serializationData);
    if (ret != napi\_ok) {
        std::abort();
    }
    napi\_valuetype valuetype0;
    napi\_typeof(env, result, &valuetype0);
    if (valuetype0 != napi\_number) {
        std::abort();
    }
    int value0;
    napi\_get\_value\_int32(env, result, &value0);
    // 1024 means the result is correct.
    if (value0 != 1024) {
        std::abort();
    }
    return nullptr;
}

static napi\_value TestSendSendable(\[\[maybe\_unused\]\] napi\_env env, \[\[maybe\_unused\]\] napi\_callback\_info info)
{
    std::thread t1(CreateEnvAndSendSendable, nullptr);
    t1.join();
    std::thread t2(CreateEnvAndReceiveSendable, nullptr);
    t2.join();
    return nullptr;
}

EXTERN\_C\_START
static napi\_value Init(napi\_env env, napi\_value exports)
{
    napi\_property\_descriptor desc\[\] = { { "testSendSendable", nullptr, TestSendSendable, nullptr, nullptr, nullptr,
        napi\_default, nullptr } };
    napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
    return exports;
}
EXTERN\_C\_END

static napi\_module demoModule = {
    .nm\_version = 1,
    .nm\_flags = 0,
    .nm\_filename = nullptr,
    .nm\_register\_func = Init,
    .nm\_modname = "entry",
    .nm\_priv = ((void\*)0),
    .reserved = { 0 },
};

extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void)
{
    napi\_module\_register(&demoModule);
}

export const testSendSendable: () => void;

UI main thread invocation

// Index.ets
import { hilog } from '@kit.PerformanceAnalysisKit';
import testNapi from 'libentry.so';
import { SendableObjTest } from './SendableObjTest'

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            SendableObjTest.newSendable()
            hilog.info(0x0000, 'testTag', 'Test send Sendable begin');
            testNapi.testSendSendable();
            hilog.info(0x0000, 'testTag', 'Test send Sendable end');
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}

The logic implementation of the entire process is as follows:

1.  In the UI main thread, create an ArkTS runtime environment and initiate a C++child thread to create a Sendable object and store the object in **result**. Serialize the Sendable object referenced by **result** into global serialization data **serializationData**.
    
2.  After the preceding steps are complete, initiate another C++ child thread. In this new thread, create the ArkTS runtime environment. Then, deserialize the Sendable object created in the UI main thread from **serializationData** using the deserialization interface and store it in **result**. This enables the transfer of Sendable objects across C++ thread. After deserialization, the deserialization data must be destroyed to prevent memory leaks. In this case, both the UI main thread and the child thread hold the Sendable object, which can be manipulated via Node-API, such as reading/writing or passing it to the ArkTS layer.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/drFtDiK0QhOuUtKxLaa44w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061924Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C48F23A3ADD77FC292DA989AB9BD41D1C93F2164135C582C3E7797808423443E)
    
    The object being manipulated must comply with the rules of Sendable objects. For details, see [Usage Rules and Constraints for Sendable](../../../inter-thread-communication/inter-thread-communication-objects/sendable-object/usage-rules-and-constraints-for-sendable/document.md).
