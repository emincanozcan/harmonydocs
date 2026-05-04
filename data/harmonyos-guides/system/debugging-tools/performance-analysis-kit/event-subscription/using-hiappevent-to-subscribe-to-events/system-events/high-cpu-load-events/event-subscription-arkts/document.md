# Event Subscription (ArkTS)

#### APIs

For details about how to use the APIs, see [Application Event Logging](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

| 
**API**

 | 

**Description**

 |
| :-- | :-- |
| 

addWatcher(watcher: Watcher): AppEventPackageHolder

 | 

Adds a watcher to listen for application events.

 |
| 

removeWatcher(watcher: Watcher): void

 | 

Removes a watcher to unsubscribe from application events.

 |

#### How to Develop

The following describes how to subscribe to the high CPU load event generated when an infinite loop occurs on the multiple threads in an application.

1.  Open the **entry > src > main > ets > entryability > EntryAbility.ets** file, and add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
    hiAppEvent.addWatcher({
       // Set the watcher name. The system identifies different watchers based on their names.
       name: "watcher",
       // Add the system events to watch, for example, crash events.
       appEventFilters: \[
         {
           domain: hiAppEvent.domain.OS,
           names: \[hiAppEvent.event.CPU\_USAGE\_HIGH\]
         }
       \],
       // Implement a callback for the subscribed system event so that you can apply custom processing to the obtained event data.
       onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
         hilog.info(0x0000, 'testTag', \`HiAppEvent onReceive: domain=${domain}\`);
         for (const eventGroup of appEventGroups) {
           // The event name in the event set uniquely identifies a system event.
           hilog.info(0x0000, 'testTag', \`HiAppEvent eventName=${eventGroup.name}\`);
           for (const eventInfo of eventGroup.appEventInfos) {
             // Apply custom processing to the obtained event data, for example, print the event data in the log.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo=${JSON.stringify(eventInfo)}\`);
           }
         }
       }
     });
    
2.  Add the **entry > src > main > ets > workers > worker.ets** file to the project to construct an infinite loop. After a message from the main thread is received, the high CPU load event is triggered. The complete code example is as follows:
    
    import { worker } from '@kit.ArkTS';
    
    let workerPort = worker.workerPort;
    workerPort.onmessage = (message) => {
      eatCpu();
    }
    function eatCpu(): void {
      let val:number = 0;
      while (true) {
        val++; 
      }
    }
    
3.  Add the **entry > src > main > ets > tester> CpuTester.ets** file to the project, and enable the infinite loop of multiple threads in the **start** method of the **CpuTester** class to trigger the high CPU load event of multiple threads. The complete sample code is as follows:
    
    import { worker } from '@kit.ArkTS';
    
    export default class CpuTester {
      workerInstance: worker.ThreadWorker = new worker.ThreadWorker('entry/ets/workers/worker.ets');
      start(threadNum: number) {
        for (let index = 0; index < threadNum; index++) {
          this.workerInstance = new worker.ThreadWorker('entry/ets/workers/worker.ets');
          this.workerInstance.postMessage('msg');
        }
      }
    }
    
4.  Edit the **entry > src > main > ets > pages > Index.ets** file, add the **CPU Stress** button, and construct a multi-thread infinite loop in the **onClick** function to trigger the high CPU load event. The complete sample code is as follows:
    
    import CpuTester from '../tester/CpuTester';
    
    @Entry
    @Component
    struct Index {
      @State message: string = 'Hello World';
    
      @State enable: boolean = true;
    
      @State threadNum: number = 5;
    
      cpuTester: CpuTester = new CpuTester();
    
    build() {
      Row() {
        Column() {
          Text(this.message)
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
          Button('CPU Stress')
            .fontSize(18)
            .margin(12)
            .fontWeight(FontWeight.Bold)
            .enabled(this.enable)
            .onClick(() => {
              this.cpuTester.start(this.threadNum);
              this.enable = false;
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
5.  Click the **Run** button in DevEco Studio to run the application project. Then click the **CPU Stress** button on the application page to trigger the high CPU load event. Keep the application running in the foreground with the screen on. Five to ten minutes later, you can view the system event processing log in the **Log** window.
    
    HiAppEvent eventInfo={"domain":"OS","eventType":1,"name":"CPU\_USAGE\_HIGH","params":{"begin\_time":1723725541352,"bundle\_name":"com.xpower.test","bundle\_version":"1.0.0","end\_time":1723725843413,"external\_log":\["/data/storage/el2/log/hiappevent/CPU\_USAGE\_HIGH\_1723725950017\_0.log","/data/storage/el2/log/hiappevent/CPU\_USAGE\_HIGH\_1723725950197\_0.log"\],"fault\_type":1,"foreground":false,"log\_over\_limit":false,"threads":\[{"name":"com.xpower.test","tid":60677,"usage":0.070805000000000007},{"name":"WorkerThread","tid":60856,"usage":7.4353600000000002},{"name":"WorkerThread","tid":60855,"usage":7.4645099999999998},{"name":"WorkerThread","tid":60854,"usage":7.4120400000000002},{"name":"WorkerThread","tid":60853,"usage":7.4770099999999999}\],"time":1723725949836,"usage":25}}
