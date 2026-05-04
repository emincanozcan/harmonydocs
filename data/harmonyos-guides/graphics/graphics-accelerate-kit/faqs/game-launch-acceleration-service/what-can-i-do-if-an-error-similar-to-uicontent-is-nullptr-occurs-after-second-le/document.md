# What Can I Do If an Error Similar to "UIContent is nullptr" Occurs After Second-Level Game Launch, Causing Sign-in and Other Exceptions?

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/NzSdTe5IQMSM-HpnXDdmqQ/en-us_image_0000002485961064.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062053Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BB77C066234E2BBE585574E74BFC3182AE48E66690C7A756D8C774F46C2248C6)

This error occurs because the **UIAbilityContext** value is not updated after second-level game launch.

In this case, you need to perform the following operations:

1.  Check whether the **UIAbilityContext** value is updated after the game is launched and enters the **onCreate** lifecycle.
    
    For example, **AbilityContext** must be set outside of the **isFirstLaunchFlag** check.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/l3xi5R1PTh2CJKVxzJg9wQ/en-us_image_0000002485961126.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062053Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BD385FDDBAFDE6C47D4A97B2FB3769346BB079ECF1F8A31BE031F1FC0BB6345)
    
2.  For a third-party SDK that relies on **UIAbilityContext**, check whether the **UIAbilityContext** value is updated accordingly each time the game is launched.
