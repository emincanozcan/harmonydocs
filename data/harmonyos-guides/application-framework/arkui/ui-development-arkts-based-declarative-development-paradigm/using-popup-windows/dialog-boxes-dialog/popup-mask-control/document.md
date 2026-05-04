# Popup Mask Control

You can customize not only the content of popups but also their mask behavior. This topic introduces ArkUI's popup mask control capabilities, including dismiss-on-click behavior, mask area, mask color, and mask animations.

#### Constraints

ArkUI provides various popup types with different mask customization capabilities as detailed below.

| API & Component | autoCancel | maskRect | isModal | immersiveMode |
| :-- | :-- | :-- | :-- | :-- |
| [openCustomDialog](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md) | Supported | Supported | Supported | Supported |
| [openCustomDialogWithController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialogwithcontroller18) | Supported | Supported | Supported | Supported |
| [presentCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#presentcustomdialog18) | Supported | Supported | Supported | Supported |
| [updateCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#updatecustomdialog12) | Supported | Not supported | Not supported | Not supported |
| [CustomDialog](../basic-custom-dialog-box-customdialog/document.md) | Supported | Supported | Supported | Supported |
| [showDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showdialog) | Not supported | Supported | Supported | Supported |
| [showAlertDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showalertdialog) | Supported | Supported | Supported | Supported |
| [showActionSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showactionsheet) | Supported | Supported | Supported | Supported |
| [showActionMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showactionmenu11) | Not supported | Not supported | Supported | Supported |
| [showDatePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showdatepickerdialog) | Not supported | Supported | Not supported | Not supported |
| [CalendarPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-calendarpicker-dialog) | Not supported | Not supported | Not supported | Not supported |
| [showTimePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtimepickerdialog) | Not supported | Supported | Not supported | Not supported |
| [showTextPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtextpickerdialog) | Not supported | Supported | Not supported | Not supported |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/jw8gYqcYQJWYZY2CKJvH1Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A5A9F4DC354C336320FEAAA00E5DA3A56B0DC344E13B767C789CDDC02DC22AC6)

-   **autoCancel**: controls whether clicking the mask dismisses the popup.
    
-   **maskRect**: customizes the mask size and position. Events within the mask area are blocked.
    
-   **isModal**: specifies whether the popup is a modal. Non-modal popups have no mask and allow background interactions, while modal popups have a mask and block background interactions.
    
-   **immersiveMode** (supported since API version 15): extends the mask to the status and navigation bars when **levelMode** is set to **LevelMode.EMBEDDED**.
    

| API & Component | maskColor | transition | maskTransition |
| :-- | :-- | :-- | :-- |
| [openCustomDialog](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md) | Supported | Supported | Supported |
| [openCustomDialogWithController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialogwithcontroller18) | Supported | Supported | Supported |
| [presentCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#presentcustomdialog18) | Supported | Supported | Supported |
| [updateCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#updatecustomdialog12) | Supported | Not supported | Not supported |
| [CustomDialog](../basic-custom-dialog-box-customdialog/document.md) | Supported | Not supported (use **openAnimation** and **closeAnimation**) | Not supported |
| [showDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showdialog) | Not supported | Not supported | Not supported |
| [showAlertDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showalertdialog) | Not supported | Supported | Not supported |
| [showActionSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showactionsheet) | Not supported | Supported | Not supported |
| [showActionMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showactionmenu11) | Not supported | Not supported | Not supported |
| [showDatePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showdatepickerdialog) | Not supported | Not supported | Not supported |
| [CalendarPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-calendarpicker-dialog) | Not supported | Not supported | Not supported |
| [showTimePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtimepickerdialog) | Not supported | Not supported | Not supported |
| [showTextPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtextpickerdialog) | Not supported | Not supported | Not supported |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/kgPfBB-CRICFg_LiSTX4pg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A78CF53281F158ED21A8C53DB85257FE24A01368A4119B2F8D0ABA3482514EA1)

-   **maskColor**: customizes the color of the popup mask.
    
-   **openAnimation**: customizes the popup entry animation, which also affects the mask animation. This API only supports simple animation settings and does not support complex animation customization.
    
-   **closeAnimation**: customizes the popup exit animation, which also affects the mask animation. This API only supports simple animation settings and does not support complex animation customization.
    
-   **transition**: customizes the popup entry and exit animation, which also affect the mask animation.
    
-   **maskTransition** (supported since API version 19): customizes the popup mask animation.
    

#### Popup Mask Visibility Control

The **autoCancel** and **isModal** attributes control the visibility of the popup mask.

Set **autoCancel** to **false** to disable the default behavior of dismissing the popup when the mask is touched.

  autoCancelOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    autoCancel: false,
  } as promptAction.CustomDialogOptions;
  // ···
  build() {
    NavDestination() {
      Column() {
        Button('openCustomDialog autoCancel:false')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.autoCancelOpt)
          })
         
        // ···
      }
      .width('100%')
      .height('100%')
    }
  }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/I6E9McbzS7ewBNqgKpcSdQ/en-us_image_0000002568684451.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1645E8AC99E06C7480152543498C5232635703681FF29E627D66F905C2CCBDF4)

