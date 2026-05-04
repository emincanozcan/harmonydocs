# Adding Widgets to the Home Screen

Since API version 18, Form Kit provides the capability of adding ArkTS widgets to the home screen in an application, allowing users to conveniently view information or quickly access the application.

#### How to Develop

The following demonstrates how to add a widget to the home screen by tapping the **Add to home screen** button within the application. Users can navigate to the Widget Manager page, tap the button, and the widget will be added to the home screen automatically.

1.  [Create a widget](../../../creating-an-arkts-widget/document.md).
    
2.  Add a button for opening the Widget Manager page in the application using the [openFormManager](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovideropenformmanager18) method.
    
    // entry/src/main/ets/pages/Index.ets
    import { formProvider } from '@kit.FormKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { Want } from '@kit.AbilityKit';
    import { promptAction } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const DOMAIN = 0x0000;
    
    @Entry
    @Component
    struct Index {
      build() {
        Row() {
          Column() {
            // Add a button for opening the Widget Manager page.
            Button($r('app.string.open\_form\_manager\_button'))
              .onClick(() => {
                const want: Want = {
                  bundleName: "com.samples.formmanagerdemo",
                  abilityName: 'EntryFormAbility',
                  parameters: {
                    'ohos.extra.param.key.form\_dimension': 2,
                    'ohos.extra.param.key.form\_name': 'widget',
                    'ohos.extra.param.key.module\_name': 'entry'
                  },
                };
                try {
                  // Add a button and call the openFormManager method to start the widget management page.
                  formProvider.openFormManager(want);
                } catch (error) {
                  promptAction.openToast({ message: (error as BusinessError).message });
                  hilog.info(DOMAIN, 'testTag', 'catch error ', 'code:', (error as BusinessError).code, 'message:',
                    (error as BusinessError).message);
                }
              })
              .margin({ top: 10, bottom: 10 })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
    The resource file is as follows:
    
    // entry/src/main/resources/base/element/string.json
    {
      "string": \[
        {
          "name": "open\_form\_manager\_button",
          "value": "Add the widget to the home screen"
        }
      \]
    }
    
3.  Users can navigate to the Widget Manager page, tap the **Add to home screen** button, and the widget will be added to the home screen automatically. The following figure shows the effect.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/2Bb8o52PSBKTgSe11A88SQ/en-us_image_0000002537925002.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9E35F2D3286D35F4EC909EBFB9BF9643A03847AC9C6113CFBC7A581FE6FE3C9F)
