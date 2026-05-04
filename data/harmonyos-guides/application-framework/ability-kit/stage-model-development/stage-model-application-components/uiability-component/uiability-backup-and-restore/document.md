# UIAbility Backup and Restore

#### When to Use

When an application runs in the background, factors such as system resource control may cause the application to close or its process to terminate, which might result in the loss of user data. However, if the application has enabled the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) backup and restore feature within [UIAbilityContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext) and saved temporary data, it can restore the previous state and data (including the page stack and the data stored in the [onSaveState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onsavestate) callback) when it restarts after being closed, maintaining a seamless user experience.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/o8MGt1i2RamZIYPD9O0ExQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E794E92C701D7862CC1832D7A4A510AABB6B13E56FEFEB69AC6A69BDC74BC9F3)

If the application is stopped normally, the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) backup process is not triggered. If the application is started normally (for example, by calling the **startAbility** API or clicking the icon), the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) restore process is not triggered.

#### Working Mechanism

-   [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) data backup: After an application transitions to the [onBackground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onbackground) lifecycle, the system automatically calls [onSaveState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onsavestate) to back up data.
-   [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) data restore: The restored [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) data can be obtained from the [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) lifecycle of the application, and the page stack data can be restored in the [onWindowStageCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) lifecycle of the application.

#### Constraints

-   The [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) backup and restore feature supports multiple instances. Backup data is stored in the application sandbox path as files for seven days.
    
-   Backup data is stored in the **parameter** field of [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want#want). Due to serialization constraints, the maximum data volume supported is 200 KB.
    
-   Data restore is unavailable after device restart.
    
-   The data backup and restore feature is unavailable for a [UIExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiextensionability).
    

#### Available APIs

The [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) backup and restore API is provided by the [UIAbilityContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext) module. You can directly use **this.context** in the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) to call them. For details, see [How to Develop](#how-to-develop).

| API | Description |
| :-- | :-- |
| setRestoreEnabled(enabled: boolean): void | Sets whether to enable backup and restore for the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability). |

[setRestoreEnabled](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#setrestoreenabled14) must be called during application initialization (before [onForeground](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onforeground) is invoked). For example, it can be called in the [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) callback of the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability).

#### How to Develop

To enable [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) backup and restore during application module initialization, refer to the code snippet below.

import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
// ···

const DOMAIN = 0x0000;

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(DOMAIN, 'EntryAbility', '\[Demo\] EntryAbility onCreate');
    this.context.setRestoreEnabled(true);
    // ···
  }

// ···
}

To proactively save data and restore the data when the UIAbility is started, refer to the code snippet below.

import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
// ···

const DOMAIN = 0x0000;

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(DOMAIN, 'EntryAbility', '\[Demo\] EntryAbility onCreate');
    this.context.setRestoreEnabled(true);
    if (want && want.parameters) {
      let recoveryMyData = want.parameters\['myData'\];
    }
  }

  onSaveState(reason: AbilityConstant.StateType, wantParam: Record<string, Object>): AbilityConstant.OnSaveResult {
    // Save the application data.
    hilog.info(DOMAIN, 'EntryAbility', '\[Demo\] EntryAbility onSaveState');
    wantParam\['myData'\] = 'my1234567';
    return AbilityConstant.OnSaveResult.ALL\_AGREE;
  }

// ···
}
