# Launching UIAbility to the Background (call Event)

There may be cases you want to provide in a widget access to features available in your application running in the foreground, for example, the play, pause, and stop buttons in a music application widget. This is where the **call** capability of the [postCardAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-postcardaction#postcardaction-1) API comes in handy. This capability, when used in a widget, can start the specified UIAbility of the widget provider in the background. It also allows the widget to call the specified method of the application and transfer data so that the application, while in the background, can behave accordingly in response to touching of the buttons on the widget.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/kvDqPWCgQOyZ6cVOyF692Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B2921E57274412B09DABCD3120A4DAF41DCAB3851BFD370FEACAE6E7DD3C09D0)

This topic describes development for dynamic widgets. For static widgets, see [FormLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-formlink).

#### How to Develop

1.  Create a dynamic widget.
    
    Create a dynamic widget named WidgetEventCall.
    
2.  Implement page layout.
    
    In this example, two buttons (A and B) are laid out on the widget page. When one button is touched, the **postCardAction** API is called to send a call event to the target UIAbility, with the method to be called defined in the event. Button A and button B correspond to the funA and funB methods, respectively. The funA method carries the **formID** parameter, and the funB method carries the **formID** and **num** parameters. Pass parameters as required during development. In **postCardAction**, the **method** parameter is mandatory and identifies the name of the method to be invoked, which should match the method listened for by the UIAbility in step 3. Other parameters are optional.
    
    //src/main/ets/widgeteventcall/pages/WidgetEventCallCard.ets
    @Entry(storageEventCall)
    @Component
    struct WidgetEventCallCard {
      @LocalStorageProp('formId') formId: string = '12400633174999288';
      // Replace $r('app.string.ButtonA\_label') and $r('app.string.ButtonB\_label') with the resource files you use.
      private funA: Resource = $r('app.string.ButtonA\_label');
      private funB: Resource = $r('app.string.ButtonB\_label');
    
      build() {
        RelativeContainer() {
          Button(this.funA)
            .id('funA\_\_')
            .fontSize(14)
            .fontWeight(FontWeight.Bold)
            .alignRules({
              center: { anchor: '\_\_container\_\_', align: VerticalAlign.Center },
              middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
            })
            .onClick(() => {
              postCardAction(this, {
                action: 'call',
                // Only the UIAbility of the current application is allowed. The ability name must be the same as that defined in module.json5.
                abilityName: 'WidgetEventCallEntryAbility',
                params: {
                  formId: this.formId,
                  // Name of the method to be called.
                  method: 'funA'
                }
              });
            })
    
          Button(this.funB)
            .id('funB\_\_')
            .fontSize(14)
            .fontWeight(FontWeight.Bold)
            .margin({ top: 10 })
            .alignRules({
              top: { anchor: 'funA\_\_', align: VerticalAlign.Bottom },
              middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
            })
            .onClick(() => {
              postCardAction(this, {
                action: 'call',
                abilityName: 'WidgetEventCallEntryAbility',
                params: {
                  formId: this.formId,
                  // Name of the method to be called.
                  method: 'funB',
                  num: 1
                }
              });
            })
        }
        .height('100%')
        .width('100%')
      }
    }
    
3.  Create a UIAbility.
    
    Listen for the call event in the UIAbility, call the corresponding method based on the **method** parameter, and obtain the parameter by using [rpc.Parcelable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#parcelable9). The method in the UIAbility must be the same as that in step 2.
    
    //src/main/ets/WidgetEventCallEntryAbility/WidgetEventCallEntryAbility.ets
    import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { rpc } from '@kit.IPCKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = 'WidgetEventCallEntryAbility';
    const DOMAIN\_NUMBER: number = 0xFF00;
    const CONST\_NUMBER\_1: number = 1;
    const CONST\_NUMBER\_2: number = 2;
    
    // Implementation of the IPC return type, which is used for data serialization and deserialization.
    class MyParcelable implements rpc.Parcelable {
      private num: number;
      private str: string;
    
      constructor(num: number, str: string) {
        this.num = num;
        this.str = str;
      }
    
      marshalling(messageSequence: rpc.MessageSequence): boolean {
        messageSequence.writeInt(this.num);
        messageSequence.writeString(this.str);
        return true;
      }
    
      unmarshalling(messageSequence: rpc.MessageSequence): boolean {
        this.num = messageSequence.readInt();
        this.str = messageSequence.readString();
        return true;
      }
    }
    
    export default class WidgetEventCallEntryAbility extends UIAbility {
      // If the UIAbility is started, the onCreate lifecycle callback is triggered after the call event is received.
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        try {
          // Listen for the method required by the call event and call the method.
          this.callee.on('funA', (data: rpc.MessageSequence) => {
            // Obtain all parameters passed in the call event.
            hilog.info(DOMAIN\_NUMBER, TAG, \`FunACall param:  ${JSON.stringify(data.readString())}\`);
            return new MyParcelable(CONST\_NUMBER\_1, 'aaa');
          });
          this.callee.on('funB', (data: rpc.MessageSequence) => {
            // Obtain all parameters passed in the call event.
            hilog.info(DOMAIN\_NUMBER, TAG, \`FunBCall param:  ${JSON.stringify(data.readString())}\`);
            return new MyParcelable(CONST\_NUMBER\_2, 'bbb');
          });
        } catch (err) {
          hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to register callee on. Cause: ${JSON.stringify(err as BusinessError)}\`);
        }
      }
    
      // Deregister the listener when the process exits.
      onDestroy(): void | Promise<void> {
        try {
          this.callee.off('funA');
          this.callee.off('funB');
        } catch (err) {
          hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to register callee off. Cause: ${JSON.stringify(err as BusinessError)}\`);
        }
      }
    }
    
4.  Configure the background running permission.
    
    To receive the call event, the widget provider must add the background running permission ([ohos.permission.KEEP\_BACKGROUND\_RUNNING](../../../../../../system/security/application-access-control/application-permission-management/application-permissions/open-system-grant-permissions/document.md#ohospermissionkeep_background_running)) to the **module.json5** file.
    
    //src/main/module.json5
    "requestPermissions": \[
      {
        "name": "ohos.permission.KEEP\_BACKGROUND\_RUNNING",
      },
    // ···
      // \[EndExclude jscard\_extension\_ability\]
    \]
    
5.  Configure the UIAbility.
    
    Add the WidgetEventCallEntryAbility configuration information to the abilities array in the **module.json5** file.
    
    //src/main/module.json5
    "abilities": \[
    // ···
      {
        "name": "WidgetEventCallEntryAbility",
        "srcEntry": "./ets/widgeteventcallentryability/WidgetEventCallEntryAbility.ets",
        "description": "$string:WidgetEventCallEntryAbility\_desc",
        "icon": "$media:icon",
        "label": "$string:WidgetEventCallEntryAbility\_label",
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start\_window\_background"
      }
    \],
