# @ohos.app.ability.AtomicServiceOptions (Optional Parameters of openAtomicService)

**AtomicServiceOptions** is used as an input parameter of [openAtomicService()](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#openatomicservice12) to carry arguments. It inherits from [StartOptions](../ohos-app-ability-startoptions-optional-parameters-of-startability/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/tp0TYW8QSF6v02A2jc6FeQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0847B77587FC1E96AD5A528D9387BAD60D023F1C68F708D100651AD7DF6F3087)

The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { AtomicServiceOptions } from '@kit.AbilityKit';

#### AtomicServiceOptions

#### \[h2\]Properties

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| [flags](../../both-models-recommended/ohos-app-ability-wantconstant-want-constants/document.md#flags) | number | No | Yes | 
Mode in which the system processes the startup.

For example, **wantConstant.Flags.FLAG\_INSTALL\_ON\_DEMAND** indicates that the installation-free capability is used.

 |
| parameters | Record<string, Object> | No | Yes | Additional parameters. For details, see the **parameters** field in [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md). |
| completionHandlerForAtomicService20+ | [CompletionHandlerForAtomicService](../ohos-app-ability-completionhandlerforatomicservice-atomic-service-launch-result-/document.md) | No | Yes | 

Operation class for receiving the result of opening an atomic service.

**Atomic service API**: This API can be used in atomic services since API version 20.

 |

**Example**

import { UIAbility, AtomicServiceOptions, common, wantConstant, CompletionHandlerForAtomicService, FailureCode } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

export default class EntryAbility extends UIAbility {
  onForeground() {
    let completionHandler: CompletionHandlerForAtomicService = {
      onAtomicServiceRequestSuccess(appId: string) {
        hilog.info(0x0000, 'testTag', \`appId:${appId}\`);
      },
      onAtomicServiceRequestFailure(appId: string, failureCode: FailureCode, failureMessage: string) {
        hilog.info(0x0000, 'testTag', \`appId:${appId}, failureCode:${failureCode}, failureMessage:${failureMessage}\`);
      }
    };

    let options: AtomicServiceOptions = {
      flags: wantConstant.Flags.FLAG\_INSTALL\_ON\_DEMAND,
      parameters: {
        'demo.result': 123456
      },
      completionHandlerForAtomicService: completionHandler
    };

    try {
      let appId: string = '6918661953712445909'; // Use the actual appId.
      this.context.openAtomicService(appId, options)
        .then((result: common.AbilityResult) => {
          // Carry out normal service processing.
          console.info('openAtomicService succeed');
        })
        .catch((err: BusinessError) => {
          // Process service logic errors.
          console.error(\`openAtomicService failed, code is ${err.code}, message is ${err.message}\`);
        });
    } catch (err) {
      // Process input parameter errors.
      let code = (err as BusinessError).code;
      let message = (err as BusinessError).message;
      console.error(\`openAtomicService failed, code is ${code}, message is ${message}\`);
    }
  }
}
