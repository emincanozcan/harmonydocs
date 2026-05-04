# app.js

#### Application Lifecycle4+

You can implement lifecycle logic specific to your application in the **app.js** file. Available application lifecycle functions are as follows:

-   **onCreate()**: called when an application is created
    
-   **onDestroy()**: called when an application is destroyed
    

In the following example, logs are printed only in the lifecycle functions.

// app.js
export default {
  onCreate() {
    console.info('Application onCreate');
  },
  onDestroy() {
    console.info('Application onDestroy');
  },
}

#### Application Object10+

| Attribute | Type | Description |
| :-- | :-- | :-- |
| getApp | Function | Obtains the data object exposed in **app.js** from the page JS file. This API works globally. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/i0H2LBMuRs-n8JYG4vdopQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3D5BDFA71375C6C90B3AEDF196980FDF24846D028F26EB5E3A482EF333E3CA05)

The application object is global data and occupies JS memory before the application exits. Although it facilitates data sharing between different pages, exercise caution when using it on small-system devices, whose memory is small. If they are overused, exceptions may occur due to insufficient memory when the application displays complex pages.

The following is an example:

Declare the application object in **app.js**.

// app.js
export default {
    data: {
        test: "by getApp"
    },
    onCreate() {
        console.info('Application onCreate');
    },
    onDestroy() {
        console.info('Application onDestroy');
    },
};

Access the application object on a specific page.

// index.js
export default {
    data: {
        title: ""
    },
    onInit() {
        if (typeof getApp !== 'undefined') {
            var appData = getApp().data;
            if (typeof appData !== 'undefined') {
                this.title = appData.name; // read from app data
            }
        }
    },
    clickHandler() {
        if (typeof getApp !== 'undefined') {
            var appData = getApp().data;
            if (typeof appData !== 'undefined') {
                appData.name = this.title; // write to app data
            }
        }
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/BeSL_DeFTOueXgjqrjIVuw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=84B8F748C23922501EDEB9EA3B9E946239D982F8529A8D261C5662FDDA51AC8C)

To ensure that the application can run properly on an earlier version that does not support **getApp**, compatibility processing must be performed in the code. That is, before using **getApp**, check whether it is available.
