# Lifecycle

#### Application lifecycle

You can define the following application lifecycle methods in the **app.js** file.

| Attribute | Type | Description | Called When |
| :-- | :-- | :-- | :-- |
| onCreate | () => void | Listens for application creation. | The application is created. |
| onDestroy | () => void | Listens for application destruction. | The application exits. |

#### Page Lifecycle

You can define the following page lifecycle functions in the **.js** file of the page.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/OcaAhHJwT4ellbJpP0H_Pw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E34A67303F01A63E71598808008FA430F1FF31601AA8782474BE8FDBFEA18B1E)

To avoid affecting the page switching performance, do not perform complex, time-consuming operations in a lifecycle function.

| Attribute | Type | Description | Called When |
| :-- | :-- | :-- | :-- |
| onInit | () => void | Listens for page initialization. | Page initialization is complete. This function is called only once in the page lifecycle. |
| onReady | () => void | Listens for page creation. | A page is created. This function is called only once in the page lifecycle. |
| onShow | () => void | Listens for page display. | The page is displayed. |
| onHide | () => void | Listens for page hiding. | The page is hidden. |
| onDestroy | () => void | Listens for page destruction. | The page is destroyed. |

The lifecycle functions of page A are called in the following sequence:

-   Open page A: Call onInit(), onReady(), and onShow() in sequence.
-   Open page B on page A: onHide() -> onDestroy()
-   Go back to page A from page B: onInit() -> onReady() -> onShow()
-   Exit page A: onHide() -> onDestroy()
-   Hide page A: onHide()
-   Show background page A on the foreground: onShow()

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/2Nv_KnPxRnqOl5webzD7HQ/en-us_image_0000002568765917.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=59E2A873503A8FBA04CE6B260AFE286890930AFEC1D11D095FB404A04C302E76)
