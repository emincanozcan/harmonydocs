# @ohos.app.ability.EnvironmentCallback (System Environment Change Listener)

The EnvironmentCallback module provides capabilities to listen for system environment changes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/9Qztr6zYRgSbWc_ctlPtIQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ABFF746FAD7BEC544D802CC5FEBD8A125AFB99F0A5DCC52017501479D38D09E5)

The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { EnvironmentCallback } from '@kit.AbilityKit';

#### EnvironmentCallback

#### \[h2\]onConfigurationUpdated

onConfigurationUpdated(config: Configuration): void

Called when the system configuration changes, after [a listener has been registered for such events](../../dependent-elements-and-definitions/application/applicationcontext-application-context/document.md#applicationcontextonenvironment).

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| config | [Configuration](../../both-models-recommended/ohos-app-ability-configuration-environment-variables/document.md) | Yes | Configuration object after the change. |

**Example**

See [Usage of EnvironmentCallback](#usage-of-environmentcallback).

#### \[h2\]onMemoryLevel

onMemoryLevel(level: AbilityConstant.MemoryLevel): void

Called when the system memory level changes, after [a listener has been registered for such events](../../dependent-elements-and-definitions/application/applicationcontext-application-context/document.md#applicationcontextonenvironment).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/eA-GasqfQiK5gkr2mlxSAw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0AD778D52E69B822D561EFA83EE058636563C46C3A9423296AD6153EC37F01AE)

The **onMemoryLevel** callback runs in the main thread of the current process. If time-consuming UI component release is performed in this callback, the main thread task will be blocked. Therefore, you are not advised to release UI components in the callback.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| level | [AbilityConstant.MemoryLevel](../ohos-app-ability-abilityconstant-ability-related-constants/document.md#memorylevel) | Yes | Memory level, indicating the available memory of the entire device. |

**Example**

See [Usage of EnvironmentCallback](#usage-of-environmentcallback).

#### Usage of EnvironmentCallback

**Example**

import { UIAbility, EnvironmentCallback } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let callbackId: number;

export default class MyAbility extends UIAbility {
  onCreate() {
    console.info('MyAbility onCreate');
    let environmentCallback: EnvironmentCallback  =  {
      onConfigurationUpdated(config){
        console.info(\`onConfigurationUpdated config: ${JSON.stringify(config)}\`);
      },

      onMemoryLevel(level){
        console.info(\`onMemoryLevel level: ${JSON.stringify(level)}\`);
      }
    };
    // 1. Obtain an applicationContext object.
    let applicationContext = this.context.getApplicationContext();
    try {
      // 2. Register a listener for the environment changes through the applicationContext object.
      callbackId = applicationContext.on('environment', environmentCallback);
    } catch (paramError) {
      console.error(\`error: ${(paramError as BusinessError).code}, ${(paramError as BusinessError).message}\`);
    }
    console.info(\`registerEnvironmentCallback number: ${JSON.stringify(callbackId)}\`);
  }

  onDestroy() {
    let applicationContext = this.context.getApplicationContext();
    try {
      applicationContext.off('environment', callbackId, (error, data) => {
        if (error && error.code !== 0) {
          console.error(\`unregisterEnvironmentCallback fail, error: ${JSON.stringify(error)}\`);
        } else {
          console.info(\`unregisterEnvironmentCallback success, data: ${JSON.stringify(data)}\`);
        }
      });
    } catch (paramError) {
      console.error(\`error: ${(paramError as BusinessError).code}, ${(paramError as BusinessError).message}\`);
    }
  }
}
