# @ohos.app.ability.insightIntent (Basic Definitions of InsightIntent Framework)

This module provides basic definitions of the [InsightIntent framework](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/insight-intent-overview).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/mqZwpqLUQjGqB4ULhMaIhg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=473EDA551E1B9484BAFDD08BFD42410089E7E3B380E9B5B26C68609CA3EC7288)

The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { insightIntent } from '@kit.AbilityKit';

#### ExecuteMode

Enumerates the intent execution modes. It specifies the mode of execution passed when the intent is triggered by a system entry point. The supported execution modes for each intent are defined during intent development.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Value | Description |
| :-- | :-- | :-- |
| UI\_ABILITY\_FOREGROUND | 0 | 
Display a UIAbility in the foreground.

**Atomic service API**: This API can be used in atomic services since API version 11.

 |
| UI\_ABILITY\_BACKGROUND | 1 | 

Start a UIAbility in the background.

**Atomic service API**: This API can be used in atomic services since API version 11.

 |
| UI\_EXTENSION\_ABILITY | 2 | Start a UIExtensionAbility. |

#### ExecuteResult

Enumerates the return results of intent execution.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| code | number | No | No | 
Error code returned by the intent execution, defined by the developer.

**Atomic service API**: This API can be used in atomic services since API version 11.

 |
| result | Record<string, Object> | No | Yes | 

Result data returned by the intent execution, typically containing information to be passed back to the system entry point.

**Atomic service API**: This API can be used in atomic services since API version 11.

 |
| uris18+ | Array<string> | No | Yes | 

List of URIs returned by the intent execution. This field must be used together with the **flags** field to grant the corresponding permissions for the URI list to the system entry point.

**Atomic service API**: This API can be used in atomic services since API version 18.

 |
| flags18+ | number | No | Yes | 

Permissions to be granted to the system entry point for the URI list returned by the intent execution.

**Atomic service API**: This API can be used in atomic services since API version 18.

**NOTE**

This parameter supports only FLAG\_AUTH\_READ\_URI\_PERMISSION, FLAG\_AUTH\_WRITE\_URI\_PERMISSION, and FLAG\_AUTH\_READ\_URI\_PERMISSION|FLAG\_AUTH\_WRITE\_URI\_PERMISSION. For details about the permissions, see [Flags](../../both-models-recommended/ohos-app-ability-wantconstant-want-constants/document.md#flags).

 |

#### IntentEntity20+

Defines the struct of an intent entity. It represents key information objects involved during intent execution, including intent parameters and execution results.

You can define intent entities by inheriting this class. The child class must be decorated with [@InsightIntentEntity](../ohos-app-ability-insightintentdecorator-intent-decorator/document.md#insightintententity).

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| entityId | string | No | No | 
ID of the intent entity.

**Atomic service API**: This API can be used in atomic services since API version 20.

 |

#### IntentResult<T>20+

Defines the return result of intent execution. The [generic type](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/introduction-to-arkts#generic-class-and-interface) is supported.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| code | number | No | No | 
Error code returned by the intent execution, defined by the developer.

**Atomic service API**: This API can be used in atomic services since API version 20.

 |
| result | T | No | Yes | 

Result data returned by the intent execution, typically containing information to be passed back to the system entry point.

**Atomic service API**: This API can be used in atomic services since API version 20.

 |
