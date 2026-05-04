# @ohos.app.ability.abilityManager (Ability Information Management)

The AbilityManager module provides APIs for obtaining ability information and running status information.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/8qUr70KiQ7GyQDmrQ6xH9Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062207Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99B62AFE75B4087939A68DBF9F852AD5E2BBAEBBFB7232D98A5FDC7FC7646C82)

The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { abilityManager } from '@kit.AbilityKit';

#### AbilityState14+

Enumerates the ability states. This enum can be used together with [AbilityRunningInfo](../../dependent-elements-and-definitions/application/abilityrunninginfo/document.md) to return the ability state.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Value | Description |
| :-- | :-- | :-- |
| INITIAL | 0 | The ability is in the initial state. |
| FOCUS | 2 | The ability has the focus. |
| FOREGROUND | 9 | The ability is in the foreground state. |
| BACKGROUND | 10 | The ability is in the background state. |
| FOREGROUNDING | 11 | The ability is in the state of being switched to the foreground. |
| BACKGROUNDING | 12 | The ability is in the state of being switched to the background. |

#### abilityManager.getAbilityRunningInfos14+

getAbilityRunningInfos(): Promise<Array<AbilityRunningInfo>>

Obtains the UIAbility running information. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/PXga2FaHTrC1ra2fXu3Zbg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062207Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8EC503128397C7C2E0030566A438C64DF751016D5F79CE2F1FF4BEE3542AB4C1)

If the application has requested the ohos.permission.GET\_RUNNING\_INFO permission, it can obtain the UIAbility running information of all applications; otherwise, it can obtain the UIAbility running information of the current application.

**Required permissions**: ohos.permission.GET\_RUNNING\_INFO

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AbilityRunningInfo](../../dependent-elements-and-definitions/application/abilityrunninginfo/document.md)\>> | Promise used to return the UIAbility running information. You can perform error handling or other custom processing. |

**Error codes**

For details about the error codes, see [Ability Error Codes](../../../error-codes/ability-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 16000050 | Internal error. |

**Example**

import { abilityManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  abilityManager.getAbilityRunningInfos()
    .then((data: abilityManager.AbilityRunningInfo\[\]) => {
      console.info(\`getAbilityRunningInfos success, data: ${JSON.stringify(data)}\`);
    })
    .catch((error: BusinessError) => {
      console.error(\`getAbilityRunningInfos fail, error code: ${JSON.stringify(error.code)}, error msg: ${JSON.stringify(error.message)}\`);
    })
} catch (e) {
  let code = (e as BusinessError).code;
  let msg = (e as BusinessError).message;
  console.error(\`getAbilityRunningInfos fail, error code: ${JSON.stringify(code)}, error msg: ${JSON.stringify(msg)}\`);
}

#### abilityManager.restartSelfAtomicService20+

restartSelfAtomicService(context: Context): void

Restarts the current atomic service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ipVVWrvlT_mfKGJpRwaTkQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062207Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=314965D180F6E7F0ACC6D569BBE2E1F26B3A1E0E421CC1F4D6ADA2FD71CC4B2F)

-   Currently, atomic services can be started only in an independent window.
    
-   If you call this API, [ApplicationContext.restartApp()](../../dependent-elements-and-definitions/application/applicationcontext-application-context/document.md#applicationcontextrestartapp12), or [UIAbilityContext.restartApp()](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#restartapp22) within 3 seconds after a successful call to this API, the system returns error code 16000064.
    

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Atomic service API**: This API can be used in atomic services since API version 20.

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| context | [Context](../../dependent-elements-and-definitions/application/context-context-base-class-of-the-stage-model/document.md) | Yes | 
Context of the ability.

Note: Currently, only [UIAbilityContext](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md) is supported.

 |

**Error codes**

For details about the error codes, see [Ability Error Codes](../../../error-codes/ability-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 16000050 | Internal error. Possible causes: 1. Connect to system service failed; 2.Send restart message to system service failed; 3.System service failed to communicate with dependency module. |
| 16000053 | The ability is not on the top of the UI. |
| 16000064 | Restart too frequently. Try again at least 3s later. |
| 16000086 | The context is not UIAbilityContext. |
| 16000090 | The caller is not an atomic service. |

**Example**

import { AbilityConstant, EmbeddableUIAbility, Want, abilityManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class EntryAbility extends EmbeddableUIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    try {
      abilityManager.restartSelfAtomicService(this.context);
    } catch (e) {
      console.error(\`restartSelfAtomicService error: ${JSON.stringify(e as BusinessError)}\`);
    }
  }
}

#### AbilityRunningInfo14+

type AbilityRunningInfo = \_AbilityRunningInfo

Defines the level-2 module AbilityRunningInfo.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Type | Description |
| :-- | :-- |
| [\_AbilityRunningInfo](../../dependent-elements-and-definitions/application/abilityrunninginfo/document.md) | AbilityRunningInfo, a level-2 module that provides the information and state related to an ability. |

#### AbilityStateData14+

type AbilityStateData = \_AbilityStateData.default

Defines the level-2 module AbilityStateData.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Type | Description |
| :-- | :-- |
| [\_AbilityStateData.default](../../dependent-elements-and-definitions/application/abilitystatedata/document.md) | AbilityStateData, a level-2 module that provides the ability state information. |
