# @ohos.app.ability.EmbeddedUIExtensionAbility (ExtensionAbility for Cross-Process UI Embedding)

EmbeddedUIExtensionAbility is a component that enables cross-process UI embedding. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

You can implement this class to add cross-process UI embedding capabilities to your applications. A typical use case is embedding a UI, provided by the application's own EmbeddedUIExtensionAbility, into a [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) page using an [EmbeddedComponent](../../../../arkui/arkts-components/rendering-drawing/embeddedcomponent/document.md).

For details about the inheritance relationship of each ability, see [Inheritance Relationship](../ohos-app-ability-ability-ability-base-class/document.md#ability-inheritance-relationship).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/GBU3Y5uhSt-NpZUwU8ngyw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=84BE54DCEC8D2B284A8628C48817B4EF75A6575C0A8BE5A555A44BE51C5D6A7F)

The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { EmbeddedUIExtensionAbility } from '@kit.AbilityKit';

#### EmbeddedUIExtensionAbility

EmbeddedUIExtensionAbility is a component that enables cross-process UI embedding. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

Currently, an EmbeddedUIExtensionAbility instance can be started only by a UIAbility that belongs to the same application.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Device behavior differences**: This API can be properly called on PCs/2-in-1 devices and tablets. It is unavailable on other devices.
