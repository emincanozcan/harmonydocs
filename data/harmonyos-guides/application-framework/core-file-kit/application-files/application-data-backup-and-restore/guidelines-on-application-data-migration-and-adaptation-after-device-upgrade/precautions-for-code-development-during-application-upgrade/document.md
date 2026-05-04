# Precautions for Code Development During Application Upgrade

#### Distinguishing the Upgrade and Clone Scenarios

You can override the **onRestoreEx** method in **BackupExtensionAbility** and use the reserved field **restoreInfo** to distinguish the upgrade scenario from the clone scenario. For details about how to use the **onRestoreEx** method, see [BackupExtensionAbility API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references-V5/js-apis-application-backupextensionability-V5#backupextensionability).

The sample code is as follows:

import { BackupExtensionAbility, BundleVersion } from '@kit.CoreFileKit';

const TAG = \`BackupExtensionAbility\`;

interface ErrorInfo {
  type: string,
  errorCode: number,
  errorInfo: string
}

interface DetailInfo {
    type: string,
    detail: string
}

export default class EntryBackupAbility extends BackupExtensionAbility {
  async onBackup() {
    console.log(TAG, 'onBackup ok');
  }

  async onRestoreEx(bundleVersion: BundleVersion, restoreInfo: string): Promise<string> {
    console.log(TAG, \`onRestoreEx ok ${JSON.stringify(bundleVersion)}\`);
    let errorInfo: ErrorInfo = {
      type: "ErrorInfo",
      errorCode: 0,
      errorInfo: "app diy error info"
    }
    if (bundleVersion.name.startsWith("0.0.0.0")){
      // Implement application data processing after the device is upgraded from HarmonyOS 4.x to HarmonyOS NEXT.
      // If asynchronous operations are involved, perform synchronous waiting.
      console.log(TAG, \`HarmonyOS to HarmonyOS NEXT scenario\`);

      // If no differentiated data processing is required in the upgrade scenario and clone scenario, skip this step.
      if (this.IsOtaScenario(restoreInfo)) {
        // Implement data processing specific to the scenario where the device is upgraded from HarmonyOS 4.x to HarmonyOS NEXT. If no special handling is required, skip this step.
        console.log(TAG, \`Ota Scenario\`)
      } else {
        // Implement data processing specific to the scenario where the data is cloned from HarmonyOS 4.x to HarmonyOS NEXT during device upgrade. If no special handling is required, skip this step.
        console.log(TAG, \`Clone Scenario\`)
      }
    } else {
      // Implement data processing after migration between HarmonyOS NEXT devices. If no special handling is required, leave empty as a stub implementation.
      // If asynchronous operations are involved, perform synchronous waiting.
      console.log(TAG, \`Other scenario\`);
    }
    return JSON.stringify(errorInfo);
  }

  /\*\*
   \* Check whether it is an upgrade scenario.
   \* @param restoreInfo Parameter to be passed in the restore process. This field is reserved.
   \* @returns If it is an upgrade scenario, true is returned. Otherwise, false is returned.
   \*/
  IsOtaScenario(restoreInfo: string): boolean {
    let details:Array<DetailInfo> = JSON.parse(restoreInfo);
    return details.some((detailInfo) => {
      // Condition for determining whether to upgrade the device from HarmonyOS 4.x to HarmonyOS NEXT/5.0.x.
      return detailInfo.type == 'isSameDevice' && detailInfo.detail == 'true';
    });
  }
}

#### Public Directory File URI Inheritance

## Scenario Description

When an application runs in HarmonyOS 3.1 Release API 9 or an earlier version, you can record the URI or path of a file in the public media library for subsequent file access. After a device is upgraded from HarmonyOS to HarmonyOS NEXT, files in the public media library are migrated to the new location and directly inherited. The old URI or path recorded by the application cannot be used.

To solve this problem, the system provides the public directory file inheritance solution for data migration, which allows the application to convert the recorded URI or path of the HarmonyOS public media library file to the corresponding HarmonyOS NEXT public media library file URI or path and return the corresponding file type. When an application needs to access a file in the public media library in HarmonyOS NEXT, the converted URI or path of the HarmonyOS NEXT public media library file can be used to perform authorized access through the public media library API provided by HarmonyOS NEXT.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/ThqIJBqTQfCydycWzQ9yDw/en-us_image_0000002529714121.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=758FD6712982FCCDAFE998B9A352AA79F04A4693EDF21A8CE52B624B4C0645C7 "Click to enlarge")

## Code Implementation

The application calls the [convertFileUris()](https://developer.huawei.com/consumer/en/doc/harmonyos-references-V14/scenario-fusion-fileuriresult-V14#section1272664195920) API of Scenario Fusion Kit to convert the recorded URI or path of the HarmonyOS public media library file into a URI or path that can be accessed by HarmonyOS NEXT and obtain the corresponding file type. For details about the media file type, see [Inheriting Media File Access Permissions After Device Upgrade](../../../../../../media/media-library-kit/inheriting-media-file-access-permissions-after-device-upgrade/document.md). For other types of files, call [basic file operation APIs](../../../application-file-access-and-management/accessing-application-files-arkts/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/P16fitQdRAeLXARpB9jyuA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D816D56BEDF5EF8095FC0FE1E671C68EA26992F721D6F6AB5DB34FFBBB1D9D0D)

During data migration, you can use this API to convert the URI or path of the HarmonyOS public media library file to the corresponding URI or path of the HarmonyOS NEXT public media library file and save the file URL or path for future use.

import { fileUriService } from '@kit.ScenarioFusionKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
try {
  let sourceFileUris: Array<string> =
    \['100','content://media/external/files/10', '/storage/emulated/0/Pictures/test.gif',
      '/storage/emulated/0/Android/media/com.test/test.mp4'\];
  fileUriService.convertFileUris(sourceFileUris).then(result => {
    hilog.info(0x0000, 'testTag', 'succeeded in converting file uris');
    result.forEach(data => {
      let sourceUri: string = data.sourceUri;
      let targetUri: string = data.targetUri;
      let targetType: fileUriService.TargetType = data.targetType;
    })
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'testTag', 'Promise error: %{public}d %{public}s', error.code, error.message);
  });
} catch (error) {
  hilog.error(0x0000, 'testTag', 'failReason: %{public}d %{public}s', error.code, error.message);
}
