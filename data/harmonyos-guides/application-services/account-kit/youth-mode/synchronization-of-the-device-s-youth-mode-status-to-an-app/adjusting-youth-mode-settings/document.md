# Adjusting Youth Mode Settings

#### Use Case

The youth mode on a device is enabled and an app synchronizes the device's youth mode status. In this case, a user wants to adjust youth mode settings such as content preferences and usage duration. The adjustments can be made only after the parental control password is verified.

The app calls the [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) API for verifying the parental control password.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/zEex8NjXS-6ghRtZrfDtpQ/en-us_image_0000002497063286.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74008396243D0CF5F964814D0EAD3BB047A0882B65464331F625F1CCE804D628 "Click to enlarge")

The process is as follows:

1.  When the user launches your app, the app subscribes to [youth mode–related common events](#section1946694511408) to detect changes in the device's youth mode status. The app calls [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode information.
2.  When the device's youth mode is enabled and the user wants to adjust youth mode settings, the app calls [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) to verify the parental control password. Upon a successful verification, youth mode settings can be adjusted.

#### API Description

The table below lists the APIs for verifying the parental control password. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection).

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/iAOuxroBQTKIRE6Jk402VA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0ADB75FDF52767DD42BF36D4F937FD4CABDF31AFC407AA7733B3E828E5816CE)

1.  The [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) API must be called within the lifecycle of a page or custom component. A prerequisite for calling this API is that the youth mode is enabled. Calling this API when the youth mode is not enabled will result in error code [1009900002](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-error-code#section5166694516).
2.  When the youth mode is enabled, USB debugging on the device will be disabled. You can re-enable this function as follows: (1) Go to **Settings** > **System & updates** > **Developer options**; (2) Tap **USB debugging**; (3) Enter the parental control password as prompted. USB debugging will be enabled once the password verification is successful.
3.  After USB debugging is enabled, if you find that the hilog in DevEco Studio is not restored to the state before the unavailability of USB debugging, run the **hdc shell hilog -G 16M** command to expand the hilog buffer. If the hilog still cannot be completely displayed, you can view the hilog locally. To learn more, please refer to [hilog](../../../../../system/debugging-tools/performance-analysis-kit/command-line-tools/hilog/document.md).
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/3zuu71VRSJCJIBGNMSiuBg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5387AB9AD05EB45FDE17525546E304616CE0DC45A074C00DBD8E92C187E440DA)

The event that the device's youth mode is enabled is triggered in the following scenarios:

A user voluntarily enables the device's youth mode. (Enabling the youth mode from the control panel is unsupported on PCs/2-in-1 devices.)

#### Prerequisites

Configure signing information in automatic signing mode by referring to [Configuring Signing Information and Fingerprint](../../../getting-started/configuring-signing-information-and-fingerprint/document.md). Note that this API does not require configuration of the public key fingerprint or client ID, and it does not require any additional scope or permission either.

#### Development Procedure

1.  Import the [minorsProtection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection) module and related common modules.
    
    import { minorsProtection } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Subscribe to the event that the device's youth mode is enabled or disabled and obtain the device's youth mode status and age group information by referring to [here](../following-the-device-s-youth-mode-status/document.md#section16968154617316).
3.  For adjusting youth mode settings within the app, it calls [verifyMinorsProtectionCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section145101029104312) to verify the parental control password. The adjustments are allowed only after the verification is successful.
    
    if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
      try {
        if (minorsProtection.supportMinorsMode()) {
          // The following provides only code snippets. Use it in the custom component instance to obtain the **UIContext** object as the input parameter of the function.
          minorsProtection.verifyMinorsProtectionCredential(this.getUIContext().getHostContext())
            .then((result: boolean) => {
              hilog.info(0x0000, 'testTag', \`Succeeded in getting verify result is: ${result.valueOf()}\`);
              // Check whether the password verification is successful and execute the subsequent process accordingly.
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
