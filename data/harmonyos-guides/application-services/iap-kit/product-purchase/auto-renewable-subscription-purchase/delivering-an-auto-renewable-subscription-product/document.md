# Delivering an Auto-renewable Subscription Product

#### Product Delivery for an Active Subscription

## Use Case

After a user purchases an auto-renewable subscription and the subscription has taken effect, your app should provide the user with access to requested services in time.

When the app starts, obtain the list of active subscriptions and process the service delivery of these subscriptions. You are advised to check the service delivery status corresponding to the current subscription. If the product is not delivered, deliver it. After a successful delivery, acknowledge the already-delivered state with IAP Kit, and finally complete the purchase.

It is recommended that user services be associated with subscription status for standalone apps. The user will be entitled to access relevant services as long as the subscription is active.

## Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/LlFYqRzXQ_KCDEouzKmnYw/en-us_image_0000002413174220.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0B7B748A40E9085BF048B2A36B958B821C473D99DD27300C3097D19675B0A527 "Click to enlarge")

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the list of active subscriptions.
2.  IAP Kit returns the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list. [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) is a JWS-format string that contains the relevant subscription information.
3.  The app reports the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list to the app server.
4.  The app server [decodes and then verifies the signature](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature) of each [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsSubscriptionStatus. Upon a successful verification, the [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) JSON string will be returned.
5.  The app server processes product delivery. Check [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.lastPurchaseOrder for whether the products are delivered. If not, deliver them and record the corresponding order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/C8lpr4KUQkqkVSguY-1Fvg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FABAA656F82ADD2372378084578BFAABEFA704DC7FB924129802BE614CD585D4)
    
    It is recommended that user services be associated with subscription status for standalone apps. The user will be entitled to access relevant services as long as the subscription is active.
    
6.  The app queries the order delivery status from the app server.
7.  The app server returns the delivery status and order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
8.  After a successful delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to IAP Kit, telling the IAP server to update the delivery status and complete the purchase process. After the app successfully executes [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814), the IAP server marks the purchased products as delivered.
    
    This step can also be performed on the app server. The app server can call the IAP server's API for [Acknowledging the Delivery for a Subscription](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-confirm-purchase-for-sub) to acknowledge the delivery and complete the purchase process.
    

## Development Procedure

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the list of active subscriptions.
    
    Set **productType** to [iap.ProductType.AUTORENEWABLE](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section59035422210) and **queryType** to [iap.PurchaseQueryType.CURRENT\_ENTITLEMENT](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1389262216514) in the request parameter [QueryPurchasesParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section555872993213). When the API request is successful, IAP Kit returns a [QueryPurchaseResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section820381425513) object. It contains a list of [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) that contains subscription information.
    
2.  Verify the order information. Decode [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsSubscriptionStatus and perform signature verification by referring to [Verifying the Signature in the Returned Result](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature). Upon a successful verification, the [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) JSON string will be returned. It is recommended that the app send [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) to the app server so that this task can be executed on the app server.
    
    To improve security, parse **purchaseToken** and **purchaseOrderId** from [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.lastPurchaseOrder and query the latest subscription information from the IAP server through the API described in [Querying the Subscription Status](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-query-subscription-status) to further confirm the subscription information accuracy.
    
3.  Display the subscription status.
    -   If the value of [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.status is **1**, the subscription is active.
    -   If the value of [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.status is **1** and the value of [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.renewalInfo.autoRenewStatusCode is **1**, the subscription is in auto-renewable state. Products in this state can no longer be purchased. All related purchase entry points must be disabled.
4.  Obtain [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.lastPurchaseOrder (marked as [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) below) and deliver the product.
    
    Check the product delivery status of the order. If the product is not delivered, deliver it. After the delivery is successful, record relevant information such as [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for subsequent check.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/4uQbO8AhQi2bDaKVJ3KBEw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BCB4AA924C6ADFEDDECFDD9D00F66674ED8467DFDC9A3556EE98B0DD9BCCDCCB)
    
    It is recommended that user services be associated with subscription status for standalone apps. The user will be entitled to access relevant services as long as the subscription is active.
    
5.  If the value of [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380).finishStatus is not **1** after service delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to acknowledge the delivery and complete the purchase process.
    
    **productType**, **purchaseToken**, and **purchaseOrderId** in [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) must be passed in the request parameter [FinishPurchaseParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section103714142118). After the request is successful, the IAP server marks the product as delivered.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/qutuEW2rSLCvQEGjLxVrFQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1192A17B4BCB77DDD9DA2A2D6B1BEAC3DE7BEB798009DD761104DC52FFA7D3D7)
    
    This step can also be performed on the app server. The app server can call the IAP server's API for [Acknowledging the Delivery for a Subscription](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-confirm-purchase-for-sub) to acknowledge the delivery and complete the purchase process.
    

import { iap } from '@kit.IAPKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
// **JWSUtil** is a custom class. For details, please refer to the [sample code](../../../getting-started/document.md#section698882222912).
import { JWSUtil } from '../common/JWSUtil';

@Entry
@Component
struct Index {

  queryPurchases(context: common.UIAbilityContext) {
    const param: iap.QueryPurchasesParameter = {
      productType: iap.ProductType.AUTORENEWABLE,
      queryType: iap.PurchaseQueryType.CURRENT\_ENTITLEMENT
    };
    iap.queryPurchases(context, param).then((res: iap.QueryPurchaseResult) => {
      console.info('Succeeded in querying purchases.');
      const purchaseDataList: string\[\] = res.purchaseDataList;
      if (purchaseDataList === undefined || purchaseDataList.length <= 0) {
        return;
      }
      for (let i = 0; i < purchaseDataList.length; i++) {
        const jwsSubscriptionStatus: string = JSON.parse(purchaseDataList\[i\]).jwsSubscriptionStatus;
        if (!jwsSubscriptionStatus) {
          continue;
        }
      // Decode **jwsSubscriptionStatus** and perform signature verification.
        const subscriptionStatus: string = JWSUtil.decodeJwsObj(jwsSubscriptionStatus);
    // Customize the **SubGroupStatusPayload** class. Check [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) for the information included in this class.
        const subGroupStatusPayload: SubGroupStatusPayload = JSON.parse(subscriptionStatus);
        const lastSubscriptionStatus = subGroupStatusPayload.lastSubscriptionStatus;
        if (!lastSubscriptionStatus) {
          continue;
        }

      // Determine the subscription status based on **status** and **renewalInfo**.
        const status = lastSubscriptionStatus.status;
        // const renewalInfo = lastSubscriptionStatus.renewalInfo;
      // Update the subscription status of the product.
        // ...

      // Process product delivery.
        const purchaseOrderPayload = lastSubscriptionStatus.lastPurchaseOrder;
        if (purchaseOrderPayload === undefined) {
          continue;
        }
        if (status === '1') {
      // The subscription is in effect.
      // Process product delivery. Check the product delivery status of the order. If the product is not delivered, deliver it.
          // ...
        }
      // After the delivery is successful, send a **finishPurchase** request to IAP Kit to acknowledge the delivery and complete the purchase.
        if (purchaseOrderPayload && purchaseOrderPayload.finishStatus !== '1') {
          this.finishPurchase(context, purchaseOrderPayload);
        }
      }
    }).catch((err: BusinessError) => {
    // The request failed.
      console.error(\`Failed to query purchases. Code is ${err.code}, message is ${err.message}\`);
    })
  }

  finishPurchase(context: common.UIAbilityContext, purchaseOrder: PurchaseOrderPayload) {
    const finishPurchaseParam: iap.FinishPurchaseParameter = {
      productType: Number(purchaseOrder.productType),
      purchaseToken: purchaseOrder.purchaseToken,
      purchaseOrderId: purchaseOrder.purchaseOrderId
    };
    iap.finishPurchase(context, finishPurchaseParam).then(() => {
    // The request succeeded.
      console.info('Succeeded in finishing purchase.');
    }).catch((err: BusinessError) => {
    // The request failed.
      console.error(\`Failed to finish purchase. Code is ${err.code}, message is ${err.message}\`);
    });
  }

  build() {}
}

#### Subscription Delivery Guarantee

After a subscription is successfully purchased or renewed, your app should provide the user with access to requested services in time. In real-world applications, unexpected events such as network errors can prevent the app from knowing whether a user's payment was successful. This can lead to failures in delivering products to users, a phenomenon known as "order loss."

To ensure service delivery, check whether the user has purchased a product for which the delivery is not acknowledged when [iap.IAPErrorCode.PRODUCT\_OWNED](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) or [iap.IAPErrorCode.SYSTEM\_ERROR](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) is returned in the [createPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section18798154545516) request. If so, deliver relevant services and acknowledge the delivery with IAP Kit to complete the purchase.

## Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/v7bftt5aRp-a4c2c02tXuA/en-us_image_0000002413014364.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55BBDED7EF8DC240D3485F9346C371277E3AAF2EF43DCB8FCC90188E5931FE5F "Click to enlarge")

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the information about purchased subscriptions for which the delivery is not acknowledged.
2.  IAP Kit returns the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list. [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) is a JWS-format string that contains the relevant subscription information.
3.  The app reports the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list to the app server.
4.  The app server [decodes and then verifies the signature](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature) of each [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsSubscriptionStatus. Upon a successful verification, the [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) JSON string will be returned.
5.  The app server processes product delivery. Check [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.lastPurchaseOrder for whether the products are delivered. If not, deliver them and record the corresponding order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/NXeqsjH1QWyrtsxmzHwtnQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE5A449B444F9410B0DAD43B1596737E662A65884A81F9605D9D3A671F98CB3A)
    
    It is recommended that user services be associated with subscription status for standalone apps. The user will be entitled to access relevant services as long as the subscription is active.
    
6.  The app queries the order delivery status from the app server.
7.  The app server returns the delivery status and order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
8.  After a successful delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to IAP Kit, telling the IAP server to update the delivery status and complete the purchase process. After the app successfully executes [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814), the IAP server marks the purchased products as delivered.
    
    This step can also be performed on the app server. The app server can call the IAP server's API for [Acknowledging the Delivery for a Subscription](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-confirm-purchase-for-sub) to acknowledge the delivery and complete the purchase process.
    

## Development Procedure

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the information about purchased subscriptions for which the delivery is not acknowledged.
    
    Set **productType** to [iap.ProductType.AUTORENEWABLE](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section59035422210) and **queryType** to [iap.PurchaseQueryType.UNFINISHED](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1389262216514) in the request parameter [QueryPurchasesParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section555872993213). When the API request is successful, IAP Kit returns a [QueryPurchaseResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section820381425513) object. It contains a list of [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) that contains subscription information.
    
2.  Verify the order information. Decode [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsSubscriptionStatus and perform signature verification by referring to [Verifying the Signature in the Returned Result](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature). Upon a successful verification, the [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) JSON string will be returned. It is recommended that the app send [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) to the app server so that this task can be executed on the app server.
    
    To improve security, parse **purchaseToken** and **purchaseOrderId** from [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318).lastSubscriptionStatus.lastPurchaseOrder and query the latest subscription information from the IAP server through the API described in [Querying the Subscription Status](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-query-subscription-status) to further confirm the subscription information accuracy.
    
3.  Process product delivery.
    
    If the value of **SubGroupStatusPayload.lastSubscriptionStatus.status** is **1**, the subscription is in effect. Process the service delivery for the active subscription. You are advised to check the product delivery status of the order. If the product is not delivered, deliver it. After the delivery is successful, record relevant information such as [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for subsequent check.
    
    It is recommended that user services be associated with subscription status for standalone apps. The user will be entitled to access relevant services as long as the subscription is active.
    
4.  If the value of **PurchaseOrderPayload.finishStatus** is not **1** after service delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to acknowledge the delivery and complete the purchase process.
    
    **productType**, **purchaseToken**, and **purchaseOrderId** in [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) must be passed in the request parameter [FinishPurchaseParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section103714142118). After the request is successful, the IAP server marks the product as delivered.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/22Ni00gvSWOlmabFTxSJwA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F073EE873A365FF3C949F8EDBC45058BE732F68B953C85B5EA9CBCC6822A96DD)
    
    This step can also be performed on the app server. The app server can call the IAP server's API for [Acknowledging the Delivery for a Subscription](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-confirm-purchase-for-sub) to acknowledge the delivery and complete the purchase process.
    

import { iap } from '@kit.IAPKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
// **JWSUtil** is a custom class. For details, please refer to the [sample code](../../../getting-started/document.md#section698882222912).
import { JWSUtil } from '../common/JWSUtil';

@Entry
@Component
struct Index {

  queryPurchases(context: common.UIAbilityContext) {
    const param: iap.QueryPurchasesParameter = {
      productType: iap.ProductType.AUTORENEWABLE,
      queryType: iap.PurchaseQueryType.UNFINISHED
    };
    iap.queryPurchases(context, param).then((res: iap.QueryPurchaseResult) => {
      console.info('Succeeded in querying purchases.');
      const purchaseDataList: string\[\] = res.purchaseDataList;
      if (purchaseDataList === undefined || purchaseDataList.length <= 0) {
        return;
      }
      for (let i = 0; i < purchaseDataList.length; i++) {
        const jwsSubscriptionStatus: string = JSON.parse(purchaseDataList\[i\]).jwsSubscriptionStatus;
        if (!jwsSubscriptionStatus) {
          continue;
        }
      // Decode **jwsSubscriptionStatus** and perform signature verification.
        const subscriptionStatus: string = JWSUtil.decodeJwsObj(jwsSubscriptionStatus);
    // Customize the **SubGroupStatusPayload** class. Check [SubGroupStatusPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section1311343185318) for the information included in this class.
        const subGroupStatusPayload: SubGroupStatusPayload = JSON.parse(subscriptionStatus);
        const lastSubscriptionStatus = subGroupStatusPayload.lastSubscriptionStatus;
        if (!lastSubscriptionStatus) {
          continue;
        }

      // Determine the subscription status based on **status** and **renewalInfo**.
        const status = lastSubscriptionStatus.status;
        // const renewalInfo = lastSubscriptionStatus.renewalInfo;
      // Update the subscription status of the product.
        // ...

    // Process product delivery.
        const purchaseOrderPayload = lastSubscriptionStatus.lastPurchaseOrder;
        if (purchaseOrderPayload === undefined) {
          continue;
        }
        if (status === '1') {
      // The subscription is in effect.
      // Process product delivery. Check the product delivery status of the order. If the product is not delivered, deliver it.
          // ...
        }
      // After the delivery is successful, send a **finishPurchase** request to IAP Kit to acknowledge the delivery and complete the purchase.
        if (purchaseOrderPayload && purchaseOrderPayload.finishStatus !== '1') {
          this.finishPurchase(context, purchaseOrderPayload);
        }
      }
    }).catch((err: BusinessError) => {
    // The request failed.
      console.error(\`Failed to query purchases. Code is ${err.code}, message is ${err.message}\`);
    })
  }

  finishPurchase(context: common.UIAbilityContext, purchaseOrder: PurchaseOrderPayload) {
    const finishPurchaseParam: iap.FinishPurchaseParameter = {
      productType: Number(purchaseOrder.productType),
      purchaseToken: purchaseOrder.purchaseToken,
      purchaseOrderId: purchaseOrder.purchaseOrderId
    };
    iap.finishPurchase(context, finishPurchaseParam).then(() => {
    // The request succeeded.
      console.info('Succeeded in finishing purchase.');
    }).catch((err: BusinessError) => {
    // The request failed.
      console.error(\`Failed to finish purchase. Code is ${err.code}, message is ${err.message}\`);
    });
  }

  build() {}
}
