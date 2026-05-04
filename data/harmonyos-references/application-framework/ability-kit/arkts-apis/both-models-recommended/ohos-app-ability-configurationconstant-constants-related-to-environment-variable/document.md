# @ohos.app.ability.ConfigurationConstant (Constants Related to Environment Variables)

The ConfigurationConstant module provides preset enumerated values related to [Configuration](../ohos-app-ability-configuration-environment-variables/document.md) operations.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/hNeyz-UTQ4q0hg_hY8-qAg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062208Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=30F8D0544B9D2028D169682B2E89562FE3BDC9BAFCA1239A3E148C76E7F88B75)

The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { ConfigurationConstant } from '@kit.AbilityKit';

#### ColorMode

Enumerates the dark/light color modes, which are used in the [Configuration.colorMode](../ohos-app-ability-configuration-environment-variables/document.md#configuration) field. You can use these predefined enumerated values to set or obtain the dark/light color mode of the system or application.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityBase

| Name | Value | Description |
| :-- | :-- | :-- |
| COLOR\_MODE\_NOT\_SET | \-1 | Unspecified color mode. |
| COLOR\_MODE\_DARK | 0 | Dark mode. |
| COLOR\_MODE\_LIGHT | 1 | Light mode. |

#### Direction

Enumerates the screen directions, which are used in the [Configuration.direction](../ohos-app-ability-configuration-environment-variables/document.md#configuration) field. You can use these predefined enumerated values to set or obtain the screen direction of the system or application.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityBase

| Name | Value | Description |
| :-- | :-- | :-- |
| DIRECTION\_NOT\_SET | \-1 | Unspecified direction. |
| DIRECTION\_VERTICAL | 0 | Vertical direction. |
| DIRECTION\_HORIZONTAL | 1 | Horizontal direction. |

#### ScreenDensity

Enumerates the pixel densities of the screen, which are used in the [Configuration.screenDensity](../ohos-app-ability-configuration-environment-variables/document.md#configuration) field. You can use these predefined enumerated values to set or obtain the pixel density of the screen.

The font size is positively correlated with the screen pixel density. By monitoring changes in the screen pixel density, you can detect adjustments in the font size. Typically, for the same physical size, the higher the screen pixel density, the larger the font display effect.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityBase

| Name | Value | Description |
| :-- | :-- | :-- |
| SCREEN\_DENSITY\_NOT\_SET | 0 | The screen pixel density is not set. |
| SCREEN\_DENSITY\_SDPI | 120 | The pixel density of the screen is 'SDPI'. |
| SCREEN\_DENSITY\_MDPI | 160 | The pixel density of the screen is 'MDPI'. |
| SCREEN\_DENSITY\_LDPI | 240 | The pixel density of the screen is 'LDPI'. |
| SCREEN\_DENSITY\_XLDPI | 320 | The pixel density of the screen is 'XLDPI'. |
| SCREEN\_DENSITY\_XXLDPI | 480 | The pixel density of the screen is 'XXLDPI'. |
| SCREEN\_DENSITY\_XXXLDPI | 640 | The pixel density of the screen is 'XXXLDPI'. |
