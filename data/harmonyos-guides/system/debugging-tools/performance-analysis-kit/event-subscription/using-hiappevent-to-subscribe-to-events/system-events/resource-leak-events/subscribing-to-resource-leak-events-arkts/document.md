# Subscribing to Resource Leak Events (ArkTS)

#### Available APIs

This topic describes how to use the ArkTS APIs provided by HiAppEvent to subscribe to resource leak events. For details about the parameter restrictions and value ranges, see [@ohos.hiviewdfx.hiAppEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hiviewdfx-hiappevent).

## APIs for Setting Custom Parameters

| API | Description |
| :-- | :-- |
| setEventParam(params: Record<string, ParamType>, domain: string, name?: string): Promise<void> | 
Sets custom parameters of an event. In resource leak events, only parameters of the JS memory leak event can be set.

Note: This API is supported since API version 20.

 |

## APIs for Setting Custom Configurations

| API | Description |
| :-- | :-- |
| setEventConfig(name: string, config: Record<string, ParamType>): Promise<void> | 
Sets custom configurations of an event. For resource leak events, only the JS memory leak event can be configured.

Note: This API is supported since API version 20.

 |

## Subscription APIs

| API | Description |
| :-- | :-- |
| addWatcher(watcher: Watcher): AppEventPackageHolder | Adds a watcher to listen for application events. |
| removeWatcher(watcher: Watcher): void | Removes a watcher to unsubscribe from application events. |

#### How to Develop

The following example describes how to subscribe to the memory leak event.

## Step 1: Creating a Project

