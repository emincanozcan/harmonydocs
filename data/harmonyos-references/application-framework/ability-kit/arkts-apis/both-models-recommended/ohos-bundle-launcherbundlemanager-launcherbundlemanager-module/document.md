# @ohos.bundle.launcherBundleManager (launcherBundleManager Module)

The module providers APIs for launcher applications (applications with icons on the home screen) to obtain the [launcher ability information](../../dependent-elements-and-definitions/bundlemanager/launcherabilityinfo/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ocWjKe-nTsKxmxwmX_apzA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062208Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C7F1EE3CB505FB6BC2A651D497C00E02DA16CBACA560FFDFCB43CD39697AD2C1)

The initial APIs of this module are supported since API version 18. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { launcherBundleManager } from '@kit.AbilityKit';

#### launcherBundleManager.getLauncherAbilityInfoSync

getLauncherAbilityInfoSync(bundleName: string, userId: number) : Array<[LauncherAbilityInfo](../../dependent-elements-and-definitions/bundlemanager/launcherabilityinfo/document.md)\>

Obtains the launcher ability information based on the given bundle name and user ID. This API uses an asynchronous callback to return the result.

**Required permissions**: ohos.permission.GET\_BUNDLE\_INFO\_PRIVILEGED

**System capability**: SystemCapability.BundleManager.BundleFramework.Launcher

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| bundleName | string | Yes | Bundle name. |
| userId | number | Yes | User ID, which can be obtained by calling [getOsAccountLocalId](../../../../../system/basic-functions/basic-services-kit/arkts-apis/account-management/ohos-account-osaccount-system-account-management/document.md#getosaccountlocalid9). |

**Returns**

| Type | Description |
| :-- | :-- |
| Array<[LauncherAbilityInfo](../../dependent-elements-and-definitions/bundlemanager/launcherabilityinfo/document.md)\> | Array of the LauncherAbilityInfo objects obtained. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Bundle Error Codes](../../../error-codes/bundle-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Verify permission denied. |
| 801 | Capability not support. |
| 17700001 | The specified bundle name is not found. |
| 17700004 | The specified user ID is not found. |

**Example**

import { launcherBundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let data = launcherBundleManager.getLauncherAbilityInfoSync("com.example.demo", 100);
  console.info("data is " + JSON.stringify(data));
} catch (errData) {
  let code = (errData as BusinessError).code;
  let message = (errData as BusinessError).message;
  console.error(\`errData is errCode:${code}  message:${message}\`);
}

#### LauncherAbilityInfo

type LauncherAbilityInfo = \_LauncherAbilityInfo

Defines the information about the launcher ability.

**System capability**: SystemCapability.BundleManager.BundleFramework.Launcher

| Type | Description |
| :-- | :-- |
| [\_LauncherAbilityInfo](../../dependent-elements-and-definitions/bundlemanager/launcherabilityinfo/document.md) | Ability information of the home screen application. |

#### ShortcutInfo20+

type ShortcutInfo = \_ShortcutInfo

Defines the shortcut information defined in the [module.json5](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file#shortcuts) file of the application.

**System capability**: SystemCapability.BundleManager.BundleFramework.Launcher

| Type | Description |
| :-- | :-- |
| [\_ShortcutInfo](../../dependent-elements-and-definitions/bundlemanager/shortcutinfo/document.md#shortcutinfo-1) | Shortcut information defined in the **module.json5** file. |

#### ShortcutWant20+

type ShortcutWant = \_ShortcutWant

Defines the target [wants](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file#wants) defined in the shortcut configuration.

**System capability**: SystemCapability.BundleManager.BundleFramework.Launcher

| Type | Description |
| :-- | :-- |
| [\_ShortcutWant](../../dependent-elements-and-definitions/bundlemanager/shortcutinfo/document.md#shortcutwant) | Target [wants](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file#wants) defined in the shortcut configuration. |

#### ParameterItem20+

type ParameterItem = \_ParameterItem

Defines the custom data in the shortcut configuration.

**System capability**: SystemCapability.BundleManager.BundleFramework.Launcher

| Type | Description |
| :-- | :-- |
| [\_ParameterItem](../../dependent-elements-and-definitions/bundlemanager/shortcutinfo/document.md#parameteritem) | Custom data in the shortcut configuration. |
