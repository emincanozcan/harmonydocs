# Checking Whether an App Is Started by System Share

Starting from version 5.1.0(18), an app can check whether it is started by System Share.

When a target app integrated with System Share is started, the app needs to determine whether it is started by System Share to process the sharing service accordingly.

-   When the shared content is processed using the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability), you can check whether the value of the [LaunchParam.launchReasonMessage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilityconstant#launchparam) parameter is **ReasonMessage\_SystemShare** in [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) or [onNewWant](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant).
-   When the shared content is processed using the [UIExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiextensionability), you can check whether the value of the [LaunchParam.launchReasonMessage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilityconstant#launchparam) parameter is **ReasonMessage\_SystemShare** in [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate).

#### Sample Code

-   Process the shared content using the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability).
    
    import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
    import { window } from '@kit.ArkUI';
    
    export default class ShareUIAbility extends UIAbility {
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        if (launchParam.launchReasonMessage === 'ReasonMessage\_SystemShare') {
          // Identify that the app is started by System Share.
          console.info('Startup reason: System Share');
        }
      }
    
      onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        if (launchParam.launchReasonMessage === 'ReasonMessage\_SystemShare') {
          // Identify that the app is started by System Share.
          console.info('Startup reason: System Share');
        }
      }
    
      onWindowStageCreate(windowStage: window.WindowStage): void {
        windowStage.loadContent('pages/ShareUIPage'); // This is only an example. Replace it with the actual path.
      }
    }
    
-   Process the shared content using the [UIExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiextensionability).
    
    import { AbilityConstant, ShareExtensionAbility, UIExtensionContentSession, Want } from '@kit.AbilityKit';
    
    export default class ShareExtAbility extends ShareExtensionAbility {
      onCreate(launchParam: AbilityConstant.LaunchParam): void {
        if (launchParam.launchReasonMessage === 'ReasonMessage\_SystemShare') {
          // Identify that the app is started by System Share.
          console.info('Startup reason: System Share');
        }
      }
    
      onSessionCreate(want: Want, session: UIExtensionContentSession) {
        session.loadContent('pages/ShareExtDialog'); // This is only an example. Replace it with the actual path.
      }
    }