Set **isModal** to **false** to change the default modal popup to a non-modal popup.

  modalOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    isModal: false,
  } as promptAction.CustomDialogOptions;
  // ···
  build() {
    NavDestination() {
      Column() {
        // ···
        Button('openCustomDialog isModal:false')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.modalOpt)
          })

        // ···
      }
      .width('100%')
      .height('100%')
    }
  }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/apHX9Fd_TfK8FfEHp4Tn8g/en-us_image_0000002568764461.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F1B9C8828EBB325AA574B6414E0A124A1DF449DE25F401C3151A59E52E084F0)

#### Popup Mask Style Control

This example demonstrates the popup's mask style control capabilities using **maskRect**, **immersiveMode**, and **maskColor**.

Set **maskRect** and **maskColor** to set the mask area and mask color.

  maskOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    maskRect: {
      x: 0,
      y: 10,
      width: '100%',
      height: '90%'
    },
    maskColor: '#33AA0000'
  } as promptAction.CustomDialogOptions;
  // ···
  build() {
    NavDestination() {
      Column() {
        // ···
        Button('openCustomDialog maskOpt')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.maskOpt)
          })

        // ···
      }
      .width('100%')
      .height('100%')
    }
  }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/axLqaj3oRRepto-VDWpK7g/en-us_image_0000002537764736.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDA300384FD47B9DF67DC8BF8071346E6FB2215F80E194FDA9973CA0F83D1391)

When **levelMode** is set to **LevelMode.EMBEDDED**, the following example shows how different **immersiveMode** values affect the mask's extension to the navigation bar and status bar.

  @State immersiveMode: ImmersiveMode = ImmersiveMode.DEFAULT;
  // ···
  build() {
    NavDestination() {
      Column() {
        // ···
        Button('openCustomDialog immersiveMode')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.immersiveMode =
              this.immersiveMode == ImmersiveMode.DEFAULT ? ImmersiveMode.EXTEND : ImmersiveMode.DEFAULT;
            this.getUIContext().getPromptAction().openCustomDialog({
              builder: () => {
                this.myBuilder();
              },
              levelMode: LevelMode.EMBEDDED,
              immersiveMode: this.immersiveMode,
            })
          })

        // ···
      }
      .width('100%')
      .height('100%')
    }
  }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TmhWdS8WSzaxzWIf743yoA/en-us_image_0000002537924676.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB561EB4C44811730F01C0E1A4F4AC5EC706527640B19778DA7866DEAD61F93B)

#### Popup Mask Animation Control

This example demonstrates the popup's mask animation capabilities using **transition** and **maskTransition**.

Set **transition** to implement a unified animation for both the popup and its mask.

  transitionOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    transition: TransitionEffect.OPACITY.animation({ duration: 3000 })
  } as promptAction.CustomDialogOptions;
  // ···
  build() {
    NavDestination() {
      Column() {
        // ···
        Button('openCustomDialog transition')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.transitionOpt);
          })

        // ···
      }
      .width('100%')
      .height('100%')
    }
  }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/OYtXLohNTyCuDf88-amCdg/en-us_image_0000002568684453.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F5558BB7BAEDF52A4262B5FCE415C5E72859747F676617FF5BD1DDA7925FE951)

Sets **maskTransition** to implement independent animation customization for the popup's mask.

