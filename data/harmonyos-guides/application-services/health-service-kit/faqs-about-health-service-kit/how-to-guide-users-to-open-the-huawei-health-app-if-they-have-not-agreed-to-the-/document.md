# How to guide users to open the Huawei Health app if they have not agreed to the user privacy statement

If error code 1002703001 is returned, perform the following operations to instruct the user to open the Huawei Health app and agree to the user privacy statement:

Call [canOpenLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagercanopenlink12) to check whether the Huawei Health app has been installed. Huawei Health app scheme: huaweischeme://healthapp/home/main

-   If the app has been installed, call [openLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#openlink12) to start Huawei Health. Huawei Health app scheme: huaweischeme://healthapp/home/main
-   If the app is not installed, call the API in [Recommendation on AppGallery](../../../appgallery-kit/recommendation-on-appgallery/document.md#section729012543213) to guide the user to download Huawei Health, whose bundle name is **com.huawei.hmos.health**.
