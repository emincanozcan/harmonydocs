# UIAbility Lifecycle

#### Overview

Whenever a user launches, pauses, resumes, or exits an application, the system fires a set of lifecycle callbacks. For a UIAbility—the component that provides UI—the key callbacks are [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate), [onForeground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onforeground), [onBackground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onbackground) and [onDestroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#ondestroy). The UIAbility lifecycle is closely linked to the [WindowStage](../../../../../arkui/window-manager/application-window-development-stage-model/document.md) lifecycle.

The following figure illustrates the UIAbility lifecycle.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/zc5OqVk4QXyqnm_EJdovNQ/en-us_image_0000002537924284.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=429170A23D3991C1D1052373B6A49FBF1B2E172875D945816FF19AA30771DAB6)

The following describes the UIAbility launch scenarios and lifecycle callback processes.

-   The UIAbility is launched to the foreground. The corresponding process flow is shown in the diagram above.
    
    1.  When a user launches a UIAbility, the system sequentially triggers the **onCreate()**, **onWindowStageCreate()**, and **onForeground()** lifecycle callbacks.
        
    2.  When the user switches to another application (moving the current UIAbility to the background), the system triggers the **onBackground()** lifecycle callback.
        
    3.  When the user brings the UIAbility back to the foreground, the system sequentially triggers the **onNewWant()** and **onForeground()** lifecycle callbacks.
        
-   The UIAbility is launched to the background. The corresponding process flow is shown in the diagram below.
    
    1.  When a user starts a UIAbility in the background by calling [UIAbilityContext.startAbilityByCall()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startabilitybycall), the system sequentially triggers the **onCreate()** and **onBackground()** lifecycle callbacks (the **onWindowStageCreate()** lifecycle callback is not executed).
        
    2.  When the user brings the UIAbility to the foreground, the system sequentially triggers the **onNewWant()**, **onWindowStageCreate()**, and **onForeground()** lifecycle callbacks.
        
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/jJZ0UVJiSnerp7H9rbS0IA/en-us_image_0000002568684061.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=437753183185F4DB59B86DF5BEEB64C684FB68067C8B42A3870FB19C538838F7)
    

#### Lifecycle Callbacks

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/KwmWgOKJSQCnkuHrPov50Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2EE92E4F5B46EBA4E54EFD4EC84D803F89240A8E7DE9300867D580B7ECDA824)

-   Lifecycle callbacks are executed on the main thread of an application. To ensure application performance, you are advised to perform only necessary lightweight operations in lifecycle callbacks. For time-consuming tasks, you are advised to process them asynchronously or dispatch them to a child thread.
-   To detect lifecycle changes of a UIAbility, register a global listener via [ApplicationContext.onAbilityLifecycle()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-applicationcontext#applicationcontextonabilitylifecycle). For details, see [Listening for UIAbility Lifecycle Changes](../../context-stage-model/document.md#listening-for-uiability-lifecycle-changes).

## onCreate()

The system triggers the [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) callback when the UIAbility instance is created for the first time. Within this callback, you can execute the startup logic that only occurs once during the entire lifecycle of the UIAbility.

import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
// ···

export default class EntryAbility extends UIAbility {
  // ···
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Execute the service logic that occurs only once during the entire lifecycle of the UIAbility.
  }
  // ···
}

## onWindowStageCreate()

After the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is created but before it becomes visible, the system creates a [WindowStage](../../../../../arkui/window-manager/application-window-development-stage-model/document.md) instance and triggers the [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) callback. Within this callback, you can load UI content and subscribe to WindowStage events.

