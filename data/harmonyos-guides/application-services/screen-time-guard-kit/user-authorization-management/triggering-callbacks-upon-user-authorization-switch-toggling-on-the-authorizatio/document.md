# Triggering Callbacks upon User Authorization Switch Toggling on the Authorization List Page of Digital Balance

#### Use Cases

When a user grants or revokes app authorization by toggling on or off the switch on the authorization list page of Digital Balance (**Settings** > **Digital Balance** > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/TqK6IZXRRIiDtNWhKd6XzA/en-us_image_0000002523400721.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062120Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A8921789FD87F72CA43DA8F6A3BCDD4A8578A908CB1FDCA6F2C5A5A43BEDFC1F "Click to enlarge") at the upper right corner > **Apps with access to Digital Balance**), the **onUserAuthSwitchOn** or **onUserAuthSwitchOff** callback in **TimeGuardExtensionAbility** will be executed for specific logic. If the Digital Balance password has been set, the password needs to be entered to revoke app authorization on this page.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/VbX8ecv7Q-SMREQ8yUe_RQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062120Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FFDCADCD1C05087EC530D0599B154FF15558FB57FF031A0EA956F7CA56B7AC02)

The **onUserAuthSwitchOn** and **onUserAuthSwitchOff** callbacks will not be triggered when your app calls Screen Time Guard Kit APIs for requesting or revoking user authorization. They are triggered only when the app authorization switch is toggled on or off on the authorization list page of Digital Balance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/xpFGogKhTNCLuBKBh_SSXA/en-us_image_0000002471465320.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062120Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0BC34D1460655EE091D34CEB99FE26DA030333A21DD7ACC7778EE9F7CAA8EE25 "Click to enlarge")

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Wkzur37VRi-Hi8CyIveWJw/en-us_image_0000002471465322.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062120Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9A1D7C19F98624B27A8BCCDDBB41743D0A77B238FCA7DB0C9E899C41AFBDE5D2)

The process is as follows (using toggling off the user authorization switch as an example):

1\. Your app inherits from **TimeGuardExtensionAbility** and implements the **onUserAuthSwitchOn** and **onUserAuthSwitchOff** methods to listen to the user authorization status.

2\. When a user toggles off the user authorization switch on the authorization list page of Digital Balance, the **extension** process is started to execute the **onUserAuthSwitchOff** callback in **TimeGuardExtensionAbility**.

3\. The app can execute specific logic in the **onUserAuthSwitchOff** callback.

#### API Description

The table below lists the key APIs for triggering callbacks upon user authorization switch toggling. For details about the APIs, please refer to the [ArkTS APIs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/screentimeguard-arkts).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[onUserAuthSwitchOn](https://developer.huawei.com/consumer/en/doc/harmonyos-references/screentimeguard-timeguardextensionability#section79218378490)(): Promise<void>

 | 

Executes specific logic when a user grants authorization.

 |
| 

[onUserAuthSwitchOff](https://developer.huawei.com/consumer/en/doc/harmonyos-references/screentimeguard-timeguardextensionability#section1557391615112)(): Promise<void>

 | 

Executes specific logic when a user revokes authorization.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/mOqNp3TkTQ-JOErdddK-BQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062120Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=136BC8FD20F122D1969CFD98FB8A1D806AB5FED430A472F10C101D249B622F92)

1\. **TimeGuardExtensionAbility** and the app run in different processes but share the same sandbox.

2\. Data cannot be directly transferred between **TimeGuardExtensionAbility** and the app. To transfer data between them, you can use data persistence methods such as the [user preferences](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-data-preferences) or [database](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-data-relationalstore). You can also use the [common event manager module](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-commoneventmanager) for data transfer.

#### Development Procedure

1\. Import required modules.

import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

2\. Inherit from **TimeGuardExtensionAbility** and override the **onUserAuthSwitchOn** and **onUserAuthSwitchOff** callbacks.

export default class EntryAbility extends TimeGuardExtensionAbility {
  async onUserAuthSwitchOn(): Promise<void> {
    hilog.info(0x0000, 'EntryAbility', 'test --- onUserAuthSwitchOn');
  }

  async onUserAuthSwitchOff(): Promise<void> {
    hilog.info(0x0000, 'EntryAbility', 'test --- onUserAuthSwitchOff');
  }
}

3\. Add the following code about the **extensionAbilities** node in the **module.json5** file of the **entry** module in your project:

"extensionAbilities": \[{
  "name": "EntryAbility",
  "type": "screenTimeGuard",
  "srcEntry": "./ets/entryability/EntryAbility.ets",
  "exported": false,
  "skills": \[{
	"actions": \["action.ohos.timeGuard.listener"\]
  }\]
}\],
