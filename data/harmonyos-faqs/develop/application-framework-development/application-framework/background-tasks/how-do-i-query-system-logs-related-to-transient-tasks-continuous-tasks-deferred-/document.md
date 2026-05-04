# How do I query system logs related to transient tasks, continuous tasks, deferred tasks, and agent-powered reminders in background tasks?

The following uses a transient task as an example. You can use the keyword **C01711/TRANSIENT\_TASK** in the log to query the status of a transient task, including the request status, remaining time, and cancellation status.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/kC9l63NSQ_eG4xkShljIqA/en-us_image_0000002194318356.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062540Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F062D0B43A6B656FBE88BA0D48B235F0F9D0125F74722BB646270D3BBF2F56F1 "Click to enlarge")

-   **request suspend success...**: The transient task is successfully requested.
-   **get remain time pkg...**: remaining time of the transient task.
-   **cancel suspend delay...**: The transient task is successfully canceled.

Add more log flags to background tasks:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/auU7bduxRZSG_grpmwWnHg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062540Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C4D58653315554484CBC431AD724C8E3722F4203E62E3F4A1E403FBD59618DB0)

-   Transient task: **TRANSIENT\_TASK**

-   Continuous task: **CONTINUOUS\_TASK**

-   Deferred task: **WORK\_SCHEDULER**

-   Agent-powered reminder: **ANS\_REMINDER**
