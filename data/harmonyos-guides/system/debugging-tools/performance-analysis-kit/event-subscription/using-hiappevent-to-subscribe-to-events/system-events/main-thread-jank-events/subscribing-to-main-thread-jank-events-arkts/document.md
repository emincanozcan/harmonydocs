# Subscribing to Main Thread Jank Events (ArkTS)

#### Overview

This topic describes how to use the ArkTS APIs provided by HiAppEvent to subscribe to main thread jank events. For details about the parameter restrictions and value ranges, see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

#### Available APIs

| API | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds a watcher to listen for application events. |
| removeWatcher(watcher: Watcher): void | Removes a watcher to unsubscribe from application events. |

#### How to Develop

## Adding an Event Watcher

The following walks you through on how to subscribe to the main thread jank event.

1.  Create an ArkTS application project. In the **entry/src/main/ets/entryability/EntryAbility.ets** file of the project, import the dependent modules. The sample code is as follows:
    
     import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
     import { buffer, util } from '@kit.ArkTS'
     import { fileIo as fs } from '@kit.CoreFileKit';
    
2.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file of the project, add a watcher in lifecycle APIs such as **onCreate()** and **onForeground()** at a proper position. The sample code is as follows:
    
     hiAppEvent.addWatcher({
       // Set the watcher name. The system identifies different watchers based on their names.
       name: "watcher",
       // Add the system events to watch, for example, the main thread jank event.
       appEventFilters: \[
         {
           domain: hiAppEvent.domain.OS,
           names: \[hiAppEvent.event.MAIN\_THREAD\_JANK\]
         }
       \],
       // Implement a callback for the registered system event so that you can apply custom processing to the event data obtained.
       onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
         hilog.info(0x0000, 'testTag', \`HiAppEvent onReceive: domain=${domain}\`);
         for (const eventGroup of appEventGroups) {
           // The event name uniquely identifies a system event.
           hilog.info(0x0000, 'testTag', \`HiAppEvent eventName=${eventGroup.name}\`);
           for (const eventInfo of eventGroup.appEventInfos) {
             // Apply custom processing to the event data obtained, for example, print the event data in the log.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.domain=${eventInfo.domain}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.name=${eventInfo.name}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.eventType=${eventInfo.eventType}\`);
             // Obtain the timestamp when the main thread jank event occurs.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.time=${eventInfo.params\['time'\]}\`);
             // Obtain the version information of the application.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_version=${eventInfo.params\['bundle\_version'\]}\`);
             // Obtain the bundle name of the application.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.bundle\_name=${eventInfo.params\['bundle\_name'\]}\`);
             // Obtain the PID and UID of the application.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.pid=${eventInfo.params\['pid'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.uid=${eventInfo.params\['uid'\]}\`);
             // Obtain the begin time and end time on the main thread.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.begin\_time=${eventInfo.params\['begin\_time'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.end\_time=${eventInfo.params\['end\_time'\]}\`);
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.log\_over\_limit=${eventInfo.params\['log\_over\_limit'\]}\`);
             // Obtain the start time of the task when the main thread jank event occurs. (Parameter of the main thread timeout event collection stack.)
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.app\_start\_jiffies\_time=${JSON.stringify(eventInfo.params\['app\_start\_jiffies\_time'\])}\`);
             // Obtain the call stack that is printed most frequently in the generated log file. (Parameter of the main thread timeout event collection stack.)
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.heaviest\_stack=${eventInfo.params\['heaviest\_stack'\]}\`);
    
             // Obtain the error log file generated when the main thread jank event occurs.
             hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo.params.external\_log=${JSON.stringify(eventInfo.params\['external\_log'\])}\`);
             // Move the file to a new directory.
             let path: string = String(eventInfo.params\['external\_log'\]);
             // Customize the new storage path.
             let targetPath: string = "";
             if (path.endsWith(".txt")) {
               targetPath= "/data/storage/el2/base/mainThreadJank.txt";
             } else if (path.endsWith(".trace")) {
               targetPath= "/data/storage/el2/base/mainThreadJank.trace";
             }
             fs.copyFileSync(path.toString(), targetPath.toString());
           }
         }
       }
     });
    
3.  Simulate a main thread timeout stack sampling event.
    
    Edit the **entry/src/main/ets/pages/Index.ets** file. The sample code is as follows:
    
      @Entry
      @Component
      struct Index {
        build() {
          RelativeContainer() {
            Column() {
              Button("timeOut350", { stateEffect:true, type: ButtonType.Capsule})
                .width('75%')
                .height(50)
                .margin(15)
                .fontSize(20)
                .fontWeight(FontWeight.Bold)
                .onClick(() => {
                  let t = Date.now();
                  while (Date.now() - t <= 350) {}
                })
            }.width('100%')
          }
          .height('100%')
          .width('100%')
        }
      }
    
4.  (Optional) Simulate the customization of the main thread timeout parameter and trigger the main thread jank event.
    
    Edit the **entry > src > main > ets > pages> Index.ets** file in the project. In this example, a **customSample** button component is configured in **onClick()** to implement the custom sampling stack parameters. The sample code is as follows:
    
      import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
      import { BusinessError } from '@kit.BasicServicesKit';
    
      // Simulate a main thread jank event.
      function wait150ms() {
        let t = Date.now();
        while (Date.now() - t <= 150){
        }
      }
    
      function wait500ms() {
        let t = Date.now();
        while (Date.now() - t <= 500){
        }
      }
    
      @Entry
      @Component
      struct Index {
        build() {
          RelativeContainer() {
            Column() {
              // Set the button for setting custom sampling stack parameters.
              Button("customSample", { stateEffect:true, type: ButtonType.Capsule})
                .width('75%')
                .height(50)
                .margin(15)
                .fontSize(20)
                .fontWeight(FontWeight.Bold)
                .onClick(() => {
                  // Log a button onclick event when the button is clicked.
                  let params: Record<string, hiAppEvent.ParamType> = {
                    // The log type. The value 0 indicates the default value. The value 1 indicates that only the stack is sampled. The value 2 indicates that only the trace is collected.
                    "log\_type": "1",
                    // The sampling interval.
                    "sample\_interval": "100",
                    // The startup time to be ignored.
                    "ignore\_startup\_time": "11",
                    // Sampling count.
                    "sample\_count": "21",
                    // The number of event reporting times.
                    "report\_times\_per\_app": "3"
                  };
                  hiAppEvent.setEventConfig(hiAppEvent.event.MAIN\_THREAD\_JANK, params).then(() => {
                    hilog.info(0x0000, 'testTag', \`HiAppEvent success to set event params.\`)
                  }).catch((err: BusinessError) => {
                    hilog.error(0x0000, 'testTag', \`HiAppEvent err.code: ${err.code}, err.message: ${err.message}\`)
                  });
                })
              // Button to trigger the 150 ms timeout event.
              Button("timeOut150", { stateEffect:true, type: ButtonType.Capsule})
                .width('75%')
                .height(50)
                .margin(15)
                .fontSize(20)
                .fontWeight(FontWeight.Bold)
                .onClick(() => {
                  wait150ms();
                })
            }.width('100%')
          }
          .height('100%')
          .width('100%')
        }
      }
    
5.  Simulate a main thread timeout trace sampling event.
    
    In the **entry/src/main/ets/pages/Index.ets** file of the project, add a button in **onClick()** to trigger the timeout trace capture. The sample code is as follows:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/xHyWBzqXQ12zDocyskaiew/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=807B54573F4CFB497B61EF02FD251803FD8168A69A100D32E9BC0C51B9D91722)
    
    Before starting the timeout trace capture of the main thread, ensure that you use the [nolog version](../../../../../performance-analysis-kit-terminology/document.md#nolog-version) and disable **Developer options**.
    
      @Entry
      @Component
      struct Index {
        build() {
          RelativeContainer() {
            Column() {
              Button("timeOut500", { stateEffect:true, type: ButtonType.Capsule})
                .width('75%')
                .height(50)
                .margin(15)
                .fontSize(20)
                .fontWeight(FontWeight.Bold)
                .onClick(() => {
                  let t = Date.now();
                  while (Date.now() - t <= 500) {}
                })
            }.width('100%')
          }
          .height('100%')
          .width('100%')
        }
      }
    
6.  Click the **Run** button in DevEco Studio to run the project.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/McG7-FeOTSyaL3lNGVTBww/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CEAC08782248927350D79F464EA3D97FC261BA155EF238497E78EC1F1E28FDDD)
    
    By default, the system starts main thread jank event detection 10 seconds after the application is launched because the application startup process is time-consuming.
    
    If you use the **setEventConfig** API to set sampling stack parameters, the system starts main thread jank event detection after the time specified by **ignore\_startup\_time**.
    
    The main thread jank event is triggered when two consecutive timeout events are detected within the interval of the detection task.
    
    You can quickly click the timeout button for two or three times (for example, **timeOut350**, **timeOut150**, or **timeOut500**) to trigger the main thread jank event.
    

## Verifying the Subscription

1.  After the main thread jank event is reported, the system calls **onReceive()**. You can view the following event information in the **Log** window.
    
    Trace data of the main thread jank event is as follows:
    
     HiAppEvent eventInfo.domain=OS
     HiAppEvent eventInfo.name=MAIN\_THREAD\_JANK
     HiAppEvent eventInfo.eventType=1
     HiAppEvent eventInfo.params.time=1717593620518
     HiAppEvent eventInfo.params.bundle\_version=1.0.0
     HiAppEvent eventInfo.params.bundle\_name=com.example.main\_thread\_jank
     HiAppEvent eventInfo.params.pid=40986
     HiAppEvent eventInfo.params.uid=20020150
     HiAppEvent eventInfo.params.begin\_time=1717593620016
     HiAppEvent eventInfo.params.end\_time=1717593620518
     HiAppEvent eventInfo.params.external\_log=\["/data/storage/el2/log/watchdog/MAIN\_THREAD\_JANK\_20240613211739\_40986.XXX"\]
     HiAppEvent eventInfo.params.log\_over\_limit=false
     HiAppEvent eventInfo.params.app\_start\_jiffies\_time=XXXX
     HiAppEvent eventInfo.params.heaviest\_stack=XXXX
    
    The sampling stack of the main thread jank event is similar to the trace result. The differences are as follows:
    
    Stack:
      The app\_start\_jiffies\_time and heaviest\_stack parameters are added to the sampling stack.
      external\_log=\["/data/storage/el2/log/watchdog/MAIN\_THREAD\_JANK\_yyyyMMDDHHmmss\_xxxx.txt"\]. xxxx indicates the process ID.
    
    Trace:
      external\_log=\[""/data/storage/el2/log/watchdog/MAIN\_THREAD\_JANK\_unix timestamp\_xxxx.trace"\]. xxxx indicates the process ID.
