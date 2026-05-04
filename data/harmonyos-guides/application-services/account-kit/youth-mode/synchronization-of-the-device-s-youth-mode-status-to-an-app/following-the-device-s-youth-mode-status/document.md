# Following the Device's Youth Mode Status

#### Use Case

An app can obtain the device's youth mode status in either of the following ways:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/RxbdxCqtR6G-pYEy9tsz8Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EE51A05C32B2CBA7792D5089C75F4C27CEED65B9CA44A3C5BE0CCD90839095D8)

Both methods require you to implement the functionality within your app. For example, if you do not implement subscriptions to common events related to the device's youth mode status, the app will be unable to detect real-time changes to the device's youth mode.

When an app is in the foreground and you have not implemented subscriptions to common events related to the device's youth mode status, the app cannot detect real-time changes to the device's youth mode when a user enables it from the control panel.

1.  Querying the device's youth mode status: Upon app launch, the [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) API can be called to proactively query the device's youth mode status. If the status is on, the app automatically enables its youth mode; if the status is off, the app automatically disables its youth mode.
2.  Subscribing to [youth mode–related common events](#section1636450112718): When the app is running, it can subscribe to the device's youth mode–related common events. Upon receiving a notification that the device's youth mode has been enabled or disabled, the app can automatically switch its youth mode status accordingly.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/8IxPYRsQSD2tKO9FUs2T7Q/en-us_image_0000002528823273.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=055BEFFEA31FFE9A54ABCE9E328D907F34CEFFD6455492DC2119FACF881A8F7A "Click to enlarge")

The process is as follows:

1.  When the user launches your app, the app subscribes to [youth mode–related common events](#section1636450112718) to detect changes in the device's youth mode status. If receiving a notification that the device's youth mode is enabled, the app will enable its own youth mode. If receiving a notification that the device's youth mode is disabled, the app will disable its own youth mode and display all content without age restrictions.
2.  The app calls [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) or [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode status and age group information. If the device's youth mode is not enabled, the app displays all content without age restrictions. If the device's youth mode is already enabled, the app enables its own youth mode and displays age-appropriate content based on the returned age group information.

#### API Description

The table below lists the APIs that an app uses to follow the device's youth mode status. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection).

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/FIVsUO51ScCQYsjCbABRbw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4D52BAB1FFFCDE1278244501CC9C37AD7FE45114025560DB546A49A41C1B1CA5)

1.  When the youth mode is enabled, USB debugging on the device will be disabled. You can re-enable this function as follows: (1) Go to **Settings** > **System & updates** > **Developer options**; (2) Tap **USB debugging**; (3) Enter the parental control password as prompted. USB debugging will be enabled once the password verification is successful.
2.  After USB debugging is enabled, if you find that the hilog in DevEco Studio is not restored to the state before the unavailability of USB debugging, run the **hdc shell hilog -G 16M** command to expand the hilog buffer. If the hilog still cannot be completely displayed, you can view the hilog locally. To learn more, please refer to [hilog](../../../../../system/debugging-tools/performance-analysis-kit/command-line-tools/hilog/document.md).
3.  If your app needs to frequently use the youth mode status or age group information, you are advised to cache the obtained result and subscribe to [youth mode–related common events](#section1636450112718) to update the youth mode status or age group. This avoids repeated API calls that result in longer latency.
4.  When the device is powered on but still locked, if you call the [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) API, **false** will be returned.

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/YcZOxxGrThKa6DjH1Lfe4g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B26DF15903685A052923F75A0AB8E0EB5F3438841156A05FB875204AEF711B40)

The event that the device's youth mode is enabled is triggered in the following scenarios:

A user voluntarily enables the device's youth mode. (Enabling the youth mode from the control panel is unsupported on PCs/2-in-1 devices.)

#### Prerequisites

Configure signing information in automatic signing mode by referring to [Configuring Signing Information and Fingerprint](../../../getting-started/configuring-signing-information-and-fingerprint/document.md). Note that this API does not require configuration of the public key fingerprint or client ID, and it does not require any additional scope or permission either.

#### Development Procedure

1.  Import the [minorsProtection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection) module and related common modules.
    
    import { minorsProtection } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError, commonEventManager } from '@kit.BasicServicesKit';
    
2.  Create a subscriber to subscribe to the event that the device's youth mode is enabled or disabled. It is recommended that this API be called in the [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) lifecycle of an app's ability.
    
    // Subscriber information.
    const subscribeInfo: commonEventManager.CommonEventSubscribeInfo = {
      events: \[commonEventManager.Support.COMMON\_EVENT\_MINORSMODE\_ON,
        commonEventManager.Support.COMMON\_EVENT\_MINORSMODE\_OFF\]
    };
    
    // If you use await to rewrite the createSubscriber method, define this variable at a global scope (outside struct).
    let subscriber: commonEventManager.CommonEventSubscriber;
    // Create a subscriber.
    commonEventManager.createSubscriber(subscribeInfo)
      .then((commonEventSubscriber: commonEventManager.CommonEventSubscriber) => {
        // The obtained commonEventSubscriber object needs to be temporarily stored for subsequent event callback. Do not use it directly. Otherwise, the event callback does not take effect.
        subscriber = commonEventSubscriber;
        // Subscribe to common events.
        commonEventManager.subscribe(subscriber,
          (error: BusinessError, data: commonEventManager.CommonEventData) => {
            if (error) {
              dealCommonEventAllError(error);
              return;
            }
            if (data.event === commonEventManager.Support.COMMON\_EVENT\_MINORSMODE\_ON) {
              // After receiving the event indicating that the device's youth mode is enabled, your app obtains the age group and shows age-appropriate content accordingly. Meanwhile, if your app has cached the youth mode status and age group, update the cache.
              return;
            }
            if (data.event === commonEventManager.Support.COMMON\_EVENT\_MINORSMODE\_OFF) {
              // After receiving the event indicating that the device's youth mode is disabled, your app disables its youth mode and shows all content without age restrictions. Meanwhile, if your app has cached the youth mode status, update the cache.
            }
          });
      })
      .catch((error: BusinessError) => {
        dealCommonEventAllError(error);
      });
    
    function dealCommonEventAllError(error: BusinessError): void {
      hilog.error(0x0000, 'testTag', \`Failed to subscribe. Code: ${error.code}, message: ${error.message}\`);
    }
    
3.  Choose the synchronous or asynchronous method to obtain the device's youth mode status and age group information. If the app needs to get results immediately, the synchronous method is recommended. If the app needs to call the API in a non-blocking manner, the method of asynchronous callback using a promise is recommended. You are advised to call the API in the [aboutToAppear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttoappear) lifecycle of a custom component or the [onCreate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) lifecycle of an app's ability. If your app needs to frequently use the youth mode status or age group information, you are advised to cache the obtained result and subscribe to [youth mode–related common events](#section1636450112718) to update the youth mode status or age group.
    -   Call [getMinorsProtectionInfoSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section11505356101217) to obtain the device's youth mode status and age group information in synchronous mode.
        
        if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
          try {
            if (minorsProtection.supportMinorsMode()) {
              const minorsProtectionInfo: minorsProtection.MinorsProtectionInfo =
                minorsProtection.getMinorsProtectionInfoSync();
              // Obtain the device's youth mode status.
              const minorsProtectionMode: boolean = minorsProtectionInfo.minorsProtectionMode;
                // If your app frequently uses the device's youth mode status, cache the obtained status.
              hilog.info(0x0000, 'testTag',
                \`Succeeded in getting minorsProtectionMode is: ${minorsProtectionMode.valueOf()}\`);
              // The device's youth mode is enabled. Obtain the age group information.
              if (minorsProtectionMode) {
                const ageGroup: minorsProtection.AgeGroup | undefined = minorsProtectionInfo.ageGroup;
                if (ageGroup) {
                  hilog.info(0x0000, 'testTag', \`Succeeded in getting lowerAge is: ${ageGroup.lowerAge}\`);
                  hilog.info(0x0000, 'testTag', \`Succeeded in getting upperAge is: ${ageGroup.upperAge}\`);
                  // Refresh the content based on the age group. If your app frequently uses the age group information, cache the information.
                }
              } else {
                // If the device's youth mode is not enabled, the app should follow the device's youth mode status and display all content without age restrictions.
              }
            } else {
              hilog.info(0x0000, 'testTag',
                'The current device environment does not support the youth mode, please check the current device environment.');
            }
          } catch (error) {
            hilog.error(0x0000, 'testTag',
              \`Failed to invoke supportMinorsMode or getMinorsProtectionInfoSync. errCode: ${error.code},
              errMessage: ${error.message}\`);
          }
        } else {
          hilog.info(0x0000, 'testTag',
            'The current device does not support the invoking of the getMinorsProtectionInfoSync interface.');
        }
        
    -   Call [getMinorsProtectionInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-minorsprotection#section82313184131) to obtain the device's youth mode status and age group information through asynchronous callback using a promise.
        
        if (canIUse('SystemCapability.AuthenticationServices.HuaweiID.MinorsProtection')) {
          try {
            if (minorsProtection.supportMinorsMode()) {
              minorsProtection.getMinorsProtectionInfo()
                .then((minorsProtectionInfo: minorsProtection.MinorsProtectionInfo) => {
                // Obtain the device's youth mode status.
                  const minorsProtectionMode: boolean = minorsProtectionInfo.minorsProtectionMode;
                  // If your app frequently uses the device's youth mode status, cache the obtained status.
                  hilog.info(0x0000, 'testTag',
                    \`Succeeded in getting minorsProtectionMode is: ${minorsProtectionMode.valueOf()}\`);
                  // The device's youth mode is enabled. Obtain the age group information.
                  if (minorsProtectionMode) {
                    const ageGroup: minorsProtection.AgeGroup | undefined = minorsProtectionInfo.ageGroup;
                    if (ageGroup) {
                      hilog.info(0x0000, 'testTag', \`Succeeded in getting lowerAge is: ${ageGroup.lowerAge}\`);
                      hilog.info(0x0000, 'testTag', \`Succeeded in getting upperAge is: ${ageGroup.upperAge}\`);
                      // Refresh the content based on the age group. If your app frequently uses the age group information, cache the information.
                    }
                  } else {
                    // If the device's youth mode is not enabled, the app should follow the device's youth mode status and display all content without age restrictions.
                  }
                })
                .catch((error: BusinessError<Object>) => {
                  dealGetMinorsInfoAllError(error);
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
            'The current device does not support the invoking of the getMinorsProtectionInfo interface.');
        }
        
        function dealGetMinorsInfoAllError(error: BusinessError<Object>): void {
          hilog.error(0x0000, 'testTag', \`Failed to getMinorsProtectionInfo. Code: ${error.code}, message: ${error.message}\`);
        }
