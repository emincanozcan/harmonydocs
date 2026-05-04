# UIAbility Launch Type

The launch type of the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) component refers to the state of the UIAbility instance at startup. Three launch types are available:

-   [Singleton](#singleton)
    
-   [Multiton](#multiton)
    
-   [Specified](#specified)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/egjmAatPQ_-trrCaXMvKdg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FA1AA5E3DB38C21D17D4815AC792ADC010C56232735599D05E5DDB5FF6FADFB8)

standard is the former name of multiton and provides the same effect as the multiton mode.

#### Singleton

singleton is the default launch type.

Each time [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) is called, if a [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance of this type already exists in the application process, the instance is reused. In other words, UIAbility of this type can have only one instance in the system, meaning that only one mission is displayed in the recent task list.

**Figure 1** Demonstration effect in singleton mode

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/zH7yJvBrTuuubda3lLbNbw/en-us_image_0000002568764071.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A54394B7B42FAD866011FB3514B59B3007D946AB72A7F7A9F1931A22BD3215B8)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/2rMVyJkLQ-eaaHX8Rj7eMA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=476FE619CC5FB9EFC8C3F5F85BA848E19E845F986915428E68646D47FE71B83B)

If [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) is called to start an existing UIAbility instance in singleton mode, that instance is started, and no new UIAbility instance is created. In this case, the [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) callback is invoked, but the [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) and [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) callbacks are not. If **startAbility()** is called to start an instance that is being started, error code 16000082 will be returned.

To use the singleton mode, set **launchType** in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) to **singleton**.

{
  "module": {
    // ···
    "abilities": \[
    // ···
      {
        "launchType": "singleton",
        // ···
      }
    // ···
    \]
  }
}

#### Multiton

In multiton mode, each time [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) is called, a new [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is created in the application process. Multiple missions are displayed for UIAbility of this type in the recent task list.

**Figure 2** Demonstration effect in multiton mode

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/KOnTMGm2TLG-NDW1hyBp_A/en-us_image_0000002537764346.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=749B065C10E8A7640B6513D6DA35420E348B1ED05F9888DE09025609A7090B4E)

To use the multiton mode, set **launchType** in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) to **multiton**.

{
  "module": {
    // ···
    "abilities": \[
    // ···
      {
        "launchType": "multiton",
        // ···
      }
    // ···
    \]
  }
}

#### Specified

The specified mode is used in some special scenarios. For example, in a document application, you may want a document instance to be created each time you create a document, and you may also want to use the same document instance when you open an existing document.

**Figure 3** Principle in specified mode

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/ABsVBevWSoCj2DOnOztZHA/en-us_image_0000002537924286.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0176EA9CFDCD0112DD7FD52841A925D74EF5679CC5C09536D327DE405B6D8A26)

This section assumes that an application has two [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instances: EntryAbility and SpecifiedAbility, and EntryAbility will start SpecifiedAbility in specified mode. The basic principle is as follows:

1.  EntryAbility calls [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) and sets a unique key in the **parameters** field of [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) to identify SpecifiedAbility.
2.  Before starting SpecifiedAbility, the system invokes the [onAcceptWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage#onacceptwant) lifecycle callback of the corresponding [AbilityStage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage) to obtain the key that identifies the target UIAbility.
3.  The system matches the UIAbility based on the key obtained.
    -   If a UIAbility instance is matched, that UIAbility instance is started, and its [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) lifecycle callback is invoked.
    -   If no UIAbility instance is matched, a new UIAbility instance is created, and its [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) and [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) lifecycle callbacks are invoked.

**Figure 4** Demonstration effect in specified mode

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ZXstBXYaSJWxO18R6H63Pw/en-us_image_0000002568684063.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=697EAF7DBA056F710F6F73579ECF180802C1AB102063A06A4575DFFD4982FFED)

1.  In SpecifiedAbility, set **launchType** in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) to **specified**.
    
    {
      "module": {
        // ···
        "abilities": \[
          {
            "launchType": "specified",
            // ···
          }
        // ···
        \]
      }
    }
    
