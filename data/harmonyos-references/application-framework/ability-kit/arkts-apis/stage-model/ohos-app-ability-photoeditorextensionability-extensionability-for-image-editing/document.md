# @ohos.app.ability.PhotoEditorExtensionAbility (ExtensionAbility for Image Editing)

The PhotoEditorExtensionAbility enables your application to provide an image editing page for applications that do not have the image editing capability. It inherits from the [ExtensionAbility](../ohos-app-ability-extensionability-extensionability-base-class/document.md). After an application uses [startAbilityByType](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#startability) to start a vertical domain panel with available image editing applications that have implemented the PhotoEditorExtensionAbility, the user can select one of the applications on the panel to display an image editing page.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/bxkAuqeoQhG7SAlcBZVkuQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CA6E025343A73DDF00002B9CE352BBC7096D1DFC0EE41984A844CD9EA941FD17)

The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Implementation Effect

The figure below shows an example of an image editing page implemented using the PhotoEditorExtensionAbility. The layout and features of this page can be fully customized to meet specific needs.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/r36K4gIpRHCe3B6jj5QL9g/en-us_image_0000002537765310.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99810E6B075450624D6DBB6EDF21DF9815D5916BCB4B61858E044BBD39C7C2B5)

#### Modules to Import

import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

#### PhotoEditorExtensionAbility

#### \[h2\]Properties

**System capability**: SystemCapability.Ability.AppExtension.PhotoEditorExtension

| Name | Type | Read Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| context | [PhotoEditorExtensionContext](../../dependent-elements-and-definitions/application/photoeditorextensioncontext/document.md) | No | No | Context of the PhotoEditorExtensionAbility. It provides the capability of saving images. |

#### \[h2\]onCreate

onCreate(): void

Called when a PhotoEditorExtensionAbility instance is created. Within this callback, you can execute initialization logic within this callback.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AppExtension.PhotoEditorExtension

**Example**

import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';

export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  onCreate() {
    console.info(TAG, \`onCreate\`);
  }
}

#### \[h2\]onStartContentEditing

onStartContentEditing(uri: string, want: Want, session: UIExtensionContentSession): void

Called when a UIExtensionContentSession instance (an image editing page) is created for this PhotoEditorExtensionAbility. Within this callback, you can read the original image and load the page.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AppExtension.PhotoEditorExtension

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| uri | string | Yes | [URI](../../../../core-file-kit/arkts-apis/ohos-file-fileuri-file-uri/document.md) of the image to edit. The format is file://<bundleName>/<sandboxPath>. |
| want | [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Want information, including the ability name and bundle name, of the PhotoEditorExtensionAbility. |
| session | [UIExtensionContentSession](../ohos-app-ability-uiextensioncontentsession-uiextensionability-ui-operation-class/document.md) | Yes | UI content information related to the PhotoEditorExtensionAbility. |

**Example**

import { PhotoEditorExtensionAbility, Want, UIExtensionContentSession } from '@kit.AbilityKit';

const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';

export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  onStartContentEditing(uri: string, want: Want, session: UIExtensionContentSession) {
    console.info(TAG, \`onStartContentEditing want: ${JSON.stringify(want)}, uri: ${uri}\`);
  }
}

#### \[h2\]onForeground

onForeground(): void

Called when this PhotoEditorExtensionAbility transitions from the background to the foreground.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Example**

import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';

export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  onForeground() {
    console.info(TAG, \`onForeground\`);
  }
}

#### \[h2\]onBackground

onBackground(): void

Called when this PhotoEditorExtensionAbility transitions from the foreground to the background.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Example**

import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';

export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  onBackground() {
    console.info(TAG, \`onBackground\`);
  }
}

#### \[h2\]onDestroy

onDestroy(): void | Promise<void>

Called when this PhotoEditorExtensionAbility is destroyed. Within this callback, you can clear resources. This API returns the result synchronously or uses a promise to return the result.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.AppExtension.PhotoEditorExtension

**Return value**

| Type | Description |
| :-- | :-- |
| void | Promise<void> | No return value or a Promise object that returns no value. |

**Example**

-   A synchronous callback example is as follows:
    
    import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';
    
    const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';
    
    export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
      onDestroy() {
        console.info(TAG, \`onDestroy\`);
        // Call the synchronous function.
      }
    }
    
-   A promise asynchronous callback example is as follows:
    
    import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';
    
    const TAG: string = '\[testTag\] ExamplePhotoEditorAbility';
    
    export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
      async onDestroy() {
        console.info(TAG, \`onDestroy\`);
        // Call the asynchronous function.
      }
    }
