# Freezing Sendable Objects

Sendable objects can be frozen, making them read-only and preventing any modifications to their properties. Once frozen, these objects can be safely accessed across multiple concurrent instances without the need for locks. This is achieved using the [Object.freeze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) method.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/oduTRTFZSu-HtVywdoEMQw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061923Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=150C3511FA5B5730A9212874100753EA957673E69AA8EBAF3B35DBCD0C479E67)

The **Object.freeze** API cannot be used in .ets files.

#### Usage Example

1.  Encapsulate the **Object.freeze** method in a TS file.
    
    // helper.ts
    export function freezeObj(obj: any) {
      Object.freeze(obj);
    }
    
2.  Call the **freeze** method to freeze an object and send it to a child thread.
    
    // Index.ets
    import { freezeObj } from './helper';
    import { worker } from '@kit.ArkTS';
     
    @Sendable
    export class GlobalConfig {
      // Configuration properties and methods
      init() {
        // Initialization logic
        freezeObj(this) // Freeze the object after the initialization is complete.
      }
    }
     
    @Entry
    @Component
    struct Index {
      build() {
        Column() {
          Text("Sendable freezeObj Test")
            .id('HelloWorld')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
            .onClick(() => {
              let gConfig = new GlobalConfig();
              gConfig.init();
              const workerInstance = new worker.ThreadWorker('entry/ets/workers/Worker.ets', { name: "Worker1" });
              workerInstance.postMessage(gConfig);
            })
        }
        .height('100%')
        .width('100%')
      }
    }
    
3.  Perform operations on the frozen object directly in the child thread without locking.
    
    // Worker.ets
    import { ErrorEvent, MessageEvents, ThreadWorkerGlobalScope, worker } from '@kit.ArkTS';
    import { GlobalConfig } from '../pages/Index';
    
    const workerPort: ThreadWorkerGlobalScope = worker.workerPort;
    workerPort.onmessage = (e: MessageEvents) => {
      let gConfig: GlobalConfig = e.data;
      // Use the gConfig object.
    }