2.  In EntryAbility, pass the custom parameter **instanceKey** as the unique identifier into the [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) parameter in [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) to specify the target UIAbility instance. In the example, **instanceKey** is set to **'KEY'**.
    
    // Configure a unique key for each UIAbility instance.
    // For example, in the document usage scenario, use the document path as the key.
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[SpecifiedPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    function getInstance(): string {
      return 'KEY';
    }
    
    @Entry
    @Component
    struct SpecifiedPage {
      private KEY\_NEW = 'KEY';
    
      build() {
        Row() {
          Column() {
            // ···
            // The value of app.string.new\_doc in the resource file is 'Create document'.
            Button($r('app.string.new\_doc'))
            // ···
              .onClick(() => {
                let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
                // context is the UIAbilityContext of the initiator UIAbility.
                let want: Want = {
                  deviceId: '', // An empty deviceId indicates the local device.
                  bundleName: 'com.samples.uiabilitylaunchtype',
                  abilityName: 'SpecifiedFirstAbility',
                  moduleName: 'entry', // moduleName is optional.
                  parameters: {
                    // Custom information.
                    instanceKey: this.KEY\_NEW
                  }
                };
                context.startAbility(want).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in starting SpecifiedAbility.');
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to start SpecifiedAbility. Code is ${err.code}, message is ${err.message}\`);
                });
                this.KEY\_NEW = this.KEY\_NEW + 'a';
              })
    
            // The value of app.string.open\_old\_doc in the resource file is 'Open saved document'.
            Button($r('app.string.open\_old\_doc'))
            // ···
              .onClick(() => {
                let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
                // context is the UIAbilityContext of the initiator UIAbility.
                let want: Want = {
                  deviceId: '', // An empty deviceId indicates the local device.
                  bundleName: 'com.samples.uiabilitylaunchtype',
                  abilityName: 'SpecifiedSecondAbility',
                  moduleName: 'entry', // moduleName is optional.
                  parameters: {
                    // Custom information.
                    instanceKey: getInstance()
                  }
                };
                context.startAbility(want).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in starting SpecifiedAbility.');
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to start SpecifiedAbility. Code is ${err.code}, message is ${err.message}\`);
                });
                this.KEY\_NEW = this.KEY\_NEW + 'a';
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
3.  Set the UIAbility identifier based on the [onAcceptWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage#onacceptwant) lifecycle callback of the AbilityStage corresponding to SpecifiedAbility. In the example, the identifier is set to **SpecifiedAbilityInstance\_KEY**.
    
    import { AbilityStage, Want } from '@kit.AbilityKit';
    
    export default class MyAbilityStage extends AbilityStage {
      onAcceptWant(want: Want): string {
        // In the AbilityStage instance of the callee, a key string corresponding to a UIAbility instance is returned for UIAbility whose launch type is specified.
        // In this example, SpecifiedAbility of module1 is returned.
        if (want.abilityName === 'SpecifiedFirstAbility' || want.abilityName === 'SpecifiedSecondAbility') {
          // The returned KEY string is a custom string.
          if (want.parameters) {
            return \`SpecifiedAbilityInstance\_${want.parameters.instanceKey}\`;
          }
        }
        return 'MyAbilityStage';
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/zElPbbZUS2yp6l1aYYzjOA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AFDAB86982FDB3C6F21A74CCD619E69DA38CD4787ECA4BEE36D31B16A4F1C78D)
    
    -   If [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) is called to start an existing UIAbility instance in specified mode, and the [onAcceptWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage#onacceptwant) callback of [AbilityStage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage) matches that UIAbility instance, that instance is started, and no new UIAbility instance is created. In this case, the **onNewWant()** callback is invoked, but the **onCreate()** and **onWindowStageCreate()** callbacks are not.
    -   AbilityStage is not automatically generated by default in the project of DevEco Studio. For details about how to create an AbilityStage file, see [AbilityStage Component Container](../../abilitystage-component-manager/document.md#how-to-develop).
    

For example, in the document application, different keys are bound to different document instances. Each time a document is created, a new key (for example, file path) is passed in, and a new [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is created when the UIAbility is started in [AbilityStage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage). However, when an existing document is opened, the same UIAbility instance is started again in AbilityStage.

The following steps are used as an example.

1.  Open file A. A UIAbility instance, UIAbility instance 1, is started.
2.  Close the process of file A in the recent task list. UIAbility instance 1 is destroyed. Return to the home screen and open file A again. A new UIAbility instance, UIAbility instance 2, is started.
3.  Return to the home screen and open file B. A new UIAbility instance, UIAbility instance 3, is started.
4.  Return to the home screen and open file A again. UIAbility instance 2 is started. This is because the system automatically matches the key with the UIAbility instance and starts the UIAbility instance that has a matching key. In this example, UIAbility instance 2 has the same key as file A. Therefore, the system pulls back UIAbility instance 2 and focuses it without creating a new instance.
