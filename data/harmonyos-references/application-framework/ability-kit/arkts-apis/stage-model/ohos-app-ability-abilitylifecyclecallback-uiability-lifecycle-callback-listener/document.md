# @ohos.app.ability.abilityLifecycleCallback (UIAbility Lifecycle Callback Listener)

The lifecycle of a [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) dynamically changes from creation to destruction. The AbilityLifecycleCallback module provides the capability to listen for these lifecycle changes, which can be used for scenarios such as tracking the runtime duration of each UIAbility and performing data loading decoupled from the service logic of UIAbility.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/bIzEH22nTYayY68he70afg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B22C0F25A638C5A83C4318E63231C0FAB96FB340A72E228382E56AF36723DF21)

The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

The APIs provided by this module can listen for lifecycle changes of the UIAbility within the same process.

#### How to Use

1.  An application creates an AbilityLifecycleCallback object and calls [ApplicationContext.on('abilityLifecycle')](../../dependent-elements-and-definitions/application/applicationcontext-application-context/document.md#applicationcontextonabilitylifecycle) to register a listener to listen for UIAbility lifecycle changes.
2.  When the UIAbility lifecycle changes, the application receives a notification indicating the UIAbility lifecycle change through the registered AbilityLifecycleCallback object.
3.  When the application does not need to listen for the UIAbility lifecycle changes, the application can unregister the listener by calling [ApplicationContext.off('abilityLifecycle')](../../dependent-elements-and-definitions/application/applicationcontext-application-context/document.md#applicationcontextoffabilitylifecycle).

#### Modules to Import

import { AbilityLifecycleCallback } from '@kit.AbilityKit';

#### AbilityLifecycleCallback

#### \[h2\]onAbilityCreate

onAbilityCreate(ability: UIAbility): void

Called after the [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageCreate

onWindowStageCreate(ability: UIAbility, windowStage: window.WindowStage): void

Called after the [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageActive

onWindowStageActive(ability: UIAbility, windowStage: window.WindowStage): void

Called when the main window of the UIAbility gains focus.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageInactive

onWindowStageInactive(ability: UIAbility, windowStage: window.WindowStage): void

Called when the main window of the UIAbility loses focus.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageDestroy

onWindowStageDestroy(ability: UIAbility, windowStage: window.WindowStage): void

Called after the [onWindowStageDestroy](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagedestroy) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityDestroy

onAbilityDestroy(ability: UIAbility): void

Called after the [onDestroy](../ohos-app-ability-uiability-ability-with-ui/document.md#ondestroy) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityForeground

onAbilityForeground(ability: UIAbility): void

Called after the [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityBackground

onAbilityBackground(ability: UIAbility): void

Called after the [onBackground](../ohos-app-ability-uiability-ability-with-ui/document.md#onbackground) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityContinue

onAbilityContinue(ability: UIAbility): void

Called after the [onContinue](../ohos-app-ability-uiability-ability-with-ui/document.md#oncontinue) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillCreate12+

onAbilityWillCreate?(ability: UIAbility): void

Called before the [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageWillCreate12+

onWindowStageWillCreate?(ability: UIAbility, windowStage: window.WindowStage): void

Called before the [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageWillDestroy12+

onWindowStageWillDestroy?(ability: UIAbility, windowStage: window.WindowStage): void

Called before the [onWindowStageDestroy](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagedestroy) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillForeground12+

onAbilityWillForeground?(ability: UIAbility): void

Called before the [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillDestroy12+

onAbilityWillDestroy?(ability: UIAbility): void

Called before the [onDestroy](../ohos-app-ability-uiability-ability-with-ui/document.md#ondestroy) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillBackground12+

onAbilityWillBackground?(ability: UIAbility): void

Called before the [onBackground](../ohos-app-ability-uiability-ability-with-ui/document.md#onbackground) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWillNewWant12+

onWillNewWant?(ability: UIAbility): void

Called before the [onNewWant](../ohos-app-ability-uiability-ability-with-ui/document.md#onnewwant) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onNewWant12+

onNewWant?(ability: UIAbility): void

Called after the [onNewWant](../ohos-app-ability-uiability-ability-with-ui/document.md#onnewwant) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillContinue12+

onAbilityWillContinue?(ability: UIAbility): void

Called before the [onContinue](../ohos-app-ability-uiability-ability-with-ui/document.md#oncontinue) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageWillRestore12+

onWindowStageWillRestore?(ability: UIAbility, windowStage: window.WindowStage): void

Called before the [onWindowStageRestore](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagerestore) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onWindowStageRestore12+

onWindowStageRestore?(ability: UIAbility, windowStage: window.WindowStage): void

Called after the [onWindowStageRestore](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagerestore) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | Main window manager of the UIAbility associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilityWillSaveState12+

onAbilityWillSaveState?(ability: UIAbility): void

Called before the [onSaveState](../ohos-app-ability-uiability-ability-with-ui/document.md#onsavestate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

#### \[h2\]onAbilitySaveState12+

onAbilitySaveState?(ability: UIAbility): void

Called after the [onSaveState](../ohos-app-ability-uiability-ability-with-ui/document.md#onsavestate) callback of the UIAbility is triggered.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| ability | [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) | Yes | UIAbility object associated with the callback event. |

**Example**

For details, see [AbilityLifecycleCallback Usage Example](#abilitylifecyclecallback-usage-example).

## AbilityLifecycleCallback Usage Example

This example demonstrates some use cases of the lifecycle listener mechanism.

1.  Register the listener when the [AbilityStage](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/abilitystage) is created.
2.  Unregister the listener when the [AbilityStage](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/abilitystage) is destroyed.
3.  Load resources when the corresponding UIAbility is created, and release resources when it is destroyed.
4.  Log events and send notifications when the UIAbility is created, destroyed, or switched between the foreground and background.

// Use AbilityLifecycleCallback to listen for the lifecycle of the UIAbility in the MyStage.ets file.
import { AbilityLifecycleCallback, AbilityStage, application, UIAbility } from "@kit.AbilityKit";
import { hilog } from '@kit.PerformanceAnalysisKit';
import { JSON } from "@kit.ArkTS";
import { window } from "@kit.ArkUI";
import { BusinessError } from "@kit.BasicServicesKit";

const DOMAIN = 0x0000;
const TAG = 'testTag';

function loadContent() {
  // Load data.
}

function releaseContent() {
  // Release data.
}

function recordAbilityEvent(abilityName: string) {
  // Perform event tracking.
}

function publishEvent() {
  // Publish notifications externally.
}

let abilityLifecycleCallback: AbilityLifecycleCallback = {
  onAbilityCreate(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'onAbilityCreate: ' + ability.context.abilityInfo.name);
    // Log UIAbility events.
    recordAbilityEvent(ability.context.abilityInfo.name);
    // Load resources and publish notifications externally when the entry UIAbility is created.
    if (ability.context.abilityInfo.name === 'EntryAbility') {
      loadContent();
      publishEvent();
    }
  },
  onWindowStageCreate(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageCreate.');
  },
  onWindowStageActive(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageActive.');
  },
  onWindowStageInactive(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageInactive.');
  },
  onWindowStageDestroy(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageDestroy.');
  },
  onAbilityDestroy(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'onAbilityDestroy: ' + ability.context.abilityInfo.name);
    recordAbilityEvent(ability.context.abilityInfo.name);
    // Release resources when the entry UIAbility is destroyed.
    if (ability.context.abilityInfo.name === 'EntryAbility') {
      releaseContent();
      publishEvent();
    }
  },
  onAbilityForeground(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityForeground.');
    recordAbilityEvent(ability.context.abilityInfo.name);
    if (ability.context.abilityInfo.name === 'EntryAbility') {
      publishEvent();
    }
  },
  onAbilityBackground(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityBackground.');
    recordAbilityEvent(ability.context.abilityInfo.name);
    if (ability.context.abilityInfo.name === 'EntryAbility') {
      publishEvent();
    }
  },
  onAbilityContinue(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityContinue.');
  },
  onNewWant(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onNewWant');
  },
  onWillNewWant(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWillNewWant');
  },
  onAbilityWillCreate(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillCreate');
  },
  onWindowStageWillCreate(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageWillCreate');
  },
  onWindowStageWillDestroy(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageWillDestroy');
  },
  onAbilityWillDestroy(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillDestroy');
  },
  onAbilityWillForeground(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillForeground');
  },
  onAbilityWillBackground(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillBackground');
  },
  onAbilityWillContinue(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillContinue.');
  },
  onWindowStageWillRestore(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageWillRestore.');
  },
  onWindowStageRestore(ability: UIAbility, windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onWindowStageRestore.');
  },
  onAbilityWillSaveState(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilityWillSaveState.');
  },
  onAbilitySaveState(ability: UIAbility) {
    hilog.info(DOMAIN, TAG, 'AbilityLifecycleCallback onAbilitySaveState.');
  }
};

let lifecycleId = -1; // Save the listener ID.

export default class MyStage extends AbilityStage {
  onCreate(): void {
    hilog.info(DOMAIN, TAG, 'AbilityStage onCreate')

    // Register the UIAbility lifecycle listener during AbilityStage creation and save the listener ID.
    try {
      let applicationContext = application.getApplicationContext();
      lifecycleId = applicationContext.on('abilityLifecycle', abilityLifecycleCallback);
    } catch (e) {
      hilog.error(DOMAIN, TAG, \`register abilityLifecycle failed: ${JSON.stringify(e)}\`);
    }
  }

  onDestroy(): void {
    // Unregister the UIAbility lifecycle listener when the AbilityStage is destroyed.
    let applicationContext = application.getApplicationContext();
    applicationContext.off('abilityLifecycle', lifecycleId).catch((e: BusinessError) => {
      hilog.error(DOMAIN, TAG, \`unregister abilityLifecycle failed: ${JSON.stringify(e)}\`);
    });
  }
}

// Demonstrate the entry UIAbility in EntryAbility.ets.
import { AbilityConstant, ConfigurationConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';

const DOMAIN = 0x0000;
const TAG = 'testTag';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    this.context.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR\_MODE\_NOT\_SET);
    hilog.info(DOMAIN, TAG, 'EntryAbility onCreate');
  }

  onDestroy(): void {
    hilog.info(DOMAIN, TAG, 'EntryAbility onDestroy');
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Create the main window.
    hilog.info(DOMAIN, TAG, 'EntryAbility onWindowStageCreate');

    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        hilog.error(DOMAIN, TAG, 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
        return;
      }
      hilog.info(DOMAIN, TAG, 'Succeeded in loading the content.');
    });
  }

  onWindowStageDestroy(): void {
    // Destroy the main window.
    hilog.info(DOMAIN, TAG, 'EntryAbility onWindowStageDestroy');
  }

  onForeground(): void {
    // Switch the UIAbility to the foreground.
    hilog.info(DOMAIN, TAG, 'EntryAbility onForeground');
  }

  onBackground(): void {
    // Switch the UIAbility to the background.
    hilog.info(DOMAIN, TAG, 'EntryAbility  onBackground');
  }
}
