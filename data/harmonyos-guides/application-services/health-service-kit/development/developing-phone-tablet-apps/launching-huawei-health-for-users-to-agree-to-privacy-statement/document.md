# Launching Huawei Health for Users to Agree to Privacy Statement

#### Scenario

A user needs to agree to the privacy agreement before using the Health Service Kit for the first time on their device, which must be done in the Huawei Health app. Your app must instruct the user to open Huawei Health and agree to the privacy statement.

If the error code [1002703001](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-healthservice#section9390213122310) is returned after you call an API specified in the following sections, refer to this section on instructing the user to open Huawei Health and agree to the Health Service Kit privacy statement.

#### Development Procedure

1.  Add the **querySchemes** field in the **module.json5** file and configure **huaweischeme** in the list.
    
    **huaweischeme** is the scheme for redirecting to the Huawei Health app home screen, as shown in the following:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/pO3VtyAhRNiBsQx2yN2Mnw/en-us_image_0000002509334439.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062106Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C8B89B1D89DC69F1922473A3123EAE7D4F84C22FBF83078BE7AA163D98EAFFE)
    
2.  Import the required functional modules.
    
    import { bundleManager, common, Want } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { productViewManager } from '@kit.AppGalleryKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
3.  Call [canOpenLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagercanopenlink12) to check whether the Huawei Health app has been installed.
    
    -   If the app has been installed, call [openLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#openlink12) to start Huawei Health.
    -   If the app is not installed, call the API in [Recommendation on AppGallery](../../../../appgallery-kit/recommendation-on-appgallery/document.md#section729012543213) to guide the user to download Huawei Health.
    
    try {
      let result = bundleManager.canOpenLink('huaweischeme://healthapp/home/main');
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      if (result) {
    // Launch the Huawei Health app home screen for the user to agree to the privacy statement.
        let link: string = 'huaweischeme://healthapp/home/main';  
        await context.openLink(link)
      } else {
    // Launch the recommendation on AppGallery to guide the user to download Huawei Health and agree to the privacy statement.
        const wantParam: Want = {
          parameters: {
            bundleName: 'com.huawei.hmos.health'
          }
        };
        const callback: productViewManager.ProductViewCallback = {
          onError: (error: BusinessError) => {
            hilog.error(0x0001, 'TAG', \`Failed to open AppGallery.Code: ${error.code}, message: ${error.message}\`);
          }
        }
        productViewManager.loadProduct(context, wantParam, callback);
      }
    } catch (err) {
      hilog.error(0x0000, 'testTag', \`Failed to agree user privacy.Code: ${err.code}, message: ${err.message}\`);
    }
