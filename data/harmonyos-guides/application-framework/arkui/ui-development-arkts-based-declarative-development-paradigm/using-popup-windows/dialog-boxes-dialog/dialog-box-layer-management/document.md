# Dialog Box Layer Management

In ArkUI, dialog boxes are directly mounted to the root node in ascending order of their levels. Under the root node, a dialog box on the right is displayed on top of a dialog box on the left. The newly created dialog box is inserted into the corresponding position based on its level. Dialog boxes with the same level are mounted in the order they were created.

Since API version 18, you can set the [levelOrder](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter to manage the display sequence of dialog boxes. This lets you control which dialog box appears on top of others.

#### Constraints

Using **levelOrder** to manage the display sequence of dialog boxes is only supported for dialog boxes created using the following APIs: [openCustomDialog](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md), [CustomDialog](../basic-custom-dialog-box-customdialog/document.md), [AlertDialog](../fixed-style-dialog-box/document.md#alert-dialog-box-alertdialog), [ActionSheet](../fixed-style-dialog-box/document.md#action-sheet-actionsheet), and [showDialog](../fixed-style-dialog-box/document.md#common-dialog-box-showdialog).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/mVSZBA17SRCO8_nf2HNTpg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C60B0A5D506D852E780317934692C2918383A98BDFADD2974354A9CF8EEEA1B)

Dialog box layer management does not support subwindow scenarios. If **showInSubWindow** is set to **true**, the **levelOrder** parameter has no effect, and the display sequence of dialog boxes cannot be dynamically updated.

#### Creating Dialog Boxes at Different Levels

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/qp95dJDVRuyBFE1LH7692A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E50BFDA5651FBA4B55983FEE5C2B86ACB150F3284ACFC951F15E241CEF63E7D6)

For details about the variables, see [Sample Code](#sample-code).

1.  Initialize a dialog box content area with a **Text** component.
    
    @Builder
    normalCustomDialog(index: number) {
      Column() {
        // Configure the resource whose name is 'open\_normal\_dialog' and value is a non-empty string in the resources\\base\\element\\string.json file.
        Text(this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('open\_normal\_dialog') as string +
          index).fontSize(30)
      }.height(400).padding(5).justifyContent(FlexAlign.SpaceBetween)
    }
    
2.  Initialize another dialog box content area with a button to open a common dialog box: In the click event, call the [getPromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getpromptaction) API in [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) to obtain a [PromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction) object. Then, use this object to call the [openCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialog12) API and set the [levelOrder](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter to **0** to create a normal-level dialog box.
    
    @Builder
    topCustomDialog() {
      Column() {
        // Replace $r('app.string.top\_dialog') with the actual resource file. In this example, the value in the resource file is "I am a top-level dialog box."
        Text($r('app.string.top\_dialog')).fontSize(30)
        Row({ space: 50 }) {
          // Replace $r('app.string.open\_dialog') with the actual resource file. In this example, the value in the resource file is "Open Normal Dialog Box."
          Button($r('app.string.open\_dialog'))
            .onClick(() => {
              this.getUIContext().getPromptAction().openCustomDialog({
                builder: () => {
                  this.normalCustomDialog(this.dialogIndex);
                },
                levelOrder: LevelOrder.clamp(0),
              })
                .catch((err: BusinessError) => {
                  hilog.error(DOMAIN, 'dialogBoxLayer', 'openCustomDialog error: ' + err.code + '' + err.message);
                });
              this.dialogIndex++;
            })
        }
      }.height(200).padding(5).justifyContent(FlexAlign.SpaceBetween)
    }
    
3.  Create a top-level dialog box: In the click event, call the [getPromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getpromptaction) API in [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) to obtain a [PromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction) object. Then, use this object to call the [openCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialog12) API and set the [levelOrder](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter to **100000** to create a top-level dialog box.
    
    this.getUIContext().getPromptAction().openCustomDialog({
      builder: () => {
        this.topCustomDialog();
      },
      levelOrder: LevelOrder.clamp(100000)
    }).catch((err: BusinessError) => {
      hilog.error(DOMAIN, 'dialogBoxLayer', 'openCustomDialog error: ' + err.code + ' ' + err.message);
    });
    

#### Sample Code

import { LevelOrder } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const INDEX: number = 0;
const DOMAIN = 0x0000;

@Entry
@Component
export struct DialogBoxLayer {
  @StorageLink('dialogIndex') dialogIndex: number = INDEX;

  @Builder
  normalCustomDialog(index: number) {
    Column() {
      // Configure the resource whose name is 'open\_normal\_dialog' and value is a non-empty string in the resources\\base\\element\\string.json file.
      Text(this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('open\_normal\_dialog') as string +
        index).fontSize(30)
    }.height(400).padding(5).justifyContent(FlexAlign.SpaceBetween)
  }

  @Builder
  topCustomDialog() {
    Column() {
      // Replace $r('app.string.top\_dialog') with the actual resource file. In this example, the value in the resource file is "I am a top-level dialog box."
      Text($r('app.string.top\_dialog')).fontSize(30)
      Row({ space: 50 }) {
        // Replace $r('app.string.open\_dialog') with the actual resource file. In this example, the value in the resource file is "Open Normal Dialog Box."
        Button($r('app.string.open\_dialog'))
          .onClick(() => {
            this.getUIContext().getPromptAction().openCustomDialog({
              builder: () => {
                this.normalCustomDialog(this.dialogIndex);
              },
              levelOrder: LevelOrder.clamp(0),
            })
              .catch((err: BusinessError) => {
                hilog.error(DOMAIN, 'dialogBoxLayer', 'openCustomDialog error: ' + err.code + '' + err.message);
              });
            this.dialogIndex++;
          })
      }
    }.height(200).padding(5).justifyContent(FlexAlign.SpaceBetween)
  }

  build() {
    NavDestination() {
      Row() {
        Column({ space: 5 }) {
          // Replace $r('app.string.click\_dialog') with the actual resource file. In this example, the value in the resource file is "Show Dialog Box."
          Button($r('app.string.click\_dialog'))
            .fontSize(20)
            .onClick(() => {
              this.getUIContext().getPromptAction().openCustomDialog({
                builder: () => {
                  this.topCustomDialog();
                },
                levelOrder: LevelOrder.clamp(100000)
              }).catch((err: BusinessError) => {
                hilog.error(DOMAIN, 'dialogBoxLayer', 'openCustomDialog error: ' + err.code + ' ' + err.message);
              });
            })
        }.width('100%')
      }
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/kijxxT3WSSyygAKWR-f1KA/en-us_image_0000002537764734.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB7D7DF15F4717E19CD7E4630E4A18B083D1479DDE9D7585D3F5FF1F295BD465)
