# PageAbility Lifecycle

The PageAbility lifecycle defines all states of a PageAbility, such as **INACTIVE**, **ACTIVE**, and **BACKGROUND**. The figure below shows the lifecycle state transition.

**Figure 1** PageAbility lifecycle

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/LUZhxyHrQiaS-TyFLQxB6A/en-us_image_0000002537764366.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061917Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=73977BD7118B203A3F6FC8BF9C28F887A4846F9F97015642D97D067CAA280D7C)

**Table 1** PageAbility lifecycle states

| State | Description |
| :-- | :-- |
| UNINITIALIZED | The PageAbility is not initialized. This is a temporary state, from which a PageAbility changes directly to the **INITIAL** state upon its creation. |
| INITIAL | The PageAbility is initialized but not running. The PageAbility enters the **INACTIVE** state after it is started. |
| INACTIVE | The PageAbility is visible but does not gain focus. |
| ACTIVE | The PageAbility runs in the foreground and has focus. |
| BACKGROUND | The PageAbility runs in the background. After being re-activated, the PageAbility enters the **ACTIVE** state. After being destroyed, it enters the **INITIAL** state. |

You can implement the lifecycle callbacks (as described in the table below) in **app.js** or **app.ets**.

**Table 2** PageAbility lifecycle callbacks

| API | Description |
| :-- | :-- |
| onCreate() | Called when the ability is started for the first time. You can initialize the application in this callback. |
| onDestroy() | Called when the ability is destroyed. In this callback, you can make preparations for application exit, such as recycling resources and clearing the cache. |
| onActive() | Called when the ability is switched to the foreground and gains focus. |
| onInactive() | Called when the ability loses focus. An ability loses focus when it is about to enter the background state. |
| onShow() | Called when the ability is switched from the background to the foreground. In this case, the ability is visible to users. |
| onHide() | Called when the ability is switched from the foreground to the background. In this case, the ability is invisible to users. |

The following figure shows the relationship between lifecycle callbacks and lifecycle states of the PageAbility.

Figure 2 Relationship between lifecycle callbacks and lifecycle states

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/npEGXxpFTL26geIGpTy8jA/en-us_image_0000002537924306.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061917Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A5ADE90B31BA5F1D38D3CE2C0585E714525CD6D720E7403F4FCCB95BA2D7ACC3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/fIfeuT5KTnWv5pF2cTSO1w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061917Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=49C490A028129C18B6BC0F3CC3BC31F84354E66BCAB4F7D1E1DA1D23D0A5CC53)

-   The PageAbility lifecycle callbacks are synchronous.
-   The **app.js** file provides only the **onCreate** and **onDestroy** callbacks, and the **app.ets** file provides the full lifecycle callbacks.
