# Delivering a Consumable/Non-consumable Product

#### Use Case

After receiving the result indicating that a user has successfully purchased a consumable or non-consumable, your app needs to deliver the product. After the delivery, your app acknowledges the delivery with IAP Kit to complete the purchase process. For details, please refer to [Implementing the Purchase Process](../implementing-the-purchase-process/document.md). In addition, the following processing is needed to guarantee successful product delivery:

-   If your app offers consumables, make sure it delivers the consumables according to the instructions in [Order Delivery Guarantee](#section39601828172114).
-   For non-consumables within a standalone app, deliver them according to the instructions in [Non-consumable Delivery Guarantee (For Standalone Apps Only)](#section12848165791915). In other scenarios, non-consumables should be delivered according to the instructions in [Order Delivery Guarantee](#section39601828172114).

#### Order Delivery Guarantee

Your app needs to deliver the product purchased by a user in time. In real-world applications, unexpected events such as network errors or process terminations can prevent the app from knowing whether a user's payment was successful. This can lead to failures in delivering products to users, a phenomenon known as "order loss." To ensure that products are delivered successfully, it is necessary to check for any undelivered items in a user's order in the following situations:

1.  The app is launching.
2.  [iap.IAPErrorCode.PRODUCT\_OWNED](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) or [iap.IAPErrorCode.SYSTEM\_ERROR](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) is returned upon a purchase request ([createPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section18798154545516)).

If there are any undelivered items, deliver them. Then, acknowledge the delivery with IAP Kit to complete the purchase.

## Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/HoMKJKMrR--Suz7c1N9eDA/en-us_image_0000002446733381.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B98F4B5672DCD56548B9EF9EC69C89CF5166E95BFC6514B2BFBA65440738220E "Click to enlarge")

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the information about purchased products for which the delivery is not acknowledged.
2.  IAP Kit returns the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list. [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) is a JWS-format string that contains the relevant order information.
3.  The app reports the [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) list to the app server.
4.  The app server decodes [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsPurchaseOrder and performs signature verification. (See [Verifying the Signature in the Returned Result](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature) for details of signature verification.) After the verification is successful, the app server obtains the JSON character string [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380).
5.  The app server processes product delivery. Check [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for whether relevant products are delivered. If not, deliver them and record the corresponding order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
6.  The app queries the order delivery status from the app server.
7.  The app server returns the delivery status and order information ([PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380)).
8.  After a successful delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to IAP Kit, telling the IAP server to update the delivery status and complete the purchase process. After the app successfully executes [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814), the IAP server marks the purchased products as delivered. If the product is a consumable, the IAP server will reset it to available for purchase. Then, the user can buy it again.
    
    This step can also be performed on the app server. The app server can call the [order status query](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-confirm-purchase-for-order) API of the IAP server to acknowledge the delivery and complete the purchase process.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/-bKasu2ORECYCg6C9RK4dQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99579DEDBB2B3240B7A25CFC87A7B94E96E4EB622A86999DA32312C3B2A3469A)
    
    Ensure that this step is executed only after successful product delivery. Otherwise, the following problem may occur: the IAP server believed the order has been delivered successfully, but the app server has not actually delivered it.
    

## Development Procedure

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the information about purchased products for which the delivery is not acknowledged.
    
    Specify **productType** and set **queryType** to [iap.PurchaseQueryType.UNFINISHED](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1389262216514) in the request parameter [QueryPurchasesParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section555872993213). When the API request is successful, IAP Kit returns a [QueryPurchaseResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section820381425513) object. It contains a list of [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) that contains order information.
    
2.  Decode [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsPurchaseOrder and perform signature verification by referring to [Verifying the Signature in the Returned Result](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature). It is recommended that the app send [purchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) to the app server so that this task can be executed on the app server.
3.  After the verification is successful, the app server obtains the JSON character string [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380). If [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380).purchaseOrderRevocationReasonCode is empty, the purchase is successful and the app needs to redeliver the product.
    
    You are advised to check the product delivery status of the order. If the product is not delivered, deliver it. After the delivery is successful, record relevant information such as [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for subsequent check.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/iriDLuUGR5y7Dw8YLLHkew/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD18B16510A02F690EE6EEE88F320A32D9C7410CF60301AC33FE04602A49EE67)
    
    If your app supports the function of [purchasing](../implementing-the-purchase-process/document.md#section1019127147) consumables in batches, it is necessary to check whether the number of consumables purchased is the same as the value of [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380).quantity.
    
4.  After a successful delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to acknowledge the delivery, telling the IAP server to update the delivery status and complete the purchase process.
    
    **productType**, **purchaseToken**, and **purchaseOrderId** in [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) must be passed in the request parameter [FinishPurchaseParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section103714142118).
    
    After the request is successful, the IAP server marks the product as delivered. If the product is a consumable, the IAP server will reset it to available for purchase. Then, the user can buy it again. If the product is a non-consumable, the user only needs to purchase the product once and then is entitled to it permanently.
    
    import { iap } from '@kit.IAPKit';
    import { common } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    // **JWSUtil** is a custom class. For details, please refer to the [sample code](../../../getting-started/document.md#section698882222912).
    import { JWSUtil } from '../common/JWSUtil';
    
    @Entry
    @Component
    struct Index {
      queryPurchases(context: common.UIAbilityContext,) {
        const param: iap.QueryPurchasesParameter = {
        // iap.ProductType.CONSUMABLE: consumable
        // iap.ProductType.NONCONSUMABLE: non-consumable
          productType: iap.ProductType.CONSUMABLE,
          queryType: iap.PurchaseQueryType.UNFINISHED
        };
        iap.queryPurchases(context, param).then((res: iap.QueryPurchaseResult) => {
          console.info('Succeeded in querying purchases.');
          const purchaseDataList: string\[\] = res.purchaseDataList;
          if (purchaseDataList === undefined || purchaseDataList.length <= 0) {
            return;
          }
          for (let i = 0; i < purchaseDataList.length; i++) {
            const jwsPurchaseOrder: string = JSON.parse(purchaseDataList\[i\]).jwsPurchaseOrder;
            if (!jwsPurchaseOrder) {
              continue;
            }
            const purchaseStr = JWSUtil.decodeJwsObj(jwsPurchaseOrder);
          // Customize the **PurchaseOrderPayload** class. Check [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for the information included in this class.
            const purchaseOrderPayload = JSON.parse(purchaseStr) as PurchaseOrderPayload;
          // Process product delivery.
            // ...
          // After the delivery is successful, send a **finishPurchase** request to IAP Kit to acknowledge the delivery and complete the purchase.
            this.finishPurchase(context, purchaseOrderPayload);
          }
        }).catch((err: BusinessError) => {
        // The request failed.
          console.error(\`Failed to query purchases. Code is ${err.code}, message is ${err.message}\`);
        });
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
    

#### Non-consumable Delivery Guarantee (For Standalone Apps Only)

After a user purchases a non-consumable, they will own it permanently, and it will not be depleted by use.

Obtain information about non-consumables already purchased and deliver them in the following scenarios:

1.  The app is launching.
2.  [iap.IAPErrorCode.PRODUCT\_OWNED](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) or [iap.IAPErrorCode.SYSTEM\_ERROR](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1834394718429) is returned upon a purchase request ([createPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section18798154545516)).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/2ZjYuqnCTyW98X5cKkXQ4w/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062109Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1F570CFEEBF58C04506A53403774BD3924F3EBE048882004BC8106AD65BD4AB7)

To safeguard user entitlements in scenarios such as app reinstallation or installation on a new device, the app must initiate a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit upon first launch. This request retrieves the user's previously purchased non-consumables to restore their entitlements.

## Development Procedure

1.  The app sends a [queryPurchases](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1147122418532) request to IAP Kit to obtain the order status of non-consumables purchased by a user.
    
    Set **productType** to [iap.ProductType.NONCONSUMABLE](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section59035422210) and **queryType** to [iap.PurchaseQueryType.CURRENT\_ENTITLEMENT](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section1389262216514) in the request parameter [QueryPurchasesParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section555872993213). When the API request is successful, IAP Kit returns a [QueryPurchaseResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section820381425513) object. It contains a list of [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482) that contains order information.
    
2.  Decode each [PurchaseData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section650794012482).jwsPurchaseOrder and perform signature verification by referring to [Verifying the Signature in the Returned Result](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-verifying-signature).
3.  If the verification is successful, the JSON character string [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) will be returned, and relevant non-consumables should be delivered.
4.  After a successful delivery, the app sends a [finishPurchase](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section124751324135814) request to acknowledge the delivery, telling the IAP server to update the delivery status and complete the purchase process.
    
    **productType**, **purchaseToken**, and **purchaseOrderId** in [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) must be passed in the request parameter [FinishPurchaseParameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-iap#section103714142118).
    
    After the request is successful, the IAP server marks the product as delivered. If the product is a non-consumable, the user only needs to purchase the product once and then is entitled to it permanently.
    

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
      productType: iap.ProductType.NONCONSUMABLE,
      queryType: iap.PurchaseQueryType.CURRENT\_ENTITLEMENT
    };
    iap.queryPurchases(context, param).then((res: iap.QueryPurchaseResult) => {
      console.info('Succeeded in querying purchases.');
      const purchaseDataList: string\[\] = res.purchaseDataList;
      if (purchaseDataList === undefined || purchaseDataList.length <= 0) {
        return;
      }
      for (let i = 0; i < purchaseDataList.length; i++) {
        const jwsPurchaseOrder: string = JSON.parse(purchaseDataList\[i\]).jwsPurchaseOrder;
        if (!jwsPurchaseOrder) {
          continue;
        }
      // Decode **jwsPurchaseOrder** and perform signature verification.
        const purchaseStr = JWSUtil.decodeJwsObj(jwsPurchaseOrder);
      // Customize the **PurchaseOrderPayload** class. Check [PurchaseOrderPayload](https://developer.huawei.com/consumer/en/doc/harmonyos-references/iap-data-model#section260562820380) for the information included in this class.
        const purchaseOrderPayload = JSON.parse(purchaseStr) as PurchaseOrderPayload;
      // Process product delivery.
        // ...
      // After the delivery is successful, send a **finishPurchase** request to IAP Kit to acknowledge the delivery and complete the purchase.
        if (purchaseOrderPayload && purchaseOrderPayload.finishStatus !== '1') {
          this.finishPurchase(context, purchaseOrderPayload);
        }
      }
    }).catch((err: BusinessError) => {
    // The request failed.
      console.error(\`Failed to query purchases. Code is ${err.code}, message is ${err.message}\`);
    });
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
