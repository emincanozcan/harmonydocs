# Disabling the Device's Youth Mode

#### Use Case

For the device's youth mode that is enabled, users can disable it from an app.

The app calls the [leadToTurnOffMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section525913399571) API for guiding users to disable the device's youth mode. Once the parental control password is verified, the device's youth mode will be disabled.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/ZbohkrSOTpiqMlFoNT8SNA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=794EF46B881E10ECBEDFABB6418AF57B6A6684B02113D2ADDBBAF00CB55F58AF)

A better choice is to disable only the app's youth mode, rather than disable the device's youth mode. (Once the device's youth mode is disabled, the youth mode of all other apps and atomic services will also be disabled.) If you provide the entry for users to disable the device's youth mode within your app, it is recommended that it show a prompt telling users that the youth mode they will disable is the device's not the app's.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/H67pdVuHRcmh8bnkUetCqA/en-us_image_0000002497063316.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E7B0AB32B6965836C7E6B8E5A2494619533728F61FCAF0D6D585375D16109F22 "Click to enlarge")

The process is as follows:

1.  When the user launches your app, the app subscribes to [youth mode–related common events](#section1946694511408) to detect changes in the device's youth mode status. The app calls [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode information.
2.  If the user wants to disable the device's youth mode within the app, it calls [leadToTurnOffMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section525913399571) to guide the user step by step.

#### API Description

The table below lists the APIs for disabling the device's youth mode. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection).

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

[leadToTurnOffMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section525913399571)(context: [common.Context](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-common#context)): Promise<void>

 | 

Guides users to disable the device's youth mode.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/PtG7GwSpQhu192FXmkFLWQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99C828589AFAC68587ED1A4C9CA49EBA38FBD37582B88DABF91AC51F7CBBE60D)

1.  The [leadToTurnOffMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section525913399571) API must be called within the lifecycle of a page or custom component.
2.  When the youth mode is enabled, USB debugging on the device will be disabled. You can re-enable this function as follows: (1) Go to **Settings** > **System & updates** > **Developer options**; (2) Tap **USB debugging**; (3) Enter the parental control password as prompted. USB debugging will be enabled once the password verification is successful.
3.  After USB debugging is enabled, if you find that the hilog in DevEco Studio is not restored to the state before the unavailability of USB debugging, run the **hdc shell hilog -G 16M** command to expand the hilog buffer. If the hilog still cannot be completely displayed, you can view the hilog locally. To learn more, please refer to [hilog](../../../../../../system/debugging-tools/performance-analysis-kit/command-line-tools/hilog/document.md).
4.  When your app calls the API for enabling or disabling the youth mode, if the app needs to display a toast message or pop-up to notify the user that the device's youth mode has been enabled or disabled, the toast message or pop-up must be displayed through the **then** method of the API after its call is complete; otherwise, the toast message or pop-up may fail to be displayed because the system page is not completely closed.
5.  If your app needs to frequently use the youth mode status or age group information, you are advised to cache the obtained result and subscribe to [youth mode–related common events](#section1946694511408) to update the youth mode status or age group. This avoids repeated API calls that result in longer latency.
6.  When the device is powered on but still locked, if you call the [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) API, **false** will be returned.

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/h6ABIgsYQOOJAZ4O0WPV9g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062056Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FF488B83E362CD9F41BE84477AF830DC85B96E32856F5424C52435161BCDAF91)

The event that the device's youth mode is enabled is triggered in the following scenarios:

A user voluntarily enables the device's youth mode. (Enabling the youth mode from the control panel is unsupported on PCs/2-in-1 devices.)

#### Prerequisites

Configure signing information in automatic signing mode by referring to [Configuring Signing Information and Fingerprint](../../../../getting-started/configuring-signing-information-and-fingerprint/document.md). Note that this API does not require configuration of the public key fingerprint or client ID, and it does not require any additional scope or permission either.

#### Development Procedure

1.  Import the [minorsProtection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection) module and related common modules.
    
    import { minorsProtection } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Subscribe to the event that the device's youth mode is enabled or disabled and obtain the device's youth mode status and age group information by referring to [here](../../following-the-device-s-youth-mode-status/document.md#section16968154617316).
3.  When the device's youth mode is enabled and the user wants to disable the app's youth mode, the app needs to call [leadToTurnOffMinorsMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section525913399571) to guide the user step by step.
    
    if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
      try {
        if (minorsProtection.supportMinorsMode()) {
          // The following provides only code snippets. Use it in the custom component instance to obtain the **UIContext** object as the input parameter of the function.
          minorsProtection.leadToTurnOffMinorsMode(this.getUIContext().getHostContext())
            .then(() => {
              // The API call is complete. If a pop-up is needed, implement it here.
            })
            .catch((error: BusinessError<Object>) => {
              dealTurnOffAllError(error);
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
        'The current device does not support the invoking of the leadToTurnOffMinorsMode interface.');
    }
    
    function dealTurnOffAllError(error: BusinessError<Object>): void {
      hilog.error(0x0000, 'testTag', \`Failed to leadToTurnOffMinorsMode. Code: ${error.code}, message: ${error.message}\`);
    }
