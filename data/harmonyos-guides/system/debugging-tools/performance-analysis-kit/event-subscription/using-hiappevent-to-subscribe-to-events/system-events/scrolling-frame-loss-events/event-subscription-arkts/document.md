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

The following describes how to subscribe to the frame loss events during list-scrolling.

1.  Open the **entry > src > main > ets > entryability > EntryAbility.ets** file, and add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    
    hiAppEvent.addWatcher({
       // Set the watcher name. The system identifies different watchers based on their names.
       name: "watcher",
       // Add the system events to watch, for example, the scrolling frame loss event.
       appEventFilters: \[
         {
           domain: hiAppEvent.domain.OS,
           names: \[hiAppEvent.event.SCROLL\_JANK\]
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
    
2.  Edit the **entry > src > main > ets > pages > Index.ets** file, add a **List** component, and perform some time-consuming operations in the list scrolling event. The sample code is as follows:
    
    // Emulate list elements.
    private arr: number\[\] = \[0, 1, 2, 3, 4, 5, 6, 7, 8, 9,10,11,12,13,14,15,16,17,18,19,20,21,22,23\]
    
    // Create a List component.
    List({ space: 10 }) {
      ForEach(this.arr, (item: number) => {
    	ListItem() {
    	  Text(\`${item}\`)
    		.width('100%')
    		.height(100)
    		.fontSize(20)
    		.fontColor(Color.White)
    		.textAlign(TextAlign.Center)
    		.borderRadius(10)
    		.backgroundColor(0x007DFF)
    	}
      })
    }
    .onScrollIndex((firstIndex: number) => {
      let i = 1;
      while (i<10000) { // Perform some time-consuming operations in the list scrolling event.
    	console.log("do something");
    	i++;
      }
    })
    
3.  In DevEco Studio, click the **Run** button to run the project. Then, scroll the list on the page. When the system detects a fault, a frame loss event is triggered.
    
4.  If the frame freeze lasts for more than 50 ms during scrolling operations, you can view the processing logs of system event data in the **Log** window after 5 to 35 seconds.
    
    HiAppEvent onReceive: domain=OS
    HiAppEvent eventName=SCROLL\_JANK
    HiAppEvent eventInfo={"domain":"OS","name":"SCROLL\_JANK","eventType":1,"params":{"ability\_name":"EntryAbility","begin\_time":1710322495739,"bundle\_name":"com.example.myapplication1","bundle\_version":"1.0.0","duration":801,"external\_log":\["/data/storage/el2/log/watchdog/SCROLL\_JANK\_20250402192812\_6033.txt"\],"log\_over\_limit":false,"max\_app\_frametime":3,"max\_app\_seq\_frames":0,"max\_render\_frametime":8,"max\_render\_seq\_frames":0,"process\_name":"com.example.myapplication1","time":1710322497495,"total\_app\_frames":98,"total\_app\_missed\_frames":0,"total\_render\_frames":80,"total\_render\_missed\_frames":0}}
