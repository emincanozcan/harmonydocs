# How do I check whether the WorkSchedulerExtensionAbility callbacks onWorkStart and onWorkStop are correctly implemented?

After the deferred task is requested, its callback can be triggered only when the required conditions are met. To quickly perform the verification, trigger the callback manually using the following hidumper command.

hdc shell hidumper -s 1904 -a '-t com.hmos.workschedulerdemo MyWorkSchedulerExtensionAbility'

Replace **com.hmos.workschedulerdemo** and **MyWorkSchedulerExtensionAbility** with the actual bundle name and ability name of the application.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/Zo45FPkvQ_6y1SqtGAuK6w/en-us_image_0000002194317960.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062540Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A7D39267B8C7A0BDD45FD90D1C12EE884B42291DBEF531E0698BD5ECF4294D78 "Click to enlarge")
