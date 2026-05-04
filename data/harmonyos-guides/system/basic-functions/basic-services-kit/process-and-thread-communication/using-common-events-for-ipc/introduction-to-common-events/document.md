# Introduction to Common Events

Common Event Service (CES) is provided for applications to subscribe to, publish, and unsubscribe from common events.

#### Classification

Common events are classified into system common events and custom common events.

-   System common events: defined in CES. Currently, only system applications and system services can publish system common events, such as HAP installation, update, and uninstall. For details about the supported system common events, see [System Common Events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/commoneventmanager-definitions).
-   Custom common events: customized by applications to implement cross-process event communication.

Common events are also classified into unordered, ordered, and sticky common events.

-   Unordered common events: common events that CES forwards regardless of whether subscribers receive the events and when they subscribe to the events.
-   Ordered common events: common events that CES forwards based on the subscriber priority. CES preferentially forwards an ordered common event to the subscriber with higher priority, waits until the subscriber receives the event, and then forwards the events to the subscriber with lower priority. Subscribers with the same priority receive common events in a random order.
-   Sticky common events: common events that can be sent to a subscriber before or after they initiate a subscription. Only system applications and system services can send sticky common events, which remain in the system after being sent. The sends must first request the ohos.permission.COMMONEVENT\_STICKY permission. For details, see [Declaring Permissions](../../../../../security/application-access-control/application-permission-management/requesting-application-permissions/declaring-permissions/document.md).

#### Working Principles

Each application can subscribe to common events as required. After your application subscribes to a common event, the system sends it to your application every time the event is published. Such an event may be published by the system, other applications, or your own application.

**Figure 1** Common events

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/w_oIohQUSGutQ7fic-ENkQ/en-us_image_0000002568684813.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062019Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EDCAD7C130F73815F168B465FA186F482A66536D0E5ABE3CA0EDE30A09B30F22)

#### Safety Precautions

-   **For public event publishers**: Without restrictions, any application can subscribe to common events and read related information. In this case, sensitive information should not be carried in common events. Restrict the receiving scope of common events through the following manners:
    -   Use the **subscriberPermissions** parameter of [CommonEventPublishData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-commonevent-commoneventpublishdata) to specify the permissions required by the subscriber.
    -   Use the **bundleName** parameter of [CommonEventPublishData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-commonevent-commoneventpublishdata) to specify the bundle name of the subscriber.
-   **For common event subscribers**: After subscribing to custom common events, any application can send potential malicious common events to the subscribers. Restrict the publishing scope of common events through the following manners:
    -   Use the **publisherPermission** parameter of [CommonEventSubscribeInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-commonevent-commoneventsubscribeinfo) to specify the permissions required by the publisher.
    -   Use the **publisherBundleName** parameter of [CommonEventSubscribeInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-commonevent-commoneventsubscribeinfo) to specify the bundle name of the publisher.
-   The name of a custom common event must be globally unique. Otherwise, this common event may conflict with other common events.
