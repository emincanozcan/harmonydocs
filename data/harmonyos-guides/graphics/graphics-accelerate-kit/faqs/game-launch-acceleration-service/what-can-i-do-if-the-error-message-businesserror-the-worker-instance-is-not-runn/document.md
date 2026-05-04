# What Can I Do If the Error Message "BusinessError: The Worker instance is not running, maybe worker is terminated when PostMessage" Is Frequently Recorded in Logs?

This error message is frequently recorded because **the worker thread crashes**.

You can find worker.onerror information similar to the following in logs:

TuanjieMainWorker Error TypeError: undefined is not callable entry|entry|1.0.0|src/main/ets/workers/TuanjieMainWorkerHandler.ts

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/W7n1_7uHTYSG__Bd2oeIcA/en-us_image_0000002486121014.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062053Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A03E625AE5627D66EF320B007ECE05CBD4AA11E73D8D2688D848F001C844658A)

Check whether the following symptoms occur at the same time based on the worker.onerror log information:

-   A third-party SDK is destroyed in the **onDestroy** lifecycle.
-   After the third-party SDK is destroyed, messages are still sent to the worker thread.
-   The third-party SDK is still used during message processing, and the exception is not handled.

After a user swipes up to exit the game for which second-level launch is enabled, the game does not destroy the worker thread and Tuanjie engine. However, if the preceding symptoms occur at the same time, the worker thread will crash, resulting in frequent recording of the following error information in logs:

BusinessError: The Worker instance is not running, maybe worker is terminated when PostMessage
