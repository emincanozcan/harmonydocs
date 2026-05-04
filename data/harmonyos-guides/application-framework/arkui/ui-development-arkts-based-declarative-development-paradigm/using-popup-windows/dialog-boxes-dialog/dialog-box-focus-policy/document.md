# Dialog Box Focus Policy

The focus strategy of ArkUI dialog boxes can be configured to determine whether to interrupt the user's current operation and shift focus to the newly opened dialog box. If the dialog box is set not to acquire focus, it will not interrupt the user's current operation when it appears. For example, when a user is entering text in a text box, a newly opened dialog box will not close the soft keyboard, and focus will remain on the text box.

Since API version 19, the [focusable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter can be used to control whether a dialog box acquires focus.

#### Constraints

The [openCustomDialog](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md) and [CustomDialog](../basic-custom-dialog-box-customdialog/document.md) APIs support management focus acquisition through the **focusable** parameter.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/8Mpm8GZQTyia7qpBB-TBKQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F8D47968A98D7AD6250FECD40A43F8F9BEF138680153533B7D9F20DECA3C8018)

Only dialog boxes that are displayed on top of the current window can acquire focus.

#### Creating a Non-Focusable Dialog Box

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/LyYWNti4SCqax226LlwmiQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B9E4D7B4A5048B3782968256050456985AAD269ECF27D67BFB60C4D6826BC2E7)

For details about the variables, see [Example](#example).

1.  Initialize a dialog box content area containing a **Text** component.
    
    @State dialogIdIndex: number = 0;
    // Configure the resource whose name is 'dialog\_message' and value is a non-empty string in the resources\\base\\element\\string.json file.
    private message: string =
      this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('dialog\_message') as string;
    
    @Builder
    customDialogComponent() {
      Column({ space: 5 }) {
        Text(this.message + this.dialogIdIndex)
          .fontSize(30)
      }
      .height(200)
      .padding(5)
      .justifyContent(FlexAlign.SpaceBetween)
    }
    
2.  Create a **TextInput** component. In its **onChange** event function, obtain the [PromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction) object by calling the [getPromptAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getpromptaction) API of [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext). Then, use this object to call the [openCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialog12) API and set the [focusable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction#basedialogoptions11) parameter to **false** to create the dialog box.
    
    TextInput()
      .onChange(() => {
        this.dialogIdIndex++;
        this.getUIContext().getPromptAction().openCustomDialog({
          builder: () => {
            this.customDialogComponent();
          },
          focusable: false
        }).then((dialogId: number) => {
          setTimeout(() => {
            this.getUIContext().getPromptAction().closeCustomDialog(dialogId);
          }, 3000);
        });
      })
    

#### Example

This example demonstrates how to achieve the following effect: When the user is entering text in the text box, the newly opened dialog box will not close the soft keyboard, and focus will remain on the text box.

@Entry
@Component
export struct Index {
  @State dialogIdIndex: number = 0;
  // Configure the resource whose name is 'dialog\_message' and value is a non-empty string in the resources\\base\\element\\string.json file.
  private message: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('dialog\_message') as string;

  @Builder
  customDialogComponent() {
    Column({ space: 5 }) {
      Text(this.message + this.dialogIdIndex)
        .fontSize(30)
    }
    .height(200)
    .padding(5)
    .justifyContent(FlexAlign.SpaceBetween)
  }

  build() {
    NavDestination() {
      Column({ space: 5 }) {
        TextInput()
          .onChange(() => {
            this.dialogIdIndex++;
            this.getUIContext().getPromptAction().openCustomDialog({
              builder: () => {
                this.customDialogComponent();
              },
              focusable: false
            }).then((dialogId: number) => {
              setTimeout(() => {
                this.getUIContext().getPromptAction().closeCustomDialog(dialogId);
              }, 3000);
            });
          })
      }.width('100%')
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/UtjcD2W7TIS7WClaSkzngg/en-us_image_0000002537924674.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=004C1FC18A20DF127EB8956732355C6E5E839D7D9CE878C76A9408B5DE67D1BB)
