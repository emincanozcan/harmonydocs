# Dialog Box Overview

A dialog box is a modal window designed to temporarily display information or pending operations that require user attention without disrupting the user's current context. Users are required to address the dialog box's content before they can return to their previous tasks. The dialog box may not be bound to any specific component and typically contains a variety of elements such as text, lists, text boxes, and images to create a comprehensive layout. ArkUI offers two types of dialog box components to suit different needs: custom and fixed-style.

-   Custom dialog box: allows you to pass in custom components to define the appearance and behavior of the dialog box. Available APIs include **CustomDialog** and **openCustomDialog**.
-   Fixed-style dialog box: offers a predefined structure for simple and standard interactions. Available APIs include **AlertDialog**, **ActionSheet**, **PickerDialog**, **showDialog**, and **showActionMenu**.

#### Use Cases

| Item | Description |
| :-- | :-- |
| [Global custom dialog box independent of UI components (openCustomDialog)](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md) | Use to dynamically update the attributes of the custom dialog box. |
| [Basic custom dialog box (CustomDialog)](../basic-custom-dialog-box-customdialog/document.md) | Customize the components and content within the dialog box. |
| [Alert dialog box (AlertDialog)](../fixed-style-dialog-box/document.md#alert-dialog-box-alertdialog) | Use to display critical information or operations requiring user focus. Suitable for sensitive action confirmations. |
| [Action sheet (ActionSheet)](../fixed-style-dialog-box/document.md#action-sheet-actionsheet) | Use to present lists that require user attention or confirmation. |
| [Picker dialog box (PickerDialog)](../fixed-style-dialog-box/document.md#picker-dialog-box-pickerdialog) | Use to allow users to select dates, time, or text. |
| [Common dialog box (showDialog)](../fixed-style-dialog-box/document.md#common-dialog-box-showdialog) | Use to handle asynchronous responses after dialog box interactions. |
| [Action menu (showActionMenu)](../fixed-style-dialog-box/document.md#action-menu-showactionmenu) | Used to handle asynchronous responses after action menu interactions. |
| [Page-level dialog box](../page-level-dialog-box/document.md) | Use when the dialog box needs to switch with navigation page changes. |
| [Dialog box layer management](../dialog-box-layer-management/document.md) | Manage the dialog box display sequence using the [levelOrder](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter, available since API version 18. |
| [Dialog controller](../dialog-controller/document.md) | Bind the [DialogController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#dialogcontroller18) using the **controller** parameter, available since API version 18. |
| [Dialog box focus policy](../dialog-box-focus-policy/document.md) | Control dialog box focus acquisition using the [focusable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter, available since API version 19. |
| [Popup mask control](../popup-mask-control/document.md) | Customize the popup mask by setting parameters such as **maskColor** and **maskRect**. |

#### Constraints

-   It is recommended that you use the dialog box APIs provided by [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext).
-   You can use the [getPromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getpromptaction) API in **UIContext** to obtain the [PromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction) object associated with the current UI context.
-   Due to system security policies, custom dialog boxes cannot be displayed while system permission dialog boxes are active.