In the **onWindowStageCreate()** callback, use [loadContent()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#loadcontent9) to set the page to be loaded, and call [on('windowStageEvent')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-windowstage#onwindowstageevent9) to subscribe to [WindowStage events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-e#windowstageeventtype9), for example, gaining or losing focus, switching to the foreground or background, or becoming interactive or non-interactive in the foreground.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/y_EtKiaFRBe6O75EfeKReA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C78742F1A9145CE38D48CF54BAC3BD7FF1245633A163BEE9F3BD0D605912CA73)

-   The timing of the [WindowStage events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-e#windowstageeventtype9) may vary according to the development scenario. For details about how to use WindowStage, see [Window Development](../../../../../arkui/window-manager/application-window-development-stage-model/document.md).
-   The UIAbility lifecycle varies with the product type when the main window of an application is switched from the foreground to the background. For details, see [Differentiated Lifecycle Behaviors Across Different Devices](../../../../../arkui/window-manager/window-overview/document.md#differentiated-lifecycle-behaviors-across-different-devices).

import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
// ···

const DOMAIN = 0x0000;

export default class EntryAbility extends UIAbility {

  // ···

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // ···
    // Subscribe to the WindowStage events (gaining or losing focus, switching to the foreground or background, or becoming interactive or non-interactive in the foreground).
    try {
      windowStage.on('windowStageEvent', (data) => {
        let stageEventType: window.WindowStageEventType = data;
        switch (stageEventType) {
          case window.WindowStageEventType.SHOWN: // Switch to the foreground.
            hilog.info(DOMAIN, 'testTag', \`windowStage foreground.\`);
            break;
          case window.WindowStageEventType.ACTIVE: // Gain focus.
            hilog.info(DOMAIN, 'testTag', \`windowStage active.\`);
            break;
          case window.WindowStageEventType.INACTIVE: // Lose focus.
            hilog.info(DOMAIN, 'testTag', \`windowStage inactive.\`);
            break;
          case window.WindowStageEventType.HIDDEN: // Switch to the background.
            hilog.info(DOMAIN, 'testTag', \`windowStage background.\`);
            break;
          case window.WindowStageEventType.RESUMED: // Interactive in the foreground.
            hilog.info(DOMAIN, 'testTag', \`windowStage resumed.\`);
            break;
          case window.WindowStageEventType.PAUSED: // Non-interactive in the foreground.
            hilog.info(DOMAIN, 'testTag', \`windowStage paused.\`);
            break;
          default:
            break;
        }
      });
    } catch (exception) {
      hilog.error(DOMAIN, 'testTag',
        \`Failed to enable the listener for window stage event changes. Cause: ${JSON.stringify(exception)}\`);
    }
    hilog.info(DOMAIN, 'testTag', \`%{public}s\`, \`Ability onWindowStageCreate\`);
    // Set the page to be loaded.
    windowStage.loadContent('pages/Index', (err) => {
      // ···
    });
  }

// ···
}

## onForeground()

The system triggers the [onForeground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onforeground) callback when the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is switching to the foreground and is about to become visible. Within this callback, you can apply for resources required by the system or re-apply for resources that have been released in the **onBackground()** callback. After this callback, the UIAbility instance is fully in the foreground and becomes interactive. The UIAbility instance remains in this state until it is interrupted by some actions (for example, the screen is turned off or the user switches to another UIAbility).

For example, the application has obtained the location permission. Before the UI is displayed, you can enable the location service in the **onForeground()** callback to obtain the location information.

import { UIAbility } from '@kit.AbilityKit';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onForeground(): void {
    // Apply for the resources required by the system or re-apply for the resources released in onBackground().
  }

// ···
}

## onBackground()

Once the UI of the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) becomes completely invisible, the system triggers the [onBackground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onbackground) callback and switches the UIAbility instance to the background state. Within this callback, you can release useless resources while the UI is invisible, for example, stopping the location service, to save system resources.

**onBackground()** is executed quickly. Therefore, do not perform time-consuming operations, such as saving user data or executing database transactions, within this callback.

import { UIAbility } from '@kit.AbilityKit';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onBackground(): void {
    // Release useless resources while the UI is invisible.
  }

// ···
}

## onWindowStageWillDestroy()

The system triggers the [onWindowStageWillDestroy()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagewilldestroy12) callback when the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is about to be destroyed, but still usable. Within this callback, you can release resources obtained through the WindowStage and unsubscribe from WindowStage events.

import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

const DOMAIN = 0x0000;

export default class EntryAbility extends UIAbility {
  public windowStage: window.WindowStage | undefined = undefined;

// ···

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Load UI resources.
    this.windowStage = windowStage;
    // ···
  }

  onWindowStageWillDestroy(windowStage: window.WindowStage): void {
    // Release the resources obtained through the windowStage object.
    // Unsubscribe from the WindowStage events (gaining or losing focus, switching to the foreground or background, or becoming interactive or non-interactive in the foreground) in the onWindowStageWillDestroy() callback.
    try {
      if (this.windowStage) {
        this.windowStage.off('windowStageEvent');
      }
    } catch (err) {
      let code = (err as BusinessError).code;
      let message = (err as BusinessError).message;
      hilog.error(DOMAIN, 'testTag', \`Failed to disable the listener for windowStageEvent. Code is ${code}, message is ${message}\`);
    }
  }

// ···
}

## onWindowStageDestroy()

The system triggers the [onWindowStageDestroy()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagedestroy) callback before the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is destroyed, while the WindowStage instance is destroyed and can no longer be used. Within this callback, you can release UI resources.

import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Load UI resources.
    // ···
  }

// ···

  onWindowStageDestroy(): void {
    // Release UI resources.
  }
  // ···
}

## onDestroy()

The system triggers the [onDestroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#ondestroy) callback before the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance is destroyed. This callback is the last lifecycle callback received by the UIAbility. Within this callback, you can release system resources and save data.

For example, when you call [terminateSelf()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#terminateself) to instruct the system to stop the current UIAbility instance, the system triggers the **onDestroy()** callback.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/BSFOjK1gRmeaNQmdJxrFiw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B0C6D5EE6A87D6D8B28A4F1F507D205F1625DEC865178395BBCC37A93EE4841A)

Since API version 13, if the user closes a UIAbility instance by clearing recent tasks, the onDestroy() callback is not executed, but the process is directly terminated.

import { UIAbility } from '@kit.AbilityKit';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onDestroy(): void {
    // Release system resources and save data.
  }

// ···
}

## onNewWant()

The system triggers the [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) callback when an already running UIAbility is launched again. Within this callback, you can update the resources and data to be loaded, which will be used for UI display.

import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
// ···

export default class EntryAbility extends UIAbility {
// ···

  onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam) {
    // Update resources and data.
  }
}