Button('openCustomDialog maskTransition')
  .width('100%')
  .margin({ top: 10 })
  .onClick(() => {
    this.getUIContext().getPromptAction().openCustomDialog({
      builder: () => {
        this.myBuilder();
      },
      maskTransition: TransitionEffect.OPACITY.animation({ duration: 2000 })
        .combine(TransitionEffect.rotate({ z: 1, angle: 180 })),
    });
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/BIPSskEYQIysgJhwjhcO_A/en-us_image_0000002568764463.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=812DBFBE62721781AB1FA971F89F9AB9FB59F53316C98B8C99793E3C3F7DE214)

Although [CustomDialog](../basic-custom-dialog-box-customdialog/document.md) does not support the **transition** API, the corresponding **openAnimation** and **closeAnimation** APIs can be used to customize the animation for opening and closing the popup. Example code is as follows:

// xxx.ets

@CustomDialog
@Component
struct CustomDialogAnimationBuilder {
  controller?: CustomDialogController;

  build() {
    Column() {
      Text('title')
        .margin(10)
        .fontSize(20)
      Button('button1')
        .margin(10)
        .fontSize(20)
        .onClick(() => {
          this.controller?.close();
        })
      Button('button2')
        .margin(10)
        .fontSize(20)
        .onClick(() => {
          this.controller?.close();
        })
    }.width('100%')
    .height('50%')
  }
}

@Entry
@Component
export struct CustomDialogAnimation {
  animationController: CustomDialogController | null =
    new CustomDialogController({
      builder: CustomDialogAnimationBuilder(),
      closeAnimation: { duration: 2000 },
      openAnimation: { duration: 2000 }
    });

  aboutToDisappear(): void {
    this.animationController = null;
  }

  build() {
    NavDestination() {
      Column() {
        Button('CustomDialogController animate')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.animationController?.open();
          })
      }
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/5NJJi532Sqqwj5I3aQQWbQ/en-us_image_0000002537764738.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F6EEC696F52E47E6CC8D888CBBDC1FB8F1152A5C4868E57660CF446892964E26)

#### Complete Sample Code

// xxx.ets
import { ImmersiveMode, LevelMode, promptAction } from '@kit.ArkUI';

@Entry
@Component
export struct CustomDialogControl {
  @State immersiveMode: ImmersiveMode = ImmersiveMode.DEFAULT;

  autoCancelOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    autoCancel: false,
  } as promptAction.CustomDialogOptions;

  modalOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    isModal: false,
  } as promptAction.CustomDialogOptions;

  maskOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    maskRect: {
      x: 0,
      y: 10,
      width: '100%',
      height: '90%'
    },
    maskColor: '#33AA0000'
  } as promptAction.CustomDialogOptions;
  
  transitionOpt: promptAction.CustomDialogOptions = {
    builder: () => {
      this.myBuilder();
    },
    transition: TransitionEffect.OPACITY.animation({ duration: 3000 })
  } as promptAction.CustomDialogOptions;

  @Builder
  myBuilder() {
    Column() {
      Text('title').margin(10).fontSize(20)
      Button('button1').margin(10).fontSize(20)
      Button('button2').margin(10).fontSize(20)
    }.width('100%').height('50%')
  }

  build() {
    NavDestination() {
      Column() {
        Button('openCustomDialog autoCancel:false')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.autoCancelOpt)
          })
         
        Button('openCustomDialog isModal:false')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.modalOpt)
          })

        Button('openCustomDialog maskOpt')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.maskOpt)
          })

        Button('openCustomDialog transition')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog(this.transitionOpt);
          })

        Button('openCustomDialog immersiveMode')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.immersiveMode =
              this.immersiveMode == ImmersiveMode.DEFAULT ? ImmersiveMode.EXTEND : ImmersiveMode.DEFAULT;
            this.getUIContext().getPromptAction().openCustomDialog({
              builder: () => {
                this.myBuilder();
              },
              levelMode: LevelMode.EMBEDDED,
              immersiveMode: this.immersiveMode,
            })
          })

        Button('openCustomDialog maskTransition')
          .width('100%')
          .margin({ top: 10 })
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog({
              builder: () => {
                this.myBuilder();
              },
              maskTransition: TransitionEffect.OPACITY.animation({ duration: 2000 })
                .combine(TransitionEffect.rotate({ z: 1, angle: 180 })),
            });
          })
      }
      .width('100%')
      .height('100%')
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/fESLMaRwTWmjSXsAnDmyHQ/en-us_image_0000002537924678.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7345636F90A8DCD1AD17EFECDF6B24CCF917C09CA2558B5C63F414DCD9C871A7)