1.  Create a project in DevEco Studio and select **Empty Ability**. In the **entry/src/main/ets/entryability/EntryAbility.ets** file, import the dependent modules.
    
    import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  In the **entry/src/main/ets/entryability/EntryAbility.ets** file of the project, add a watcher in **onCreate()** to subscribe to system events. The sample code is as follows:
    
    // Assign a value to params, which is a key-value pair.
    let params: Record<string, hiAppEvent.ParamType> = {
      "test\_data": 100,
    };
    // Set custom parameters for the resource leak event.
    hiAppEvent.setEventParam(params, hiAppEvent.domain.OS, hiAppEvent.event.RESOURCE\_OVERLIMIT).then(() => {
      hilog.info(0x0000, 'testTag', \`HiAppEvent success to set event param\`);
    }).catch((err: BusinessError) => {
      hilog.error(0x0000, 'testTag', \`HiAppEvent code: ${err.code}, message: ${err.message}\`);
    });
    // Assign a value to the custom key-value pair.
    let configParams: Record<string, hiAppEvent.ParamType> = {
      "js\_heap\_logtype": "event", // Obtain only events.
    }
    // Set custom configurations for the resource leak event.
    hiAppEvent.setEventConfig(hiAppEvent.event.RESOURCE\_OVERLIMIT, configParams);
    hiAppEvent.addWatcher({
      // Set the watcher name. The system identifies different watchers based on their names.
      name: "watcher",
      // Add the system events to watch, for example, the resource leak event.
      appEventFilters: \[
        {
          domain: hiAppEvent.domain.OS,
          names: \[hiAppEvent.event.RESOURCE\_OVERLIMIT\]
        }
      \],
      // Implement a callback for the registered system event so that you can apply custom processing to the event data obtained.
      onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
        hilog.info(0x0000, 'testTag', \`HiAppEvent onReceive: domain=${domain}\`);
        for (const eventGroup of appEventGroups) {
          // The event name uniquely identifies a system event.
          hilog.info(0x0000, 'testTag', \`HiAppEvent eventName=${eventGroup.name}\`);
          for (const eventInfo of eventGroup.appEventInfos) {
            // Obtain the memory information when the resource leak event occurs.
            hilog.info(0x0000, 'testTag', \`HiAppEvent eventInfo=${JSON.stringify(eventInfo)}\`);
          }
        }
      }
    });
    

## Step 2: Subscribing to Resource Leak Events

1.  In the **entry/src/main/ets/pages/index.ets** file, add the **memoryleak** button and construct a scenario for triggering a resource leak event in **onClick()**.
    
    In this case, use [hidebug.setAppResourceLimit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-hidebug#hidebugsetappresourcelimit12) to set the memory limit to trigger a memory leak event, and enable **System resource leak log** in **Developer options**. (Restart the device to enable or disable this functionality.)
    
    For details about how to locate resource leaks, see [Analyzing Resource Leaks](../../../../../fault-detection/resource-leak-detection/document.md).
    
    The sample code is as follows:
    
    Button('pss leak')
        .type(ButtonType.Capsule)
        .margin({
          top: 20
        })
        .backgroundColor('#0D9FFB')
        .width('80%')
        .height('5%')
        .onClick(() => {
          // Set a simple resource leak scenario.
          hilog.info(0x0000, 'testTag', 'click pss leak button');
          testNapi.leakMB(3072);
        })
    Button('js leak')
      .type(ButtonType.Capsule)
      .margin({
        top: 20
      })
      .backgroundColor('#0D9FFB')
      .width('80%')
      .height('5%')
      .onClick(() => {
        for (let i = 0; i < 10000; i++) {
          this.leakedArray.push(new Array(500000).fill(1));
        }
      })
    
2.  Add the PSS leak-related content.
    
    Edit the **napi\_init.cpp** file.
    
    -   Add the following header files:
    
    #include <iostream>
    #include <fstream>
    #include <sstream>
    #include <thread>
    
    -   Define the PSS leak-related methods.
    
    // Read the PSS field in /proc/self/smaps\_rollup to calculate the PSS of the current process (unit: KB).
    static int GetCurrentProcessPss()
    {
        std::ifstream smapsFile("/proc/self/smaps\_rollup");
        if (!smapsFile.is\_open()) {
            std::cerr << "Failed to open /proc/self/smaps\_rollup" << std::endl;
            return 0;
        }
        std::string line;
        int totalPss = 0;
        while (std::getline(smapsFile, line)) {
            if (line.find("Pss:") == 0) {
                std::istringstream iss(line);
                std::string label;
                int pss;
                iss >> label >>pss;
                totalPss += pss;
            }
        }
        smapsFile.close();
        std::cout << "Current pss: " << totalPss << " KB\\r";
        std::cout.flush();
        return totalPss;
    }
    
    // Read the number of FDs of the current process.
    static int GetCurrentFd()
    {
        std::ifstream fdFile("/proc/self/fd\_num");
        if (!fdFile.is\_open()) {
            std::cerr << "Failed to open /proc/self/fd\_num" << std::endl;
            return 0;
        }
        std::string line;
        int totalPss = 0;
        std::getline(fdFile, line);
        fdFile.close();
        std::cout << "Current fd: " << line << std::endl;
        std::cout.flush();
        return std::stoi(line);
    }
    
    // Allocate memory of the specified size and write data (using 'a') to the memory to increase the native memory.
    static bool InjectNativeLeakMallocWithSize(int size, char \*p)
    {
        const size\_t maxSafe = 1073741824;
        if (size < 0 || size > maxSafe) {
            printf("InjectNativeLeakMallocWithSize invalid size\\n");
            return false;
        }
        p = (char \*) malloc(size + 1);
        if (!p) {
            printf("InjectNativeLeakMallocWithSize malloc failed\\n");
            return false;
        }
        void\* err = memset(p, 'a', size);
        if (err == nullptr) {
            printf("InjectNativeLeakMallocWithSize memset failed\\n");
            return false;
        }
        return true;
    }
    
    // Apply for or release memory cyclically so that the PSS of the process keeps approaching the target.
    static void InjectNativeLeakMallocUntil(int target)
    {
        constexpr int leakSizePerTime = 5000000;
        std::vector<char \*> mems;
        int curPss = GetCurrentProcessPss();
        while (curPss != 0) {
            char \*p = nullptr;
            if (curPss < target) {
                if (!InjectNativeLeakMallocWithSize(leakSizePerTime, p)) {
                    printf("InjectNativeLeakMallocUntil target = %d failed\\n", target);
                }
                mems.push\_back(p);
                std::cout << "Inject size: " << leakSizePerTime << ", currentSize: " << mems.size() << std::endl;
            } else {
                if (mems.size() > 0) {
                    char \*dst = mems\[0\];
                    mems.erase(mems.begin());
                    free(dst);
                }
                std::cout << "Free size: " << leakSizePerTime << ", currentSize: " << mems.size() << std::endl;
            }
            curPss = GetCurrentProcessPss();
        }
        std::cout << std::endl;
        printf("InjectNativeLeakMallocUntil target = %d success\\n", target);
    }
    
    // Start the InjectNativeLeakMallocUntil thread executed in the background to make the native memory usage close to leakSize.
    static void StartNativeLeak(int leakSize)
    {
        std::cout << "Start inject malloc until" << leakSize << "KB" << std::endl;
        std::thread t1(InjectNativeLeakMallocUntil, leakSize);
        t1.detach();
        std::cout << "Inject finished." << std::endl;
    }
    
    // N-API export method.
    static napi\_value LeakMB(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value args\[1\];
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        if (argc < 1) {
            napi\_throw\_type\_error(env, nullptr, "Expected 1 argument");
            return nullptr;
        }
        double x = 0;
        if (napi\_get\_value\_double(env, args\[0\], &x) != napi\_ok) {
            napi\_throw\_type\_error(env, nullptr, "Argument must be a number");
            return nullptr;
        }
        const size\_t kilobyte = 1024;
        StartNativeLeak(static\_cast<size\_t>(x \* kilobyte));
        napi\_value rtn;
        napi\_get\_undefined(env, &rtn);
        return rtn;
    }
    
    -   Perform the initialization.
    
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            // ...
            { "leakMB", nullptr, LeakMB, nullptr, nullptr, nullptr, napi\_default, nullptr}
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
        return exports;
    }
    
    Edit the **Index.d.ts** file.
    
    -   Add the following type declaration:
    
    export const leakMB: (size: number) => void;
    
3.  Click the **Run** button in DevEco Studio to run the project, click the **pss leak** button, and then a PSS memory leak event will be reported after 15 to 30 minutes.
    
    For the same application, the resource leak event can be reported at most once within 24 hours. If the memory leak needs to be reported again within a shorter time, restart the device.
    
4.  After a PSS memory leak event is reported, the system calls **onReceive()**. You can view the following event information in the **Log** window.
    
    HiAppEvent onReceive: domain=OS
    HiAppEvent eventName=RESOURCE\_OVERLIMIT
    HiAppEvent eventInfo={"domain":"OS","name":"RESOURCE\_OVERLIMIT","eventType":1,"params":{"bundle\_name":"com.example.myapplication","bundle\_version":"1.0.0","memory":{"pss":2100257,"rss":1352644,"sys\_avail\_mem":250272,"sys\_free\_mem":60004,"sys\_total\_mem":1992340,"vss":2462936},"pid":20731,"resource\_type":"pss\_memory","time":1502348798106,"uid":20010044,"external\_log": \["/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_1725614572401\_6808.log", "/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_1725614572412\_6808.log"\], "log\_over\_limit": false}}
    
    As shown in the preceding information, **eventInfo** contains the [params](../resource-leak-event-overview/document.md#params) field of the resource leak event. You can determine the current leak type based on the **resource\_type** field in **eventInfo**.
    
5.  Enable **System resource leak log** in **Developer options**. (You need to restart the device to enable or disable this functionality.) Click the **Run** button in DevEco Studio to run the project. Click **js leak** and wait for 3 to 5 seconds. The application will exit unexpectedly. After the application restarts, the system reports a JS memory leak event.
    
    For the same application, the JS memory leak event can be reported at most once within 24 hours. If the memory leak needs to be reported again within a shorter time, restart the device.
    
6.  After the JS memory leak event is reported, the system calls the **onReceive** function of the application. You can view the following event information in the **Log** window.
    
    HiAppEvent onReceive: domain=OS
    HiAppEvent eventName=RESOURCE\_OVERLIMIT
    HiAppEvent eventInfo={"domain":"OS","name":"RESOURCE\_OVERLIMIT","eventType":1,"params":{"bundle\_name":"com.example.myapplication","bundle\_version":"1.0.0","external\_log":\[\],"log\_over\_limit":true,"memory":{"limit\_size":0,"live\_object\_size":0},"pid":14941,"resource\_type":"js\_heap","test\_data":100,"time":1752564700511,"uid":20020181}}
    
    In the preceding information, the **test\_data** field in **eventInfo** is the content of the key-value pair set in step 1.
    

## Step 3: Subscribing to js\_heap Snapshots in the nolog Version

After receiving the subscribed event, the application should obtain the path of the heap snapshot file from the **external\_log** field of the event, move or upload the file to the cloud as soon as possible, and then delete the original heap snapshot file. Otherwise, the next heap snapshot file may fail to be generated due to insufficient storage space (up to 2 GB) of the application sandbox path directory.

Change the extension of the .log file generated after subscription to **.rawheap**, use [rawheap-translator](../../../../../../debugging-commands/command-line-utilities/rawheap-translator/document.md) to convert the file to a .heapsnapshot file, and open the file using DevEco Studio or a browser. For details, see [Importing Heap Snapshots Offline](../../../../../../../../performance-optimization/memory-leak-analysis-snapshot/basic-operations-with-memory-snapshot-analysis/document.md#section6760173514388).

Since API version 14, you can change the log file name extension to **.rawheap** and import it to DevEco Studio for display. For details, see [Importing Memory Snapshots Offline](../../../../../../../../performance-optimization/memory-leak-analysis-snapshot/basic-operations-with-memory-snapshot-analysis/document.md#section6760173514388).

You can select either of the following methods:

Method 1: Configure the following environment variables in the **AppScope/app.json5** file:

"appEnvironments": \[
  {
    "name": "DFX\_RESOURCE\_OVERLIMIT\_OPTIONS",
    "value": "oomdump:enable"
  }
\]

**VM heap snapshot generation specifications of the nolog version**

The heap snapshot file size is about 0.4 GB to 1.2 GB (about 50 MB to 100 MB after being compressed into a .zip package). Due to the large size, the system controls the number of times that heap snapshots are generated. The specifications are as follows:

-   Device: The JS heap snapshot file can be generated for five times a week. If this limit is exceeded, all applications cannot generate heap snapshots.
    
-   Application: The JS heap snapshot file can be generated only once a week.
    
-   If the remaining storage space of the device is less than 30 GB, **oomdump** is not triggered.
    
    During debugging, you can adjust the system time to seven days later and restart the device to reset the number of times that the application triggers **oomdump**, so that you can quickly complete function adaptation and verification.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Q8kbil1pSsKmhb_nPfh4yw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062028Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A042D98C8B8A147251A620DA7A4C473CB72B2ACAE041C939A0AB998A026EC795)

The value **field** in the JSON5 configuration file supports the key-value pair set **key1:value1;key2:value2;...**. Currently, the **oomdump** function can be enabled in the nolog version only for applications configured with the preceding key-value pairs.

Method 2: Call **setEventConfig** and pass in the following parameters:

let configParams: Record<string, hiAppEvent.ParamType> = {
  "js\_heap\_logtype": "event\_rawheap",
};

hiAppEvent.setEventConfig(hiAppEvent.event.RESOURCE\_OVERLIMIT, configParams);

The number of heap snapshots generated by method 2 is not restricted by the VM heap snapshot generation specifications of the nolog version.
