# Fixed-Style Dialog Box

The fixed-style dialog box uses a predefined layout format, allowing you to focus on providing the required text content without worrying about specific display layout details. This simplifies usage and improves convenience.

#### Constraints

-   You can use the APIs in this document in non-UI pages or certain asynchronous callbacks by calling **UIContext** or **getUIContext**. This operation is not supported by **CalendarPickerDialog**.
    
-   For **showActionMenu** and **showDialog** APIs, you must first call [getPromptAction()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getpromptaction) in **UIContext** to obtain the **PromptAction** object, and then use the object to call the corresponding API.
    
-   For **ActionSheet**, **AlertDialog**, and **PickerDialog** APIs, except **CalendarPickerDialog**, you must first call [getUIContext()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#getuicontext10) in **ohos.window** to obtain the **UIContext** instance, and then use the instance to call the corresponding API. Alternatively, you can obtain a **UIContext** instance through the built-in method [getUIContext()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-api#getuicontext) of the custom component.
    

The dialog boxes created using **showActionMenu**, **showDialog**, **ActionSheet**, or **AlertDialog** can be changed to a non-modal dialog box by setting its **isModal** attribute to **false**.

The dialog boxes created using **showActionMenu**, **showDialog**, **ActionSheet**, or **AlertDialog** do not support setting the font style of the content area, such as font color, size and line breaks. For custom styles, you are advised to use [global custom dialog boxes independent of UI components](../global-custom-dialog-box-independent-of-ui-components-opencustomdialog/document.md) or [basic custom dialog boxes](../basic-custom-dialog-box-customdialog/document.md).

#### Lifecycle

The dialog box provides lifecycle functions to notify users of its lifecycle events. The order in which these lifecycle events are triggered is as follows: **onWillAppear** -> **onDidAppear** -> **onWillDisappear** -> **onDidDisappear**. You can also refer to the API documentation for each component.

Since API version 19, the dialog boxes created using **showDialog**, **ActionSheet**, or **AlertDialog** support the following lifecycle events.

| Name | Type | Description |
| :-- | :-- | :-- |
| onWillAppear | Callback<void> | Triggered before the dialog box display animation. |
| onDidAppear | Callback<void> | Triggered after the dialog box appears. |
| onWillDisappear | Callback<void> | Triggered before the dialog box exit animation. |
| onDidDisappear | Callback<void> | Triggered after the dialog box disappears. |

#### Action Menu (showActionMenu)

The action menu is implemented by obtaining the **PromptAction** object using the **getPromptAction** API in **UIContext** and then calling the [showActionMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showactionmenu11) API through this object. It can be used in callbacks or in classes you define.

In **showActionMenu**, the maximum font scale factor for **title** is 2.

After an action menu is created and displayed, the index of the selected button in the **buttons** array will be returned asynchronously as the response result.

import { PromptAction } from '@kit.ArkUI';

@Entry
@Component
export struct ShowActionMenuExample {
  build() {
    // ...
      Column({ space: 12 }) {

        Column() {
          Button('ShowActionMenu')
            .margin(30)
            .onClick(() => {
              let uiContext = this.getUIContext();
              let promptAction: PromptAction = uiContext.getPromptAction();
              try {
                promptAction.showActionMenu({
                  title: 'showActionMenu Title Info',
                  buttons: \[
                    {
                      text: 'item1',
                      color: '#666666'
                    },
                    {
                      text: 'item2',
                      color: '#000000'
                    },
                  \]
                })
                  .then(data => {
                    console.info('showActionMenu success, click button: ' + data.index);
                  })
                  .catch((err: Error) => {
                    console.error('showActionMenu error: ' + err);
                  })
              } catch (error) {
              }
            })
        }.width('100%')
      }
      .width('100%')
      .height('100%')
      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/w9utK8KqSF2hcamLBjEW2A/en-us_image_0000002537924668.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B828C8D7BB2ACE3598A3DB6F9AD3687A6777655622A7896050671A4DD6A19E9)

#### Common Dialog Box (showDialog)

The common dialog box is implemented by obtaining the **PromptAction** object using the **getPromptAction** API in **UIContext** and then calling the [showDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showdialog) API through this object. It can be used in callbacks or in classes you define.

In **showDialog**, the maximum font scale factor for **title** is 2.

After a common dialog box is created and displayed, the index of the selected button in the **buttons** array will be returned asynchronously as the response result.

// xxx.ets
import { PromptAction } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
export struct ShowDialogExample {
  build() {
    // ...
      Column({ space: 12 }) {
        Column() {
          Button('ShowDialog')
            .margin(30)
            .onClick(() => {
              let uiContext = this.getUIContext();
              let promptAction: PromptAction = uiContext.getPromptAction();
              try {
                promptAction.showDialog({
                  title: 'showDialog Title Info',
                  message: 'Message Info',
                  buttons: \[
                    {
                      text: 'button1',
                      color: '#000000'
                    },
                    {
                      text: 'button2',
                      color: '#000000'
                    }
                  \]
                }, (err, data) => {
                  if (err) {
                    console.error('showDialog err: ' + err);
                    return;
                  }
                  console.info('showDialog success callback, click button: ' + data.index);
                });
              } catch (error) {
                let message = (error as BusinessError).message;
                let code = (error as BusinessError).code;
                console.error(\`showdialog args error code is ${code}, message is ${message}\`);
              }
            })
        }.width('100%')
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/URUcQZT7RLCYv08znYcSbw/en-us_image_0000002568684445.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=173BFD2FC97BD8477C1C9E02F428CE47FDAACF679ACB4ECD614DF729422D738B)

#### Picker Dialog Box (PickerDialog)

The picker dialog box is typically used to display specific information or options when a user performs certain actions, such as touching a button.

## Calendar Picker Dialog Box (CalendarPickerDialog)

The calendar picker dialog box provides a calendar view that includes year, month, and weekday information, implemented through the [CalendarPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-calendarpicker-dialog) API. You can call the **show** API to define and display the calendar picker dialog box.

The display of the calendar picker dialog box depends on the UI execution context and cannot be used in places where the [UI context is ambiguous](../../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md#ambiguous-ui-context). For specific constraints, see the [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) documentation.

You can also define custom button styles by configuring **acceptButtonStyle** and **cancelButtonStyle** of [CalendarDialogOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-calendarpicker-dialog#calendardialogoptions).

// xxx.ets

@Entry
@Component
export struct CalendarDialog {
  private selectedDate: Date = new Date('2024-04-23');

  build() {
    NavDestination() {
      Column({ space: 12 }) {

        Column() {
          Button('Show CalendarPicker Dialog')
            .margin(20)
            .onClick(() => {
              console.info('CalendarDialog.show');
              CalendarPickerDialog.show({
                selected: this.selectedDate,
                acceptButtonStyle: {
                  fontColor: '#2787d9',
                  fontSize: '16fp',
                  backgroundColor: '#f7f7f7',
                  borderRadius: 10
                },
                cancelButtonStyle: {
                  fontColor: Color.Red,
                  fontSize: '16fp',
                  backgroundColor: '#f7f7f7',
                  borderRadius: 10
                },
                onAccept: (date: Date) => {
                  // Display the last selected date when the dialog box is shown again.
                  this.selectedDate = date;
                }
              })
            })
        }.width('100%')

      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    // ...
    // Replace $r('app.string.CustomDialog\_calender') with the actual resource file. In this example, the value in the resource file is "Calendar Picker Dialog Box."
    .title($r('app.string.CustomDialog\_calender'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/pdelsZJnS26M5v2QUlomhA/en-us_image_0000002568764455.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7279D3E942AF0DF3BC0BB15BFF86760E54BD2F52A177859E9533C04F8146517A)

## Date Picker Dialog Box (DatePickerDialog)

The date picker dialog box allows users to select a date from the given range, presenting the date information clearly.

You use the [showDatePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showdatepickerdialog) API in **UIContext** to implement a date picker dialog box.

When **lunarSwitch** and **showTime** in [DatePickerDialogOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-datepicker-dialog#datepickerdialogoptions) are set to **true** for the dialog box, it displays a check box for toggling the lunar calendar and time. When the check box is selected, the lunar calendar is shown. When the confirm button is touched, the dialog box returns the currently selected date through **onDateAccept**. To display the last confirmed date when the dialog box is shown again, reassign the value to **selectTime** in the callback.

@Entry
@Component
export struct DatePickerDialogExample {
  @State selectTime: Date = new Date('2023-12-25T08:30:00');

  build() {
    NavDestination() {
      Column({ space: 12 }) {

        Column() {
          Button('showDatePickerDialog')
            .margin(30)
            .onClick(() => {
              this.getUIContext().showDatePickerDialog({
                start: new Date('2000-1-1'),
                end: new Date('2100-12-31'),
                selected: this.selectTime,
                lunarSwitch: true,
                showTime: true,
                onDateAccept: (value: Date) => {
                  this.selectTime = value;
                  console.info('DatePickerDialog:onAccept()' + JSON.stringify(value));
                },
              })
            })
        }.width('100%').margin({ top: 5 })

      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/02W3sxisRm2Ro8qiS7PlTg/en-us_image_0000002537764730.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DE9F6358001AF936E6E0A7082195B9A0DFFA670EB55363FAF42F686C7441C0CA)

In this example, **disappearTextStyle**, **textStyle**, **selectedTextStyle**, **acceptButtonStyle**, and **cancelButtonStyle** are configured to customize the text and button style.

@Entry
@Component
export struct DatePickerCustomDialogExample {
  @State selectTime: Date = new Date('2023-12-25T08:30:00');

  build() {
    NavDestination() {
      Column() {
        Button('showDatePickerDialog')
          .margin(30)
          .onClick(() => {
            this.getUIContext().showDatePickerDialog({
              start: new Date('2000-1-1'),
              end: new Date('2100-12-31'),
              selected: this.selectTime,
              textStyle: { color: '#2787d9', font: { size: '14fp', weight: FontWeight.Normal } },
              selectedTextStyle: { color: '#004aaf', font: { size: '18fp', weight: FontWeight.Regular } },
              acceptButtonStyle: {
                fontColor: '#2787d9',
                fontSize: '16fp',
                backgroundColor: '#f7f7f7',
                borderRadius: 10
              },
              cancelButtonStyle: {
                fontColor: Color.Red,
                fontSize: '16fp',
                backgroundColor: '#f7f7f7',
                borderRadius: 10
              }
            })
          })
      }.width('100%').margin({ top: 5 })
    }
    // ...
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/i5yFZKfcRR6aJ4bFPXuzhg/en-us_image_0000002537924670.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A828CB1C6F9F6E52D05747D29DA93141BCF7BC06B3DC89A1043A7BBAA301ED34)

## Time Picker Dialog Box (TimePickerDialog)

The time picker dialog box allows users to select a time from the 24-hour range, presenting the time information clearly.

You use the [showTimePickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtimepickerdialog) API in **UIContext** to implement a time picker dialog box.

In this example, [disappearTextStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-timepicker#disappeartextstyle10), [textStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-timepicker#textstyle10), [selectedTextStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-timepicker#selectedtextstyle10), [acceptButtonStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-timepicker-dialog#timepickerdialogoptions), and [cancelButtonStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-methods-timepicker-dialog#timepickerdialogoptions) are configured to customize the text and button style.

// xxx.ets

@Entry
@Component
export struct TimePickerDialogExample {
  @State selectTime: Date = new Date('2023-12-25T08:30:00');

  build() {
    NavDestination() {
      Column({ space: 12 }) {

        Column() {
          Button('showTimePickerDialog')
            .margin(30)
            .onClick(() => {
              this.getUIContext().showTimePickerDialog({
                selected: this.selectTime,
                textStyle: { color: '#2787d9', font: { size: '14fp', weight: FontWeight.Normal } },
                selectedTextStyle: { color: '#004aaf', font: { size: '18fp', weight: FontWeight.Regular } },
                acceptButtonStyle: {
                  fontColor: '#2787d9',
                  fontSize: '16fp',
                  backgroundColor: '#f7f7f7',
                  borderRadius: 10
                },
                cancelButtonStyle: {
                  fontColor: Color.Red,
                  fontSize: '16fp',
                  backgroundColor: '#f7f7f7',
                  borderRadius: 10
                }
              })
            })
        }.width('100%').margin({ top: 5 })
      }
      // ...
    }
    // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/Eje84r2URzGCXrMGZXjGsA/en-us_image_0000002568684447.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B30EFF26B8826F0DA77A4E4B127E6DFBE818C1E522BDAADBED5347691D72E2DB)

## Text Picker Dialog Box (TextPickerDialog)

The text picker dialog box allows users to select text from the given range, presenting the text information clearly.

You use the [showTextPickerDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showtextpickerdialog) API in **UIContext** to implement a date picker dialog box.

This example demonstrates how to implement a three-column text picker dialog box by setting the **range** parameter type to **TextCascadePickerRangeContent\[\]**. When the confirm button is touched, the dialog box returns the currently selected text and index value through the **onAccept** callback. To display the last confirmed text when the dialog box is shown again, reassign the value to **select** in the callback.

@Entry
@Component
export struct TextPickerCNDialogExample {
  private fruits: TextCascadePickerRangeContent\[\] = \[
    {
      text: 'Liaoning Province',
      children: \[{ text: 'Shenyang', children: \[{ text: 'Shenhe District' }, { text: 'Heping District' }, { text: 'Hunnan District' }\] },
        { text: 'Dalian', children: \[{ text: 'Zhongshan District' }, { text: 'Jinzhou District' }, { text: 'Changhai County' }\] }\]
    },
    {
      text: 'Jilin Province',
      children: \[{ text: 'Changchun', children: \[{ text: 'Nanguan District' }, { text: 'Kuancheng District' }, { text: 'Chaoyang District' }\] },
        { text: 'Siping', children: \[{ text: 'Tiexi District' }, { text: 'Tiedong District' }, { text: 'Lishu County' }\] }\]
    },
    {
      text: 'Heilongjiang Province',
      children: \[{ text: 'Harbin', children: \[{ text: 'Daoli District' }, { text: 'Daowai District' }, { text: 'Nangang District' }\] },
        { text: 'Qiqihar', children: \[{ text: 'Longsha District' }, { text: 'Jianhua District' }, { text: 'Tiefeng District' }\] }\]
    }
  \];
  private select: number = 0;

  build() {
    // ···
      Column() {
        Button('showTextPickerDialog')
        // ···
          .margin(30)
          .onClick(() => {
            this.getUIContext().showTextPickerDialog({
              range: this.fruits,
              selected: this.select,
              onAccept: (value: TextPickerResult) => {
                this.select = value.index as number
              }
            });
          })
      }.width('100%').margin({ top: 5 })
    // ···
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/RXEeDeUZTYWamGdVpPCsgg/en-us_image_0000002568764457.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F0B1D8F877BFF2583E8557BEC79798FCBCA344EA22BD79F9AA7C0B1AF519014B)

#### Action Sheet (ActionSheet)

The action sheet is ideal for presenting multiple action options, especially when the UI only needs to display a list of actions without additional content.

You use the [showActionSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showactionsheet) API in **UIContext** to implement an action sheet.

In **showActionSheet**, the maximum font scale factor for **title** is 2.

This example shows how to configure the style and animation effects of the action sheet by setting APIs like **width**, **height**, and **transition**.

@Entry
@Component
export struct showActionSheetExample {

  build() {
    NavDestination() {
      Column({ space: 12 }) {

        Column() {
          Button('showActionSheet')
            .margin(30)
            .onClick(() => {
              this.getUIContext().showActionSheet({
                title: 'ActionSheet title',
                message: 'message',
                autoCancel: false,
                width: 300,
                height: 300,
                cornerRadius: 20,
                borderWidth: 1,
                borderStyle: BorderStyle.Solid,
                borderColor: Color.Blue,
                backgroundColor: Color.White,
                transition: TransitionEffect.asymmetric(TransitionEffect.OPACITY
                  .animation({ duration: 3000, curve: Curve.Sharp })
                  .combine(TransitionEffect.scale({ x: 1.5, y: 1.5 })
                  .animation({ duration: 3000, curve: Curve.Sharp })),
                  TransitionEffect.OPACITY.animation({ duration: 100, curve: Curve.Smooth })
                    .combine(TransitionEffect.scale({ x: 0.5, y: 0.5 })
                    .animation({ duration: 100, curve: Curve.Smooth }))),
                confirm: {
                  value: 'Confirm button',
                  action: () => {
                    console.info('Get Alert Dialog handled');
                  }
                },
                alignment: DialogAlignment.Center,
                sheets: \[
                  {
                    title: 'apples',
                    action: () => {
                    }
                  },
                  {
                    title: 'bananas',
                    action: () => {
                    }
                  },
                  {
                    title: 'pears',
                    action: () => {
                      console.info('pears');
                    }
                  }
                \]
              })
            })
        }.width('100%').margin({ top: 5 })

      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.CustomDialog\_ActionSheet') with the actual resource file. In this example, the value in the resource file is "ActionSheet".
    .title($r('app.string.CustomDialog\_ActionSheet'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/t7Hj3ICRQXmS7bbDGP3foQ/en-us_image_0000002537764732.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6C81B00A7B9DCA4DC61CB1C94119CAEB671ACAA953901CDD15A7FFB64BDC09F3)

#### Alert Dialog Box (AlertDialog)

The alert dialog box is used when you need to ask a question or get permission from the user.

-   The alert dialog box interrupts the current task. Therefore, only use it to provide necessary information and useful operations.
-   Avoid using alert dialog boxes to provide information only; users do not like to be interrupted by information-rich but non-operable alerts.

You use the [showAlertDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#showalertdialog) API in **UIContext** to implement an alert dialog box.

In **showAlertDialog**, the maximum font scale factor for **title** and **subtitle** is 2.

This example shows how to configure the style and animation effects of an alert dialog with multiple buttons by setting APIs like **width**, **height**, and **transition**.

import { PromptAction } from '@kit.ArkUI';

@Entry
@Component
export struct showAlertDialogExample {
  build() {
    NavDestination() {
      Column({ space: 12 }) {

        Column() {
          Button('showAlertDialog')
            .margin(30)
            .onClick(() => {
              this.getUIContext().showAlertDialog(
                {
                  title: 'title',
                  message: 'text',
                  autoCancel: true,
                  alignment: DialogAlignment.Center,
                  offset: { dx: 0, dy: -20 },
                  gridCount: 3,
                  transition: TransitionEffect.asymmetric(TransitionEffect.OPACITY
                    .animation({ duration: 3000, curve: Curve.Sharp })
                    .combine(TransitionEffect.scale({ x: 1.5, y: 1.5 })
                    .animation({ duration: 3000, curve: Curve.Sharp })),
                    TransitionEffect.OPACITY.animation({ duration: 100, curve: Curve.Smooth })
                      .combine(TransitionEffect.scale({ x: 0.5, y: 0.5 })
                      .animation({ duration: 100, curve: Curve.Smooth }))),
                  buttons: \[{
                    value: 'cancel',
                    action: () => {
                      console.info('Callback when the first button is clicked');
                    }
                  },
                    {
                      enabled: true,
                      defaultFocus: true,
                      style: DialogButtonStyle.HIGHLIGHT,
                      value: 'ok',
                      action: () => {
                        console.info('Callback when the second button is clicked');
                      }
                    }\],
                }
              )
            })
        }.width('100%').margin({ top: 5 })

      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.CustomDialog\_AlertDialog') with the actual resource file. In this example, the value in the resource file is "AlertDialog."
    .title($r('app.string.CustomDialog\_AlertDialog'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/kPl7LigDRVmlcgmdNJ9kMw/en-us_image_0000002537924672.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C365FC74B11ACB41EDD200796519FF8083867129292A611D29F6F6578AA3E77C)
