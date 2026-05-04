# Creating a Sendable Strong Reference to an ArkTS Object Using Node-API Extension APIs

HarmonyOS APIs provide the capability of sharing strong references across ArkTS threads in the same process. Unlike **napi\_ref**, **napi\_sendable\_ref** supports operations across ArkTS threads, but also has some restrictions.

#### When to Use

You can use the **napi\_create\_strong\_sendable\_reference** API to create a Sendable strong reference to a Sendable ArkTS object, use the **napi\_get\_strong\_sendable\_reference\_value** API to obtain the referenced ArkTS object, and use the **napi\_delete\_strong\_sendable\_reference** API to delete the Sendable strong reference. These operations can be performed in the same ArkTS thread or different ArkTS threads.

#### Available APIs

| API | Description |
| :-- | :-- |
| [napi\_create\_strong\_sendable\_reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/napi#napi_create_strong_sendable_reference) | Creates a Sendable strong reference to a Sendable ArkTS object. |
| napi\_delete\_strong\_sendable\_reference | Deletes a Sendable strong reference. |
| napi\_get\_strong\_sendable\_reference\_value | Obtains the ArkTS object value associated with a Sendable strong reference. |

#### Sample Code

-   Module registration
    
    // napi\_init.cpp
    #include "napi/native\_api.h"
    #include <cstdlib>
    #include <thread>
    
    #define ASSERT\_EQ(a, b) \\
    do {                    \\
       if (a != b) {        \\
          std::abort();     \\
       }                    \\
    } while(0)
    
    #define ASSERT\_CHECK\_CALL(a) ASSERT\_EQ(a, napi\_ok)
    
    napi\_sendable\_ref sRef = nullptr;
    static napi\_value CreateSendableRef(napi\_env env, napi\_callback\_info info)
    {
       size\_t argc = 1;
       napi\_value args\[1\] = {nullptr};
    
       ASSERT\_CHECK\_CALL(napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr));
       ASSERT\_CHECK\_CALL(napi\_create\_strong\_sendable\_reference(env, args\[0\], &sRef));
       
       napi\_value str = nullptr;
       ASSERT\_CHECK\_CALL(napi\_create\_string\_utf8(env, "success", NAPI\_AUTO\_LENGTH, &str));
       return str;
    }
    
    static napi\_value GetAndModifySendableRefValueInArkRuntime(napi\_env env, napi\_callback\_info info)
    {
       // The service logic of the caller in the main thread is omitted here.
       // ...
       
       // Simulate the caller to obtain the shared object in napi\_sendable\_ref on another ArkTS thread.
       std::thread t1(\[\]() {
          napi\_env newEnv = nullptr;
          ASSERT\_CHECK\_CALL(napi\_create\_ark\_runtime(&newEnv));
          napi\_handle\_scope scope = nullptr;
          ASSERT\_CHECK\_CALL(napi\_open\_handle\_scope(newEnv, &scope));
          if (!sRef) {
             std::abort();
          }
          napi\_value sObj = nullptr;
          ASSERT\_CHECK\_CALL(napi\_get\_strong\_sendable\_reference\_value(newEnv, sRef, &sObj));
          
          // Verify the sObj content.
          napi\_value numValue = nullptr;
          ASSERT\_CHECK\_CALL(napi\_get\_named\_property(newEnv, sObj, "num", &numValue));
          int32\_t num = 0;
          ASSERT\_CHECK\_CALL(napi\_get\_value\_int32(newEnv, numValue, &num));
          ASSERT\_EQ(num, 1111);
          
          // Modify the sObj content.
          napi\_value newNum = nullptr;
          ASSERT\_CHECK\_CALL(napi\_create\_int32(newEnv, num \* 2, &newNum));
          ASSERT\_CHECK\_CALL(napi\_set\_named\_property(newEnv, sObj, "num", newNum));
          ASSERT\_CHECK\_CALL(napi\_close\_handle\_scope(newEnv, scope));
          ASSERT\_CHECK\_CALL(napi\_destroy\_ark\_runtime(&newEnv));
       });
       t1.join();
    
       napi\_value str = nullptr;
       ASSERT\_CHECK\_CALL(napi\_create\_string\_utf8(env, "success", NAPI\_AUTO\_LENGTH, &str));
       return str;
    }
    
    static napi\_value GetSendableRefValueInWorkerOrTaskpool(napi\_env env, napi\_callback\_info info)
    {
       // The service logic of the caller in the worker/taskpool thread is omitted here.
       // ...
    
       // Simulate the caller to obtain the shared object in napi\_sendable\_ref on another worker/taskpool thread.
       if (!sRef) {
          napi\_value undefined = nullptr;
          napi\_get\_undefined(env, &undefined);
          return undefined;
       }
       napi\_value sObj = nullptr;
       ASSERT\_CHECK\_CALL(napi\_get\_strong\_sendable\_reference\_value(env, sRef, &sObj));
    
       // Verify the sObj content.
       napi\_value numValue = nullptr;
       ASSERT\_CHECK\_CALL(napi\_get\_named\_property(env, sObj, "num", &numValue));
       int32\_t num = 0;
       ASSERT\_CHECK\_CALL(napi\_get\_value\_int32(env, numValue, &num));
       ASSERT\_EQ(num, 1111);
    
       return sObj;
    }
    
    static napi\_value CheckAndDeleteSendableRef(napi\_env env, napi\_callback\_info info)
    {
       if (!sRef) {
          napi\_value undefined = nullptr;
          ASSERT\_CHECK\_CALL(napi\_get\_undefined(env, &undefined));
          return undefined;
       }
    
       // You can also verify and delete the reference in the ArkTS thread. In this example, the main thread is used.
       // Verify the sObj content.
       napi\_value sObj = nullptr;
       ASSERT\_CHECK\_CALL(napi\_get\_strong\_sendable\_reference\_value(env, sRef, &sObj));
       napi\_value numValue = nullptr;
       ASSERT\_CHECK\_CALL(napi\_get\_named\_property(env, sObj, "num", &numValue));
       int32\_t num = 0;
       ASSERT\_CHECK\_CALL(napi\_get\_value\_int32(env, numValue, &num));
       ASSERT\_EQ(num, 2222);
    
       ASSERT\_CHECK\_CALL(napi\_delete\_strong\_sendable\_reference(env, sRef));
       sRef = nullptr;
    
       // Delete SendableRef.
       napi\_value str = nullptr;
       ASSERT\_CHECK\_CALL(napi\_create\_string\_utf8(env, "success", NAPI\_AUTO\_LENGTH, &str));
       return str;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
       napi\_property\_descriptor desc\[\] = {
          { "createSendableRef", nullptr, CreateSendableRef, nullptr, nullptr, nullptr, napi\_default, nullptr },
          { "getAndModifySendableRefValueInArkRuntime", nullptr, GetAndModifySendableRefValueInArkRuntime,
                nullptr,nullptr, nullptr, napi\_default, nullptr },
          { "getSendableRefValueInWorkerOrTaskpool", nullptr, GetSendableRefValueInWorkerOrTaskpool,
                nullptr,nullptr, nullptr, napi\_default, nullptr },
          { "checkAndDeleteSendableRef", nullptr, CheckAndDeleteSendableRef,
                nullptr, nullptr, nullptr, napi\_default, nullptr },
       };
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
    
-   API declaration
    
    // index.d.ts
    export const createSendableRef: (a: object) => string;
    export const getAndModifySendableRefValueInArkRuntime: () => string;
    export const getSendableRefValueInWorkerOrTaskpool: () => object;
    export const checkAndDeleteSendableRef: () => string;
    
-   ArkTS sample code
    
    // index.ets
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import testNapi from 'libentry.so';
    import { MessageEvents, taskpool, worker} from '@kit.ArkTS'
    
    const DOMAIN = 0x0000;
    
    @Sendable
    class SendableClass {
       num: number = 1111;
    }
    
    @Concurrent
    function TaskpoolFunc(data: string) {
       console.info('testTag, ' + data);
       let sObj = testNapi.getSendableRefValueInWorkerOrTaskpool() as SendableClass;
       sObj.num = 2222;
    }
    
    async function concurrentFunc() {
       let sObj = new SendableClass();
       hilog.info(DOMAIN, 'testTag', 'Test CreateSendableRef result = %{public}s',
          testNapi.createSendableRef(sObj));
       const task: taskpool.Task = new taskpool.Task(TaskpoolFunc,
          'Please check sendable ref value in taskpool thread');
       await taskpool.execute(task);
       let ret: string = testNapi.checkAndDeleteSendableRef();
       return ret;
    }
    
    @Entry
    @Component
    struct Index {
       @State TestMsg1: string = 'TestInArkRuntime';
       @State TestMsg2: string = 'TestInWorker';
       @State TestMsg3: string = 'TestInTaskpool';
    
       build() {
          Row() {
             Column() {
                Button(this.TestMsg1)
                   .fontSize($r('app.float.page\_text\_font\_size'))
                   .fontWeight(FontWeight.Bold)
                   .onClick(() => {
                      let sObj = new SendableClass();
                      hilog.info(DOMAIN, 'testTag', 'Test CreateSendableRef result = %{public}s',
                         testNapi.createSendableRef(sObj));
                      hilog.info(DOMAIN, 'testTag', 'Test GetAndModifySendableRefValue result = %{public}s',
                         testNapi.getAndModifySendableRefValueInArkRuntime());
                      this.TestMsg1 = testNapi.checkAndDeleteSendableRef();
                   })
                Button(this.TestMsg2)
                   .fontSize($r('app.float.page\_text\_font\_size'))
                   .fontWeight(FontWeight.Bold)
                   .onClick(() => {
                      let sObj = new SendableClass();
                      hilog.info(DOMAIN, 'testTag', 'Test CreateSendableRef result = %{public}s',
                      testNapi.createSendableRef(sObj));
                      const worker1: worker.ThreadWorker = new worker.ThreadWorker('entry/ets/workers/Worker.ets');
                      worker1.onmessage = (e: MessageEvents) => {
                         let data: string = e.data;
                         hilog.info(DOMAIN, 'testTag', data);
                         this.TestMsg2 = testNapi.checkAndDeleteSendableRef();
                      }
                      worker1.postMessage('Please check sendable ref value in worker thread');
                   })
                Button(this.TestMsg3)
                   .fontSize($r('app.float.page\_text\_font\_size'))
                   .fontWeight(FontWeight.Bold)
                   .onClick(() => {
                      concurrentFunc().then((ret) => {
                         this.TestMsg3 = ret;
                      });
                   })
             }
             .width('100%')
          }
          .height('100%')
       }
    }
    
    // Worker.ets
    import { ErrorEvent, MessageEvents, ThreadWorkerGlobalScope, worker } from '@kit.ArkTS';
    import testNapi from 'libentry.so';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    const DOMAIN = 0x0000;
    
    @Sendable
    class SendableClass {
       num: number = 1111;
    }
    
    const workerPort: ThreadWorkerGlobalScope = worker.workerPort;
    
    /\*\*
     \* Defines the event handler to be called when the worker thread receives a message sent by the host thread.
     \* The event handler is executed in the worker thread.
     \*
     \* @param event message data
     \*/
    workerPort.onmessage = (event: MessageEvents) => {
       let data: string = event.data;
       hilog.info(DOMAIN, 'testTag', data);
       let sObj = testNapi.getSendableRefValueInWorkerOrTaskpool() as SendableClass;
       sObj.num = 2222;
       workerPort.postMessage('Please check sendable ref value and delete ref');
    };
    
    /\*\*
     \* Defines the event handler to be called when the worker receives a message that cannot be deserialized.
     \* The event handler is executed in the worker thread.
     \*
     \* @param event message data
     \*/
    workerPort.onmessageerror = (event: MessageEvents) => {
    };
    
    /\*\*
     \* Defines the event handler to be called when an exception occurs during worker execution.
     \* The event handler is executed in the worker thread.
     \*
     \* @param event error message
     \*/
    workerPort.onerror = (event: ErrorEvent) => {
    };
    

#### Precautions

1.  **napi\_sendable\_ref** can be created only for [Sendable objects](../../../../../application-framework/arkts/arkts-concurrency/inter-thread-communication/inter-thread-communication-objects/sendable-object/overview-of-sendable-objects/document.md#sendable-data-types).
2.  **napi\_sendable\_ref** can be used across ArkTS threads. When performing multithreaded operations, the caller must manage the release timing to avoid issues related to using after release.
3.  Within the same process, a maximum of 51200 **napi\_sendable\_ref** instances can coexist.
4.  **napi\_sendable\_ref** is different from other reference types. Therefore, you cannot forcibly convert **napi\_ref** and **napi\_strong\_ref** to **napi\_sendable\_ref**. **napi\_delete\_strong\_sendable\_reference** and **napi\_get\_strong\_sendable\_reference\_value** accept only **napi\_sendable\_ref** created by calling **napi\_create\_strong\_sendable\_reference**.
5.  When using the **napi\_create\_strong\_sendable\_reference**, **napi\_get\_strong\_sendable\_reference\_value**, and **napi\_delete\_strong\_sendable\_reference** APIs, ensure that the input **env** parameter is the ArkTS thread environment object of the current API. Otherwise, [multithreading safety issues](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-stability-ark-runtime-detection#section19357830121120) may occur.
