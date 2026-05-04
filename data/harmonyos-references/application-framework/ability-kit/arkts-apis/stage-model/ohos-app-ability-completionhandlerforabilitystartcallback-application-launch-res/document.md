# @ohos.app.ability.CompletionHandlerForAbilityStartCallback (Application Launch Result Callback Handler)

**CompletionHandlerForAbilityStartCallback** is an optional parameter of [AbilityStartCallback](../../dependent-elements-and-definitions/application/abilitystartcallback/document.md). It provides callback results for launching ability components of specific types through the vertical panel.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/ip45eq1tR1OxgxTxlOb27g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=03944760D9879C386E5BBD8BE111114A3DE9FACDF01F200CD3AD82952E024FE2)

-   The initial APIs of this module are supported since API version 21. Newly added APIs will be marked with a superscript to indicate their earliest API version.
    
-   The APIs of this module can be used only in the stage model.
    

#### Modules to Import

import { CompletionHandlerForAbilityStartCallback } from '@kit.AbilityKit';

#### CompletionHandlerForAbilityStartCallback

**CompletionHandlerForAbilityStartCallback** provides two callback functions, **onRequestSuccess** and **onRequestFailure**, which are invoked when launching the specified ability succeeds or fails, respectively.

#### \[h2\]Properties

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| onRequestSuccess | [OnRequestSuccessFn](#onrequestsuccessfn) | No | Yes | 
Callback invoked when the specified ability is successfully launched.

**Atomic service API**: This API can be used in atomic services since API version 21.

 |
| onRequestFailure | [OnRequestFailureFn](#onrequestfailurefn) | No | Yes | 

Callback invoked when launching the specified ability fails.

**Atomic service API**: This API can be used in atomic services since API version 21.

 |

#### OnRequestSuccessFn

type OnRequestSuccessFn = (name: string) => void

Defines the callback for successful ability launches.

**Atomic service API**: This API can be used in atomic services since API version 21.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | 
Name of the launched ability or system operation.

The ability component name is in the format of '\[bundleName\]#\[moduleName\]#\[abilityName\]'.

 |

**Example**

See [OnRequestFailureFn](#onrequestfailurefn).

#### OnRequestFailureFn

type OnRequestFailureFn = (name: string, failureCode: AbilityStartFailureCode, failureMessage: string) => void

Defines the callback for failed ability launches.

**Atomic service API**: This API can be used in atomic services since API version 21.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | 
Name of the launched ability or system operation.

The ability component name is in the format of '\[bundleName\]#\[moduleName\]#\[abilityName\]'. If the user cancels the launch automatically, this parameter is empty.

 |
| failureCode | [AbilityStartFailureCode](#abilitystartfailurecode) | Yes | Error code of the failure cause. |
| failureMessage | string | Yes | Description of the failure cause. |

**Example**

import { AbilityStartFailureCode, common, CompletionHandlerForAbilityStartCallback } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';
  context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;

  completionHandler: CompletionHandlerForAbilityStartCallback = {
    onRequestSuccess: (name: string) => {
      console.info(\`testTag onRequestSuccess name\` + name);
    },
    onRequestFailure: (name: string, failureCode: AbilityStartFailureCode, failureMessage: string) => {
      console.info(\`testTag onRequestFailure name: \` + name + \`, failureCode:\` + failureCode + \`, failureMessage:\` +
        failureMessage);
    }
  };
  abilityStartCallback: common.AbilityStartCallback = {
    onError: (code: number, name: string, message: string) => {
      console.info(\`testTag code:\` + code + \`name:\` + name + \`message:\` + message);
    },
    onResult: (abilityResult: common.AbilityResult) => {
      console.info(\`testTag resultCode:\` + abilityResult.resultCode + \`bundleName:\` + abilityResult.want?.bundleName);
    },
    completionHandler: this.completionHandler,
  };

  build() {
    Column({ space: 10 }) {
      Button('test')
        .type(ButtonType.Capsule)
        .offset({ x: 0, y: 60 })
        .width('80%')
        .type(ButtonType.Capsule)
        .margin({ top: 10 })
        .onClick(() => {
          let wantParam: Record<string, Object> = {
            'time': '2023-10-23 20:45'
          };
          this.context.startAbilityByType("share", wantParam, this.abilityStartCallback).then(() => {
            console.info(\`startAbilityByType success\`);
          }).catch((err: BusinessError) => {
            console.error(\`startAbilityByType fail, err: ${JSON.stringify(err)}\`);
          });
        })
    }
  }
}

#### AbilityStartFailureCode

Enumerates the specific error codes for ability launch failures.

**Atomic service API**: This API can be used in atomic services since API version 21.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Value | Description |
| :-- | :-- | :-- |
| FAILURE\_CODE\_SYSTEM\_MALFUNCTION | 0 | The ability cannot be launched due to a system error (for example, a crash in starting the picker). |
| FAILURE\_CODE\_USER\_CANCEL | 1 | The user canceled the operation. |
