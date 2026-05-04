# Enabling the Youth Mode Within an App

#### Use Case

Implement a prompt that guides users to enable the device's youth mode. If the device's youth mode is not enabled, users can enable it directly from within the app.

The app can call the [leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396) API for guiding users to enable the device's youth mode and set a parental control password.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Qb-Ms5RgTWqz0FTTaFjTmg/en-us_image_0000002497063304.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B96EC30D349FDBFEE6BD14F506FE188715A64913FA3085BDB92122D2A900713 "Click to enlarge")

The process is as follows:

1.  When the user launches your app, the app subscribes to [youth mode–related common events](#section898713819111) to detect changes in the device's youth mode status.
2.  The app calls [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode status. If the device's youth mode is disabled, the app calls [leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396) to guide the user to enable it and then enables its own youth mode after receiving a notification that the device's youth mode has been enabled. If the API call result tells that the device's youth mode is already enabled, the app will directly enable its own youth mode.

#### API Description

The table below lists the APIs for enabling the youth mode within your app. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection).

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

[leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396)(context: [common.Context](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-common#context)): Promise<void>

 | 

Guides users to enable the device's youth mode.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/cRaH80KFQCmC__67U60ZWA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=485D823863F5D3891D20364B9DD617F5594399C64D01DF2BBF94ECE7431224DF)

1.  Calling [leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396) to guide users to enable the youth mode is available only for HUAWEI IDs in the Chinese mainland. If a HUAWEI ID outside of the Chinese mainland is used, error code [1009900007](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-error-code#section2076682413462) will be returned.
2.  The [leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396) API must be called within the lifecycle of a page or custom component.
3.  When the youth mode is enabled, USB debugging on the device will be disabled. You can re-enable this function as follows: (1) Go to **Settings** > **System & updates** > **Developer options**; (2) Tap **USB debugging**; (3) Enter the parental control password as prompted. USB debugging will be enabled once the password verification is successful.
4.  After USB debugging is enabled, if you find that the hilog in DevEco Studio is not restored to the state before the unavailability of USB debugging, run the **hdc shell hilog -G 16M** command to expand the hilog buffer. If the hilog still cannot be completely displayed, you can view the hilog locally. To learn more, please refer to [hilog](../../../../../system/debugging-tools/performance-analysis-kit/command-line-tools/hilog/document.md).
5.  When your app calls the API for enabling or disabling the youth mode, if the app needs to display a toast message or pop-up to notify the user that the device's youth mode has been enabled or disabled, the toast message or pop-up must be displayed through the **then** method of the API after its call is complete; otherwise, the toast message or pop-up may fail to be displayed because the system page is not completely closed.
6.  If your app needs to frequently use the youth mode status or age group information, you are advised to cache the obtained result and subscribe to [youth mode–related common events](#section898713819111) to update the youth mode status or age group. This avoids repeated API calls that result in longer latency.
7.  When the device is powered on but still locked, if you call the [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) API, **false** will be returned.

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/G_OHWSWiSe2dxxE85fRriQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C732669AED7BCF6AB06B294490B01E659549FAB915BFE9FDAB6D00D2048A0AD4)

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
3.  When the device's youth mode is not enabled and the user wants to enable the app's youth mode, the app needs to call [leadToTurnOnMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section198884228396) to guide the user step by step. After the device's youth mode is enabled, the app receives the relevant event. You can call [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the age group information and show age-appropriate content. For the procedure of common event subscription, refer to the previous step.
    
    if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
      try {
        if (minorsProtection.supportMinorsMode()) {
          // The following provides only code snippets. Use it in the custom component instance to obtain the **UIContext** object as the input parameter of the function.
          minorsProtection.leadToTurnOnMinorsMode(this.getUIContext().getHostContext())
            .then(() => {
              // The API call is complete. If a pop-up is needed, implement it here.
            })
            .catch((error: BusinessError<Object>) => {
              dealTurnOnAllError(error);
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
        'The current device does not support the invoking of the leadToTurnOnMinorsMode interface.');
    }
    
    function dealTurnOnAllError(error: BusinessError<Object>): void {
      hilog.error(0x0000, 'testTag', \`Failed to leadToTurnOnMinorsMode. Code: ${error.code}, message: ${error.message}\`);
    }
