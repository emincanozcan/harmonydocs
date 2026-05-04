# (Recommended) Disabling the App's Youth Mode

#### Use Case

While the device's youth mode is enabled, users want to separately disable the app's youth mode, with the device's youth mode remaining turned on.

To separately disable the app's youth mode, the app calls the [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) API for parent identity verification. Once the verification is successful, the app's youth mode will be disabled.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/nylFC47jTf-OFFqk827ycQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=487A246D795EDB20B7E308180F0D756472E56748A893412E65280DD6448AEC33)

Compared with disabling the device's youth mode, separately disabling the app's youth mode is recommended and easier to operate. The operation of separately disabling the app's youth mode needs to be recorded on the app side, such as through **userTurnOffFlag**, to facilitate subsequent possible synchronizations with the device's youth mode status. When the app is restarted:

1.  If the value of **userTurnOffFlag** is **True**, the app should keep the youth mode disabled.
2.  If the value of **userTurnOffFlag** is **False**, the app should synchronize the youth mode status with the device's.

It is recommended that your app show a prompt telling users that only the app's youth mode is disabled and the device's youth mode is still enabled.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/JjQsTdlrSQuQlinvD-j7XQ/en-us_image_0000002497063320.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A2A7475D1A8040C4B80C1BF5D9764B0FC580CEFF4946D3355A32CEB5BB626191)

The process is as follows:

1.  When the user launches your app, the app subscribes to [youth mode–related common events](#section1946694511408) to detect changes in the device's youth mode status. The app calls [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode information. When detecting that the youth mode is not enabled, set the manually disabling flag to **false**.
2.  When the device's youth mode is enabled and the user wants to disable the app's youth mode, the app calls [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) to verify the parental control password. Once the verification is successful, the app's youth mode will be disabled and the flag of separately disabling the app's youth mode is set to **true**.

#### API Description

The table below lists the APIs for disabling the app's youth mode. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217)(): [MinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section3551104714566)

 | 

Obtains the device's youth mode status and age group information in synchronous mode.

 |
| 

[getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131)(): Promise<[MinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section3551104714566)\>

 | 

Obtains the device's youth mode status and age group information in asynchronous mode.

 |
| 

[verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312)(context: [common.Context](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-common#context)): Promise<boolean>

 | 

Shows the screen for verifying the parental control password in youth mode.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/oUZErTVXS6irVSK7qNukmg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8F1AB46D697C95F132AB89D9DD4C776A41760D9445E5D8D0FA1C20ADDB964963)

1.  The [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) API must be called within the lifecycle of a page or custom component. A prerequisite for calling this API is that the youth mode is enabled. Calling this API when the youth mode is not enabled will result in error code [1009900002](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-error-code#section5166694516).
2.  When the youth mode is enabled, USB debugging on the device will be disabled. You can re-enable this function as follows: (1) Go to **Settings** > **System & updates** > **Developer options**; (2) Tap **USB debugging**; (3) Enter the parental control password as prompted. USB debugging will be enabled once the password verification is successful.
3.  After USB debugging is enabled, if you find that the hilog in DevEco Studio is not restored to the state before the unavailability of USB debugging, run the **hdc shell hilog -G 16M** command to expand the hilog buffer. If the hilog still cannot be completely displayed, you can view the hilog locally. To learn more, please refer to [hilog](../../../../../../system/debugging-tools/performance-analysis-kit/command-line-tools/hilog/document.md).
4.  If your app needs to frequently use the youth mode status or age group information, you are advised to cache the obtained result and subscribe to [youth mode–related common events](#section1946694511408) to update the youth mode status or age group. This avoids repeated API calls that result in longer latency.
5.  When the device is powered on but still locked, if you call the [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) API, **false** will be returned.

#### Event Description

The table below lists events sent when the youth mode is enabled or disabled.

| 
Event

 | 

Value

 | 

Description

 |
| :-- | :-- | :-- |
| 

[COMMON\_EVENT\_MINORSMODE\_ON](https://developer.huawei.com/consumer/en/doc/harmonyos-references/commoneventmanager-definitions#common_event_minorsmode_on12)

 | 

usual.event.MINORSMODE\_ON

 | 

The device's youth mode is enabled.

 |
| 

[COMMON\_EVENT\_MINORSMODE\_OFF](https://developer.huawei.com/consumer/en/doc/harmonyos-references/commoneventmanager-definitions#common_event_minorsmode_off12)

 | 

usual.event.MINORSMODE\_OFF

 | 

The device's youth mode is disabled.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/SOVoK2GOQfevscX_Qbe85Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=98036BA0C109748CC8E196032856CC8AF60016FD3F52311EAE349271A3905908)

The event that the device's youth mode is enabled is triggered in the following scenarios:

A user voluntarily enables the device's youth mode. (Enabling the youth mode from the control panel is unsupported on PCs/2-in-1 devices.)

#### Prerequisites

Configure signing information in automatic signing mode by referring to [Configuring Signing Information and Fingerprint](../../../../getting-started/configuring-signing-information-and-fingerprint/document.md). Note that this API does not require configuration of the public key fingerprint or client ID, and it does not require any additional scope or permission either.

#### Development Procedure

1.  Import the [minorsProtection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection) module and related common modules.
    
    import { minorsProtection } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Subscribe to the event that the device's youth mode is enabled or disabled and obtain the device's youth mode status and age group information by referring to [here](../../following-the-device-s-youth-mode-status/document.md#section16968154617316). When the query result is that the device's youth mode is disabled or the device's-youth-mode-off event is received, set the flag of separately disabling the app's youth mode to **false**.
3.  For separately disabling the app's youth mode, it calls [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) to verify the parental control password. Once the verification is successful, the app's youth mode will be disabled and the flag of separately disabling the app's youth mode is set to **true**.
    
    if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
      try {
        if (minorsProtection.supportMinorsMode()) {
          // The following provides only code snippets. Use it in the custom component instance to obtain the **UIContext** object as the input parameter of the function.
          minorsProtection.verifyMinorsProtectionCredential(this.getUIContext().getHostContext())
            .then((result: boolean) => {
              hilog.info(0x0000, 'testTag', \`Succeeded in getting verify result is: ${result.valueOf()}\`);
              // Get the verification result and determine the subsequent execution according to the result. Once the verification is successful, the app's youth mode will be disabled and the flag of separately disabling the app's youth mode is set to **true**. This flag needs to be cached.
            })
            .catch((error: BusinessError<Object>) => {
              dealVerifyAllError(error);
            });
        } else {
          hilog.info(0x0000, 'testTag',
            'The current device environment does not support the youth mode, please check the current device environment.');
        }
      } catch (error) {
        hilog.error(0x0000, 'testTag',
          \`Failed to invoke supportMinorsMode. errCode: ${error.code}, errMessage: ${error.message}\`);
      }
    } else {
      hilog.info(0x0000, 'testTag',
        'The current device does not support the invoking of the verifyMinorsProtectionCredential interface.');
    }
    
    function dealVerifyAllError(error: BusinessError<Object>): void {
      hilog.error(0x0000, 'testTag', \`Failed to verify. Code: ${error.code}, message: ${error.message}\`);
    }
