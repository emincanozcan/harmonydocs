# @ohos.app.ability.ShareExtensionAbility (ExtensionAbility for Share Detail Page Integration)

ShareExtensionAbility provides extended capabilities for integrating a share details page. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

By implementing ShareExtensionAbility, you can process content shared from other applications. For example, you could use ShareExtensionAbility to implement the text sharing feature. When a user initiates a share action in another application, your application will appear as an option in the system share panel. Upon selection, the system activates your application to process the content and display the share detail page.

For details about the inheritance relationship of each ability, see [Inheritance Relationship](../ohos-app-ability-ability-ability-base-class/document.md#ability-inheritance-relationship).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/mlefMxkIQr680npOuogl3Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B82948E99CD84CD1EEB0F93DEF182D1403257B3B942DF2A5D4298B440EADD30B)

The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { ShareExtensionAbility } from '@kit.AbilityKit';

#### ShareExtensionAbility

ShareExtensionAbility provides extended capabilities for integrating share details pages. It inherits from [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md).

This module allows you to create share detail pages that can receive shared content, and it places the application entry in the recommended applications area on the system share panel.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core
