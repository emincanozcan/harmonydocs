# @ohos.application.abilityDelegatorRegistry (AbilityDelegatorRegistry)

The **AbilityDelegatorRegistry** module provides APIs for storing global registers of the registered [AbilityDelegator](../../dependent-elements-and-definitions/abilitydelegator/document.md) and [AbilityDelegatorArgs](../../dependent-elements-and-definitions/abilitydelegatorargs/document.md) objects, including obtaining the **AbilityDelegator** and **AbilityDelegatorArgs** objects. The APIs can be used only in the test framework.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/4_SD_32gSDeJmKLDTrrLwg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062416Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ACC9A2A1A5D11E20C3E100254A4BFE9946B000CCACED64561EBA413535BD0EBE)

The APIs of this module are supported since API version 8 and deprecated since API version 9. You are advised to use [@ohos.app.ability.abilityDelegatorRegistry](../../ohos-app-ability-abilitydelegatorregistry-abilitydelegatorregistry/document.md) instead. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import AbilityDelegatorRegistry from '@ohos.application.abilityDelegatorRegistry';

#### AbilityLifecycleState

Enumerates the ability lifecycle states.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Value | Description |
| :-- | :-- | :-- |
| UNINITIALIZED | 0 | The ability is in an invalid state. |
| CREATE | 1 | The ability is created. |
| FOREGROUND | 2 | The ability is running in the foreground. |
| BACKGROUND | 3 | The ability is running in the background. |
| DESTROY | 4 | The ability is destroyed. |

#### abilityDelegatorRegistry.getAbilityDelegator

getAbilityDelegator(): AbilityDelegator

Obtains the **AbilityDelegator** object of the application.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Return value**

| Type | Description |
| :-- | :-- |
| [AbilityDelegator](../../dependent-elements-and-definitions/abilitydelegator/document.md) | [AbilityDelegator](../../dependent-elements-and-definitions/abilitydelegator/document.md) object, which can be used to schedule functions related to the test framework. |

**Example**

import AbilityDelegatorRegistry from '@ohos.application.abilityDelegatorRegistry';

let abilityDelegator = AbilityDelegatorRegistry.getAbilityDelegator();

#### abilityDelegatorRegistry.getArguments

getArguments(): AbilityDelegatorArgs

Obtains the **AbilityDelegatorArgs** object of the application.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Return value**

| Type | Description |
| :-- | :-- |
| [AbilityDelegatorArgs](../../dependent-elements-and-definitions/abilitydelegatorargs/document.md) | [AbilityDelegatorArgs](../../dependent-elements-and-definitions/abilitydelegatorargs/document.md) object, which can be used to obtain test parameters. |

**Example**

import AbilityDelegatorRegistry from '@ohos.application.abilityDelegatorRegistry';

let args = AbilityDelegatorRegistry.getArguments();
console.info(\`getArguments bundleName: ${args.bundleName}\`);
console.info(\`getArguments testCaseNames: ${args.testCaseNames}\`);
console.info(\`getArguments testRunnerClassName: ${args.testRunnerClassName}\`);
