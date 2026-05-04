# Requesting User Authorization for the Second Time

If an application [requests user authorization](../requesting-user-authorization/document.md) via a dialog box using [requestPermissionsFromUser()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-abilityaccessctrl#requestpermissionsfromuser9) and the user denies it, the application cannot show the same dialog box again with this API. The user needs to manually grant the permission in **Settings**.

The path in **Settings** is as follows:

-   Path 1: **Settings** > **Privacy & security** > Permission type (such as **Location**) > App
-   Path 2: **Settings** > **Apps & services** > App or service

Alternatively, start the permission settings dialog box by using [requestPermissionOnSetting()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-abilityaccessctrl#requestpermissiononsetting12) and guide the user to grant the permission.

**Figure 1** Requesting user authorization for the second time

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Z88Yw_i-SsqZDSFcnWk6BA/en-us_image_0000002568684793.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061958Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDCB57142DEF3588319003DE1C54FB242CC9752BF074F64A0AB9B458E7AE6E05)

The following sample code shows how to open the dialog box again to request ohos.permission.APPROXIMATELY\_LOCATION.

import { abilityAccessCtrl, Context, common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ···
          let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
          let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
          atManager.requestPermissionOnSetting(context, \['ohos.permission.APPROXIMATELY\_LOCATION'\]).then((data: Array<abilityAccessCtrl.GrantStatus>) => {
            console.info(\`requestPermissionOnSetting success, result: ${data}\`);
          }).catch((err: BusinessError) => {
            console.error(\`requestPermissionOnSetting fail, code: ${err.code}, message: ${err.message}\`);
          });
