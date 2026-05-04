# Event Subscription (ArkTS)

HiAppEvent provides APIs for subscribing to application events.

#### Available APIs

For details about how to use the APIs (such as parameter restrictions and value ranges), see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

**Subscription APIs**

| API | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds an event watcher. |
| removeWatcher(watcher: Watcher): void | Removes an event watcher. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/U4aSXeVWSCiCiFC3yEOVeA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=395D258ACEDB0BBC383E4EC2F1F28293778040400DAD1279B889133CE6977252)

The **addWatcher** API involves I/O operations. In performance-sensitive service scenarios, you need to determine whether to call this API in the main thread or a child thread based on the actual service requirements.

To call **addWatcher()** in a child thread, ensure that the child thread is not destroyed in the entire API usage period.

For details about how to call an API in a child thread, see [Overview of Multithreaded Concurrency](../../../../../../application-framework/arkts/arkts-concurrency/multithreaded-concurrency/overview-of-multithreaded-concurrency/document.md).

**Event Logging APIs**

| API | Description |
| :-- | :-- |
| write(info: AppEventInfo, callback: AsyncCallback<void>): void | Writes events to the event file through **AppEventInfo** objects. This API uses an asynchronous callback to return the result. |
| write(info: AppEventInfo): Promise<void> | Writes events to the event file through **AppEventInfo** objects. This API uses a promise to return the result. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/0SsI4eTVTsK2VvZrCG1_UA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062027Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3B9AEA6F75C1F5E8648D7F322D0583D7716FE59E1F6C3EFAD0BE0225B4F72E3E)

The **write** API involves I/O operations, and the execution time is usually at the millisecond level. Therefore, you need to determine whether to call this API in the main thread or a child thread based on the actual service requirements.

For details about how to call an API in a child thread, see [Overview of Multithreaded Concurrency](../../../../../../application-framework/arkts/arkts-concurrency/multithreaded-concurrency/overview-of-multithreaded-concurrency/document.md).

#### How to Develop

The following describes how to subscribe to a crash event (system event) and a button click event (application event).

