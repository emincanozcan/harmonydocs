# Enabling Relevant Services and Setting Parameters

Make [necessary preparations](../../../../../getting-prepared/application-development-preparations/document.md) (including configuring the fingerprint).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ft8eeRR_T9u87pMuEGnP7Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062058Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69F65B9B774AA19372B621CE98F13465A39616B96EEFDCADF497AB4C97CCAD70)

When [configuring the signing information](../../../../../getting-prepared/application-development-preparations/document.md#section42841246144813), use the manual signing mode.

To integrate the digital product service, you need to [add a public key fingerprint](../../../../../getting-prepared/application-development-preparations/document.md#section1726913517284).

#### Enabling Merchant Service

To use Huawei's digital product service, you need to enable Merchant Service. Sign in to [HUAWEI Developers](https://developer.huawei.com/consumer/en/) and go to **Console** > **Developer center** > **Merchant Service**.

You will receive your share of revenue from Huawei based on the bank account and currency that you have specified under **Merchant Service**. You need to provide the following information by referring to [relevant instructions](https://developer.huawei.com/consumer/en/doc/start/merchant-service-0000001053025967).

-   Bank account information (bank country/region, bank name, branch name, account number, account name, and others)
-   Tax information (address, tax qualification, tax registration number, and others)
-   Contact information (operations, finance, legal, and business cooperation roles)

After your app has sold some digital products, you can sign to the HUAWEI Developers website, click **Console** in the upper right corner, and go to **My accounts** > **Credited**. Then, on the **Settlements** tab page, you can view your settlement sheets and submit them after confirmation. For more information, please refer to [Self-service Settlement Guide](https://developer.huawei.com/consumer/en/doc/start/checkoutguide-0000001053128363).

#### Enabling IAP Kit (HarmonyOS NEXT)

To use the digital product service, you must enable the API switch of IAP Kit (HarmonyOS NEXT). The service API switch applies to a single app. That is, you need to [enable the switch for each app that needs to use IAP Kit (HarmonyOS NEXT)](https://developer.huawei.com/consumer/en/doc/app/switch-0000001958955097).

#### Setting Service Parameters

After turning on the switch, you need to activate **In-App Purchases (HarmonyOS NEXT)**. For details, please refer to [Activating the In-App Purchases Service and Configuring Event Notifications](https://developer.huawei.com/consumer/en/doc/app/parameters-0000001931995692).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/7pSg8BfCT7aBHGaqTjHGOg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062058Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=286C1E0D4F87A3A845A4F6BA2FA7863D6667C1396B9C90FBC0E7F8898EB463A0)

-   After a user makes a purchase, the server will send a notification to the specified address when a key event happens in the order or subscription process. For details, please refer to [Key Event Notifications](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-key-event-notifications).
-   During debugging, you must [request a debug certificate](https://developer.huawei.com/consumer/en/doc/app/agc-help-debug-cert-0000002283256797), [register a debugging device](https://developer.huawei.com/consumer/en/doc/app/agc-help-add-device-0000002283189937), and [request a debug profile again](https://developer.huawei.com/consumer/en/doc/app/agc-help-debug-profile-0000002248181278) after enabling and activating IAP Kit. Then, you need to [manually sign](../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233) your app.
-   During release, you must [request a release certificate](https://developer.huawei.com/consumer/en/doc/app/agc-help-release-cert-0000002283336729) and [request a release profile again](https://developer.huawei.com/consumer/en/doc/app/agc-help-release-profile-0000002248341090) after enabling and activating IAP Kit. Then, you need to [manually sign](../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233) your app.

#### Server-Side Key Management

The digital product server requires JSON Web Token (JWT) authorization for each server API request. You can use the API key downloaded from [AppGallery Connect](https://developer.huawei.com/consumer/en/service/josp/agc/index.html) to sign the token and generate a JWT to authorize the server API request.

Perform relevant operations by referring to [key creation](https://developer.huawei.com/consumer/en/doc/app/key-0000001959074877), [key download](https://developer.huawei.com/consumer/en/doc/app/download-0000001958955101), and [key revocation](https://developer.huawei.com/consumer/en/doc/app/cancel-0000001931995696).
