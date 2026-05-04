# Developing a Scene-based Widget

This document outlines the development of scene-based widgets, covering UI designs for both inactive and active states, as well as related configuration files.

#### Available APIs

The following table lists the key APIs for a scene-based widget.

**Table 1** Main APIs

| API | Description |
| :-- | :-- |
| [onLiveFormCreate(liveFormInfo: LiveFormInfo, session: UIExtensionContentSession): void](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-liveformextensionability#onliveformcreate) | Called when a widget UI object is created. |
| [onLiveFormDestroy(liveFormInfo: LiveFormInfo): void](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-liveformextensionability#onliveformdestroy) | Called when a widget UI object is destroyed and related resources are cleared. |
| [LiveFormExtensionContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-application-liveformextensioncontext) | Context of LiveFormExtensionAbility, which is inherited from ExtensionContext. |
| [startAbilityByLiveForm(want: Want): Promise<void>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-application-liveformextensioncontext#startabilitybyliveform) | Called to start the widget provider (application) page. |
| [formProvider.requestOverflow(formId: string, overflowInfo: formInfo.OverflowInfo): Promise<void>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderrequestoverflow20) | Called by the widget provider to request interactive widget animations. |
| [formProvider.cancelOverflow(formId: string): Promise<void>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidercanceloverflow20) | Called by the widget provider to cancel interactive widget animations. |
| [formProvider.getFormRect(formId: string): Promise<formInfo.Rect>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidergetformrect20) | Called by the widget provider to query the widget position and dimensions. |

#### How to Develop

## Widget UI in Active State

1.  Create an interactive widget.
    
    Create an interactive widget through [LiveFormExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-liveformextensionability) and load the widget page.
    
    // entry/src/main/ets/myliveformextensionability/MyLiveFormExtensionAbility.ets
    import { formInfo, LiveFormInfo, LiveFormExtensionAbility } from '@kit.FormKit';
    import { UIExtensionContentSession } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const DOMAIN = 0x0000;
    
    export default class MyLiveFormExtensionAbility extends LiveFormExtensionAbility {
      onLiveFormCreate(liveFormInfo: LiveFormInfo, session: UIExtensionContentSession) {
        let storage: LocalStorage = new LocalStorage();
        storage.setOrCreate('context', this.context);
        storage.setOrCreate('session', session);
        let formId: string = liveFormInfo.formId;
        storage.setOrCreate('formId', formId);
    
        // Obtain the rounded corner information of the widget.
        let borderRadius: number = liveFormInfo.borderRadius;
        storage.setOrCreate('borderRadius', borderRadius);
    
        // The liveFormInfo.rect field indicates the position and dimensions of the widget relative to the active UI.
        let formRect: formInfo.Rect = liveFormInfo.rect;
        storage.setOrCreate('formRect', formRect);
        hilog.info(DOMAIN, 'testTag', \`MyLiveFormExtensionAbility onSessionCreate formId: ${formId}\` +
          \`, borderRadius: ${borderRadius}, formRectInfo: ${JSON.stringify(formRect)}\`);
    
        // Load the interactive page.
        session.loadContent('myliveformextensionability/pages/MyLiveFormPage', storage);
      }
    
      onLiveFormDestroy(liveFormInfo: LiveFormInfo) {
        hilog.info(DOMAIN, 'testTag', \`MyLiveFormExtensionAbility onDestroy\`);
      }
    };
    
2.  Implement an interactive widget page.
    
    // entry/src/main/ets/myliveformextensionability/pages/MyLiveFormPage.ets
    import { formInfo, formProvider } from '@kit.FormKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { common } from '@kit.AbilityKit';
    // For details about how to implement constants, see "Implement the tool functions of the interactive widget animation."
    import { Constants } from '../../common/Constants';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const ANIMATION\_RECT\_SIZE: number = 100;
    const END\_SCALE: number = 1.5;
    const END\_TRANSLATE: number = -300;
    const DOMAIN = 0x0000;
    
    @Entry
    @Component
    struct MyLiveFormPage {
      @State columnScale: number = 1.0;
      @State columnTranslate: number = 0.0;
      private uiContext: UIContext | undefined = undefined;
      private storageForMyLiveFormPage: LocalStorage | undefined = undefined;
      private formId: string | undefined = undefined;
      private formRect: formInfo.Rect | undefined = undefined;
      private formBorderRadius: number | undefined = undefined;
      private liveFormContext: common.LiveFormExtensionContext | undefined = undefined;
    
      aboutToAppear(): void {
        this.uiContext = this.getUIContext();
        if (!this.uiContext) {
          hilog.error(DOMAIN, 'testTag', 'no uiContext');
          return;
        }
        this.initParams();
      }
    
      private initParams(): void {
        this.storageForMyLiveFormPage = this.uiContext?.getSharedLocalStorage();
        this.formId = this.storageForMyLiveFormPage?.get<string>('formId');
        this.formRect = this.storageForMyLiveFormPage?.get<formInfo.Rect>('formRect');
        this.formBorderRadius = this.storageForMyLiveFormPage?.get<number>('borderRadius');
        this.liveFormContext = this.storageForMyLiveFormPage?.get<common.LiveFormExtensionContext>('context');
      }
    
      // Execute the animation.
      private runAnimation(): void {
        this.uiContext?.animateTo({
          duration: Constants.OVERFLOW\_DURATION,
          curve: Curve.Ease
        }, () => {
          this.columnScale = END\_SCALE;
          this.columnTranslate = END\_TRANSLATE;
        });
      }
    
      private startAbilityByLiveForm(): void {
        try {
          // Replace the Want information with the actual one.
          this.liveFormContext?.startAbilityByLiveForm({
            bundleName: 'com.samples.formlivedemo',
            abilityName: 'EntryAbility',
          })
            .then(() => {
              hilog.info(DOMAIN, 'testTag', 'startAbilityByLiveForm succeed');
            })
            .catch((err: BusinessError) => {
              hilog.error(DOMAIN, 'testTag',
                \`startAbilityByLiveForm failed, code is ${err?.code}, message is ${err?.message}\`);
            });
        } catch (e) {
          hilog.error(DOMAIN, 'testTag', \`startAbilityByLiveForm failed, code is ${e?.code}, message is ${e?.message}\`);
        }
      }
    
      build() {
        Stack({ alignContent: Alignment.TopStart }) {
          // The background component has the same size as a common widget.
          Column()
            .width(this.formRect ? this.formRect.width : 0)
            .height(this.formRect ? this.formRect.height : 0)
            .offset({
              x: this.formRect ? this.formRect.left : 0,
              y: this.formRect ? this.formRect.top : 0,
            })
            .borderRadius(this.formBorderRadius ? this.formBorderRadius : 0)
            .backgroundColor('#2875F5')
          Stack() {
            this.buildContent();
          }
          .width('100%')
          .height('100%')
        }
        .width('100%')
        .height('100%')
        .onClick(() => {
          hilog.info(DOMAIN, 'testTag', 'MyLiveFormPage click to start ability');
          if (!this.liveFormContext) {
            hilog.info(DOMAIN, 'testTag', 'MyLiveFormPage liveFormContext is empty');
            return;
          }
          this.startAbilityByLiveForm();
        })
      }
    
      @Builder
      buildContent() {
        Stack()
          .width(ANIMATION\_RECT\_SIZE)
          .height(ANIMATION\_RECT\_SIZE)
          .backgroundColor(Color.White)
          .scale({
            x: this.columnScale,
            y: this.columnScale,
          })
          .translate({
            y: this.columnTranslate
          })
          .onAppear(() => {
            // Execute the animation when the page is displayed.
            this.runAnimation();
          })
        // Define $r('app.string.button\_cancel') in the corresponding resource file string.json.
        Button($r('app.string.button\_cancel'))
          .backgroundColor(Color.Grey)
          .onClick(() => {
            if (!this.formId) {
              hilog.info(DOMAIN, 'testTag', 'MyLiveFormPage formId is empty, cancel overflow failed');
              return;
            }
            hilog.info(DOMAIN, 'testTag', 'MyLiveFormPage cancel overflow animation');
            formProvider.cancelOverflow(this.formId);
          })
      }
    }
    
3.  Configure LiveFormExtensionAbility for interactive widgets.
    
    Configure LiveFormExtensionAbility in [extensionAbilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#extensionabilities) of the **module.json5** file.
    
    // entry/src/main/module.json5
    // ···
        "extensionAbilities": \[
        // ···
          {
            "name": "MyLiveFormExtensionAbility",
            "srcEntry": "./ets/myliveformextensionability/MyLiveFormExtensionAbility.ets",
            "description": "MyLiveFormExtensionAbility",
            "type": "liveForm"
          }
        \],
        // ···
    
    Declare the interactive widget page in the **main\_pages.json** file.
    
    // entry/src/main/resources/base/profile/main\_pages.json
    {
      "src": \[
        "pages/Index",
        "myliveformextensionability/pages/MyLiveFormPage"
      \]
    }
    

## Widget UI in Inactive State

1.  Implement a widget page in the inactive state.
    
    The page development process of a widget in the inactive state is the same as that of a common widget and is completed in **widgetCard.ets**, which is automatically generated when a widget is created. For details about the widget creation process, see [Creating an ArkTS Widget](../../../creating-an-arkts-widget/document.md). On the inactive widget page, request the widget animation when the widget is tapped.
    
    // entry/src/main/ets/widget/pages/WidgetCard.ets
    @Entry
    @Component
    struct WidgetCard {
      build() {
        Row() {
          Column() {
            // Define $r('app.string.liveform\_click1') in the corresponding resource file string.json.
            Text($r('app.string.liveform\_click1'))
              // Replace $r('app.float.font\_size') with the actual resource or value.
              .fontSize($r('app.float.font\_size'))
              .fontWeight(FontWeight.Medium)
              // Replace $r('sys.color.font\_primary') with the actual resource or value.
              .fontColor($r('sys.color.font\_primary'))
          }
          .width('100%')
        }
        .height('100%')
        .onClick(() => {
          // When a widget is tapped, send a message to EntryFormAbility and call formProvider.requestOverflow in the onFormEvent callback to request the widget animation.
          postCardAction(this, {
            action: 'message',
            abilityName: 'EntryFormAbility',
            params: {
              message: 'requestOverflow'
            }
          });
        })
      }
    }
    
2.  Configure the **form\_config.json** file.
    
    Add the **sceneAnimationParams** configuration item to the **form\_config.json** file.
    
    // entry/src/main/resources/base/profile/form\_config.json
    {
      "forms": \[
        {
          "name": "widget",
          "displayName": "$string:widget\_display\_name",
          "description": "$string:widget\_desc",
          "src": "./ets/widget/pages/WidgetCard.ets",
          "uiSyntax": "arkts",
          "window": {
            "designWidth": 720,
            "autoDesignWidth": true
          },
          "colorMode": "auto",
          "isDefault": true,
          "updateEnabled": true,
          "scheduledUpdateTime": "10:30",
          "updateDuration": 1,
          "defaultDimension": "2\*2",
          "supportDimensions": \[
            "2\*2"
          \],
          "formConfigAbility": "ability://EntryAbility",
          "dataProxyEnabled": false,
          "isDynamic": true,
          "transparencyEnabled": false,
          "metadata": \[\],
          "sceneAnimationParams": {
            "abilityName": "MyLiveFormExtensionAbility"
          }
        }
      \]
    }
    

## Interactive Widget Animation

1.  Trigger interactive widget animations.
    
    Call the [formProvider.requestOverflow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderrequestoverflow20) API, and specify the animation request range, animation duration, and whether to use the default switching animation provided by the system. For details, see [formInfo.OverflowInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-forminfo#overflowinfo20). You can call the [formProvider.getFormRect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidergetformrect20) API to obtain the dimensions and position of the interactive widget in the window. The widget provider calculates the animation request range (in vp) based on these dimensions. For details about the calculation rules, see the [constraints on widget parameter request](../overview-of-scene-based-widgets/document.md#parameter-request).
    
    // entry/src/main/ets/entryformability/EntryFormAbility.ets
    import { FormExtensionAbility, formInfo, formProvider } from '@kit.FormKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    // For details about how to implement constants, see "Implement the tool functions of the interactive widget animation."
    import { Constants } from '../common/Constants';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = 'EntryFormAbility';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    export default class EntryFormAbility extends FormExtensionAbility {
      async onFormEvent(formId: string, message: string) {
        let shortMessage: string = JSON.parse(message)\['message'\];
    
        // Trigger the interactive widget animation when the received message is requestOverflow.
        if (shortMessage === 'requestOverflow') {
          let formRect: formInfo.Rect = await formProvider.getFormRect(formId);
          this.requestOverflow(formId, formRect.width, formRect.height);
          return;
        }
      }
    
      private requestOverflow(formId: string, formWidth: number, formHeight: number): void {
        if (formWidth <= 0 || formHeight <= 0) {
          hilog.info(DOMAIN\_NUMBER, TAG, 'requestOverflow failed, form size is not correct.');
          return;
        }
    
        // Calculate the animation rendering area of the widget based on the dimension.
        let left: number = -Constants.OVERFLOW\_LEFT\_RATIO \* formWidth;
        let top: number = -Constants.OVERFLOW\_TOP\_RATIO \* formHeight;
        let width: number = Constants.OVERFLOW\_WIDTH\_RATIO \* formWidth;
        let height: number = Constants.OVERFLOW\_HEIGHT\_RATIO \* formHeight;
        let duration: number = Constants.OVERFLOW\_DURATION;
    
        // Request an interactive widget animation.
        try {
          formProvider.requestOverflow(formId, {
            // Animation request range
            area: { left: left, top: top, width: width, height: height },
            // Animation duration
            duration: duration,
            // Specify whether to use the default switching animation provided by the system.
            useDefaultAnimation: true,
          }).then(() => {
            hilog.info(DOMAIN\_NUMBER, TAG, 'requestOverflow requestOverflow succeed');
          }).catch((error: BusinessError) => {
            hilog.info(DOMAIN\_NUMBER, TAG, \`requestOverflow requestOverflow catch error\` + \`,
              code: ${error.code}, message: ${error.message}\`);
          })
        } catch (e) {
          hilog.info(DOMAIN\_NUMBER, TAG, \`requestOverflow call requestOverflow catch error\` + \`,
            code: ${e.code}, message: ${e.message}\`);
        }
      }
    }
    
2.  Implement the tool functions of the interactive widget animation.
    
    // entry/src/main/ets/common/Constants.ets
    // Develop animation-related constants.
    export class Constants {
      // The interactive widget animation is out of range. Left offset percentage = Offset value/Widget width
      public static readonly OVERFLOW\_LEFT\_RATIO: number = 0.1;
      // The interactive widget animation is out of range. Top offset percentage = Offset value/Widget height
      public static readonly OVERFLOW\_TOP\_RATIO: number = 0.15;
      // The interactive widget animation is out of range. The width is enlarged by percentage.
      public static readonly OVERFLOW\_WIDTH\_RATIO: number = 1.2;
      // The interactive widget animation is out of range. The height is enlarged by percentage.
      public static readonly OVERFLOW\_HEIGHT\_RATIO: number = 1.3;
      // The interactive widget animation is out of range. Specify the animation duration.
      public static readonly OVERFLOW\_DURATION: number = 3500;
    }
    
3.  Configure the resource file **string.json**.
    
    {
        "string": \[
          // ...
          {
            "name": "liveform\_click1",
            "value": "Trigger an interactive widget animation."
          },
          {
            "name": "button\_cancel",
            "value": "Cancel the animation forcibly."
          }
        \]
    }
    

#### Effect

The following is a demo developed based on the code examples in this document. When the demo is executed, the [formProvider.cancelOverflow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidercanceloverflow20) API is called to interrupt the current overflow animation and the widget is switched to the inactive state.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/ZXwkyjWGR3qTmpIk7be_vA/en-us_image_0000002568764793.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=238C8E60A924B361B6CAC2E898B05C98F08059B9E80AC4029C30FC7A2C70C174)
