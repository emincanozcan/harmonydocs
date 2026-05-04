# @ohos.application.NotificationSubscriberExtensionAbility (ExtensionAbility for Notification Subscription)

NotificationSubscriberExtensionAbility is the base class for notification subscription extensions, providing the core functionality for subscribing to notifications.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/B75zkhWjTU-3uSKwiN6rJg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062515Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F2C4FDCBA72E7A4E69D398B165390DD0CC926939CB4F8DD32370DD37BB321580)

The initial APIs of this module are supported since API version 22. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { notificationExtensionSubscription, NotificationSubscriberExtensionAbility } from '@kit.NotificationKit';

#### NotificationSubscriberExtensionAbility

**System capability**: SystemCapability.Notification.Notification

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| context | [NotificationSubscriberExtensionContext](../ohos-application-notificationsubscriberextensioncontext-extensionability-context/document.md) | No | No | Context for the NotificationSubscriberExtensionAbility. |

#### \[h2\]onDestroy

onDestroy(): void

Called when the notification subscription extension is destroyed.

**System capability**: SystemCapability.Notification.Notification

**Example**:

const TAG = 'NotificationSubscriberExtAbility';

export default class NotificationSubscriberExtAbility extends NotificationSubscriberExtensionAbility {
  onDestroy(): void {
    console.info(\`${TAG} onDestroy\`);
  }
}

#### \[h2\]onReceiveMessage

onReceiveMessage(notificationInfo: NotificationInfo): void

Called when a notification is received.

**System capability**: SystemCapability.Notification.Notification

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| notificationInfo | [NotificationInfo](../notification/notificationinfo/document.md) | Yes | Notification information delivered to the [onReceiveMessage](#onreceivemessage) callback of ExtensionAbility for notification subscriptions. |

**Example**:

const TAG = 'NotificationSubscriberExtAbility';

export default class NotificationSubscriberExtAbility extends NotificationSubscriberExtensionAbility {
  onReceiveMessage(notificationInfo: notificationExtensionSubscription.NotificationInfo): void {
    console.info(\`${TAG} onReceiveMessage. notificationInfo: ${JSON.stringify(notificationInfo)}\`);
  }
}

#### \[h2\]onCancelMessages

onCancelMessages(hashCodes: Array<string>): void

Called when notifications are canceled.

**System capability**: SystemCapability.Notification.Notification

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| hashCodes | Array<string> | Yes | Array of hash codes representing the notifications to be canceled. |

**Example**:

const TAG = 'NotificationSubscriberExtAbility';

export default class NotificationSubscriberExtAbility extends NotificationSubscriberExtensionAbility {
    onCancelMessages(hashCodes: Array<string>): void {
        console.info(\`${TAG} onCancelMessages. hashCodes: ${JSON.stringify(hashCodes)}\`);
    }
}