1.  Create an ArkTS application project. In the **entry/src/main/ets/entryability/EntryAbility.ets** file, import the dependent modules.
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
2.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file, add the subscription to the crash event and button click event in the **onCreate** function.
    
    Subscribe to the crash event using **OnReceive**. After receiving the event, the watcher immediately triggers the **OnReceive** callback. In the **EntryAbility.ets** file, define the methods related to the watcher of the **OnReceive** type.
    
    hiAppEvent.addWatcher({
      // Set the watcher name. The system identifies different watchers based on their names.
      name: 'AppCrashWatcher',
      // Set the subscription filters. For example, subscribe to the crash event of the system event.
      appEventFilters: \[
        {
          domain: hiAppEvent.domain.OS,
          names: \[hiAppEvent.event.APP\_CRASH\]
        }
      \],
      // Implement the onReceive callback, which is called in real time after an event is detected.
      onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
        hilog.info(0x0000, 'testTag', 'AppEvents HiAppEvent success to read event with onReceive callback from ArkTS');
        hilog.info(0x0000, 'testTag', \`domain=${domain}\`);
        for (const eventGroup of appEventGroups) {
          hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventName=${eventGroup.name}\`);
          for (const eventInfo of eventGroup.appEventInfos) {
            // Obtain the timestamp of the crash event.
            hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventInfo.params.time=${JSON.stringify(eventInfo.params\['time'\])}\`);
            // Obtain the bundle name of the crashed application.
            hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventInfo.params.bundle\_name=${JSON.stringify(eventInfo.params\['bundle\_name'\])}\`);
            // Obtain the error log file about the crash event.
            hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventInfo.params.external\_log=${JSON.stringify(eventInfo.params\['external\_log'\])}\`);
          }
        }
      }
    });
    
    Subscribe to the button click event using **OnTrigger**. The **OnTrigger()** callback can be triggered only when the conditions specified by **OnTrigger()** are met. In the **napi\_init.cpp** file, define the methods related to **OnTrigger()**.
    
    hiAppEvent.addWatcher({
      // Set the watcher name. The system identifies different watchers based on their names.
      name: 'ButtonClickWatcher',
      // Add the application events to watch, for example, button onclick events.
      appEventFilters: \[{ domain: 'button' }\],
      // Set the subscription callback trigger condition. For example, trigger a callback when one event is logged.
      triggerCondition: { row: 1 },
      // Implement the subscription callback function to apply custom processing to the obtained event logging data.
      onTrigger: (curRow: number, curSize: number, holder: hiAppEvent.AppEventPackageHolder) => {
        // If the holder object is null, return after the error is recorded.
        if (holder == null) {
          hilog.error(0x0000, 'testTag', 'AppEvents HiAppEvent holder is null');
          return;
        }
        hilog.info(0x0000, 'testTag', 'AppEvents HiAppEvent success to read event with onTrigger callback from ArkTS');
        hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent onTrigger: curRow=%{public}d, curSize=%{public}d\`, curRow, curSize);
        let eventPkg: hiAppEvent.AppEventPackage | null = null;
        // Fetch the subscription event package based on the specified threshold (1 event by default) until all subscription event data is fetched.
        // If all subscription event data is fetched, return a null event package to end this subscription callback.
        while ((eventPkg = holder.takeNext()) != null) {
          // Apply custom processing to the event logging data obtained, for example, print the event logging data in the log.
          hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventPkg.packageId=%{public}d\`, eventPkg.packageId);
          hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventPkg.row=%{public}d\`, eventPkg.row);
          hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventPkg.size=%{public}d\`, eventPkg.size);
          for (const eventInfo of eventPkg.data) {
            hilog.info(0x0000, 'testTag', \`AppEvents HiAppEvent eventPkg.info=%{public}s\`, eventInfo);
          }
        }
      }
    });
    
3.  In the **entry/src/main/ets/pages/Index.ets** file, import the dependent modules.
    
    import { BusinessError } from '@kit.BasicServicesKit';
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
4.  In the **entry/src/main/ets/pages/Index.ets** file of the project, add the **WatchAppCrash ArkTS&C++** button to trigger a crash event, and add the **writeEventArkTS** button in **onClick()** to log the event. The sample code is as follows:
    
    Trigger a crash event.
    
    Button('WatchAppCrash ArkTS&C++')
      .type(ButtonType.Capsule)
      .margin({
        top: 20
      })
      .backgroundColor('#0D9FFB')
      .width('80%')
      .height('5%')
      .onClick(() => {
        // Construct a scenario in onClick() to trigger a crash event.
        let result: object = JSON.parse('');
      })
    
    Log events in the button click function.
    
    Button('writeEvent ArkTS')
      .type(ButtonType.Capsule)
      .margin({
        top: 20
      })
      .backgroundColor('#0D9FFB')
      .width('80%')
      .height('5%')
      .onClick(() => {
        // In onClick(), use hiAppEvent.write() to log an event when the button is clicked.
        let eventParams: Record<string, number> = {'clickTime': 100};
        let eventInfo: hiAppEvent.AppEventInfo = {
          // Define the event domain.
          domain: 'button',
          // Define the event name.
          name: 'click',
          // Define the event type.
          eventType: hiAppEvent.EventType.BEHAVIOR,
          // Define the event parameters.
          params: eventParams,
        };
        hiAppEvent.write(eventInfo).then(() => {
          hilog.info(0x0000, 'testTag', \`AppEvents writeEvent ArkTS success\`);
        }).catch((err: BusinessError) => {
          hilog.error(0x0000, 'testTag', \`AppEvents HiAppEvent err.code: ${err.code}, err.message: ${err.message}\`);
        });
      })
    

#### Debugging and Verification

1.  Click the **Run** button in DevEco Studio to run the project. On the application UI, click **WatchAppCrash ArkTS&C++** to trigger a crash event. After the application exits, restart it.
    
2.  Search for the keyword **AppEvents** in the **HiLog** window to view logs of crash event processing.
    
    AppEvents HiAppEvent success to read event with onReceive callback from ArkTS
    AppEvents HiAppEvent eventName=APP\_CRASH
    AppEvents HiAppEvent eventInfo.params.time=1750747995874
    AppEvents HiAppEvent eventInfo.params.bundle\_name="com.example.txxxxx"
    AppEvents HiAppEvent eventInfo.params.external\_log=
    \["/data/storage/el2/log/hiappevent/APP\_CRASH\_1750747996042\_28962.log"\]
    
3.  Click the **Run** button in DevEco Studio to run the project. Then, click the **writeEvent ArkTS** button to trigger a button click event and perform logging.
    
4.  Search for the keyword **AppEvents** in the **HiLog** window to view logs of button click event processing.
    
    AppEvents HiAppEvent success to read event with onTrigger callback from ArkTS
    AppEvents HiAppEvent onTrigger: curRow=1, curSize=121
    AppEvents HiAppEvent eventPkg.packageId=0
    AppEvents HiAppEvent eventPkg.row=1
    AppEvents HiAppEvent eventPkg.size=121
    AppEvents HiAppEvent eventPkg.info={"domain\_":"button","name\_":"click","type\_":4,"time\_":1750754529033,"tz\_":"","pid\_":40664,"tid\_":40664,"clickTime":100}
    AppEvents writeEvent ArkTS success
