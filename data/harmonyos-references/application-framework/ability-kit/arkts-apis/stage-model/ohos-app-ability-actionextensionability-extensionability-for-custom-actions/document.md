# @ohos.app.ability.ActionExtensionAbility (ExtensionAbility for Custom Actions)

The ActionExtensionAbility module provides a template for you to implement custom actions. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

By implementing ActionExtensionAbility, you can provide content viewing and processing functionalities for other applications. For example, you can use ActionExtensionAbility to implement a text translation feature. Other applications can then call this ActionExtensionAbility to process content that requires translation and obtain the translated result.

For details about the inheritance relationship of each ability, see [Inheritance Relationship](../ohos-app-ability-ability-ability-base-class/document.md#ability-inheritance-relationship).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/bUfqs-f3TmqZkHtqCrjiJA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8A1C872192B29E9E0659EA87F39D944FCEC464F5A7CEEB4225FF12E117B8C662)

The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { ActionExtensionAbility } from '@kit.AbilityKit';

#### ActionExtensionAbility

The ActionExtensionAbility module provides a template for you to implement custom actions. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

ActionExtensionAbility is mainly designed to handle content viewing and interaction within the host application. For example, you can add a bookmark, translate the selected text into another language, or edit an image on the current page.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore
