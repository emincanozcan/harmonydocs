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

The following describes how to subscribe to the startup duration event generated when a user runs an application project.

1.  Open the **entry > src > main > ets > entryability > EntryAbility.ets** file, and add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
    hiAppEvent.addWatcher({
       // Set the watcher name. The system identifies different watchers based on their names.
       name: "watcher",
       // Add the system events to watch, for example, the startup duration event.
       appEventFilters: \[
         {
           domain: hiAppEvent.domain.OS,
           names: \[hiAppEvent.event.APP\_LAUNCH\]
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
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/08B-YAXZT-ipt9s19IwvIg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062029Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7B503A01A307B43D2BD5584AD37B07362BC8AA8E1FD7FA665D8C9AA35335EEA5)
    
    The system monitors the application launch based on the records of specific key events. If all these events are reported within 5 seconds, the system immediately generates the **APP\_LAUNCH** event and sends the event content to the application through the callback.
    
    If any of the key events is missing, the system generates an **APP\_LAUNCH** event 5 seconds later based on the received key events. If the application exits or crashes during the generation of the **APP\_LAUNCH** event, the **onReceive** callback may not be triggered. As a result, the event fails to be reported. When the application is restarted, the time-consuming launch event that is not sent last time is reported.
    
2.  Click the **Run** button in DevEco Studio to run the application project, add a system event subscriber, and exit the application. Click the application icon on the home screen again to trigger another time-consuming launch event.
    
3.  After restarting the application, you can view the system event processing log in the **Log** window.
    
    HiAppEvent onReceive: domain=OS
    HiAppEvent eventName=APP\_LAUNCH
    HiAppEvent eventInfo={"domain":"OS","name":"APP\_LAUNCH","eventType":4,"params":{"animation\_finish\_time":662,"bundle\_name":"com.example.myapplication","bundle\_version":"1.0.0","extend\_time":0,"icon\_input\_time":1709367533224,"process\_name":"com.example.myapplication","start\_type":0,"time":1709367533901}}
