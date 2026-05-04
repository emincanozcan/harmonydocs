# Modal Page Overview

Modal pages are interactive popups featuring expansive panels that display critical information or enable operations while maintaining the current context. Unlike conventional popup components, modal pages provide substantially more space for content, which you must populate with custom components. By default, these modal pages require explicit user interaction to dismiss. ArkUI offers two distinct types of modal pages: semi-modal and full-modal, each serving different interaction patterns.

-   Semi-modal: ideal for multi-form effects, allowing for various styles across different device widths. Users can dismiss the semi-modal page through side swiping, touching the mask, touching the close button, or pulling down.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/ccP_c0KXQgSEzCJ8HYmB-w/en-us_image_0000002568684461.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=725955018F368FA98FCE6F0AD12E389F0CEDAAA6D293A12A46EA1064184B8B4D)
    
-   Full-modal: designed for full-screen modal dialog boxes that demand user attention. By default, side swiping is required to dismiss the full-modal page.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/fZtaQzcsQnmzymbokFMI-Q/en-us_image_0000002568764471.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7FD8EF4768D3908190493D00B804F082B94CAA4A463E3710C0795E8CA51EA1F4)
    

#### Available APIs

| API | Description |
| :-- | :-- |
| [bindContentCover](../binding-a-full-modal-page-bindcontentcover/document.md) | Use this API to display a full-modal page. It can work with the transition animation and shared element animation to implement complex transition animation effects, for example, displaying an image in full in the modal upon the click of a thumbnail. |
| [bindSheet](../binding-a-modal-sheet-bindsheet/document.md) | Use this API to display a custom semi-modal page, for example, a sharing confirmation dialog box. |
| [openBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#openbindsheet12)/ [updateBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#updatebindsheet12)/ [closeBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#closebindsheet12) | Use this API for scenarios independent of UI components, such as global application launch, updates, and shutdowns. |

#### Specifications Constraints

-   It is recommended that you use the dialog box APIs provided by **UIContext**. For details about other specifications constraints, see [openBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#openbindsheet12), [updateBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#updatebindsheet12), and [closeBindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#closebindsheet12).
