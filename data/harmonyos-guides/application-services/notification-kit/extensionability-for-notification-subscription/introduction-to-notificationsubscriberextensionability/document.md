# Introduction to NotificationSubscriberExtensionAbility

#### Functionality Overview

After an application sends a notification to the distributed notification service, the service forwards the notification to the [NotificationSubscriberExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-notificationsubscriberextensionability) implemented by the third-party application. The core function of this extension capability is to enable the third-party application to receive system notifications. The application can implement data transmission between the smartphone and the wearable within this extension capability. If no new notification is published within a certain period, the running [NotificationSubscriberExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-notificationsubscriberextensionability) will be automatically destroyed by the system.

#### Prerequisites

-   The user has connected the wearable to the smartphone through the corresponding application.
-   In the semi-modal dialog box launched by the [openSubscriptionSettings](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-notificationextensionsubscription#notificationextensionsubscriptionopensubscriptionsettings) API of the wearable application, the user has turned on the **Allow access to notifications on this device** switch and allowed the wearable to access notifications from specified applications on the smartphone.

#### When to Use

-   Use scenario: Synchronize notifications from the smartphone to the wearable.
-   Transmission modes: Bluetooth Low Energy (BLE) and classic Bluetooth.

#### Constraints

1.  This sample is only supported on smartphones and tablets with standard systems.
2.  This sample uses the stage model and requires an SDK with API version 22 or later.
3.  This sample can only be compiled and run in DevEco Studio 6.0.2 Release or later.
4.  The third-party wearable application should request the [ohos.permission.SUBSCRIBE\_NOTIFICATION](../../../../system/security/application-access-control/application-permission-management/application-permissions/restricted-permissions/document.md#ohospermissionsubscribe_notification) permission (system\_basic level).

#### Working Principles

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/JaQMknLoTFa-RR1gko6sKQ/en-us_image_0000002568684991.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062114Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8EE4B0E4CDD5837361C33C38DB4700AB171FE71D8E6B79553E398546242B761E "Click to enlarge")
